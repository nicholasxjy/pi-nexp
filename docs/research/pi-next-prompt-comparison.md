# pi-nexp 与 pi-next-prompt 实现对比

## 对比范围

- 当前项目：`pi-nexp`，提交 `66df20e538419badffdb5376769eeb4f68b1edde`，分析前工作区干净。
- 对比项目：`Pringled/pi-extensions/packages/pi-next-prompt`，固定提交 `3471158eaf94cce696e2e1d5e06b3bae8ac4f212`。
- 本机运行环境：Pi 1.6.0，Node.js 26.13.1。
- 本次工作是实现分析与优化方案；未修改扩展源码，也未调用付费模型进行预测质量、延迟或缓存命中率测试。

## 结论

**建议保留 pi-nexp 的可配置、小预算路线，吸收 pi-next-prompt 的上下文保真、严格输出约束和可恢复建议。不要整体替换当前实现。**

pi-next-prompt 的核心是“复用主请求”：保存请求阶段的完整上下文，追加最终回复和一条预测指令，使用同一模型、thinking 和 sessionId。pi-nexp 的核心是“独立小请求”：从会话记录重建受限文本，使用独立预测提示和可选专用模型。这是两种真实取舍，不能简单评为一方全面更好。

“上下文更完整”可从代码验证；“预测更准确、缓存更便宜、响应更快”仍须真实模型测量。两者都直接调用模型注册表，没有把预测内容追加到主会话，也都包装现有 editor factory。

## 主要维度对照

| 维度 | 当前 pi-nexp | pi-next-prompt | 优化判断 |
|---|---|---|---|
| 输入上下文 | 最近 6 轮、默认 8,000 字符；工具输出裁剪 | 捕获上一轮完整请求，含 system、工具定义和对话 | 先修官方上下文投影；按需保留完整请求模式 |
| 缓存策略 | 新 sessionId、cacheRetention=none；不保留主请求原前缀 | 保留请求前缀，同模型/thinking/sessionId；未显式关闭缓存 | 对方具备复用条件，不等于保证命中或更便宜 |
| 模型与成本控制 | 独立模型、thinking、项目配置；输入量有界 | 跟随主模型和 thinking，maxTokens=2000，无输入上限配置 | 保留当前灵活性；昂贵主模型下不要默认照搬 |
| 自动触发 | agent_settled；跳过 abort/error | agent_end；要求最终 assistant stop、队列为空 | 保留当前 settled 时机 |
| 建议输出 | 清洗引号、代码块、标签、换行；无最终字符上限 | 提示少于 12 词；硬拒绝多行和超过 100 字符 | 借鉴简短、弃答与最终长度校验 |
| 键入再删空 | 键入会清除建议并取消生成 | 键入只隐藏，删空重新显示 | 已完成建议可保留；新上下文与 Esc 才失效 |
| 编辑器组合 | 包装已有 factory；去重、补全避让、延迟安装 | 也包装已有 factory；较少边界保护 | 保留当前保护，改进硬编码渲染行 |
| 生命周期 | session_start/tree/shutdown、agent_start 清理 | 仅 agent_start/tree 清理；session_start 只装编辑器 | 当前更完整；对方旧请求跨 session_start 已复现 |
| 配置与维护 | 6 个源模块、交互菜单、命令与本地测试 | 104 行单文件、零配置、无包内功能测试 | 可借鉴低认知负担，无需为了短代码删除已有能力 |

本表的当前项目证据在下节；上游证据为固定版本 [next-prompt.ts](https://github.com/Pringled/pi-extensions/blob/3471158eaf94cce696e2e1d5e06b3bae8ac4f212/packages/pi-next-prompt/extensions/next-prompt.ts#L1-L104)。

## pi-next-prompt：值得借鉴的实现

### 请求级上下文保真与缓存机会

[源码 L24–50](https://github.com/Pringled/pi-extensions/blob/3471158eaf94cce696e2e1d5e06b3bae8ac4f212/packages/pi-next-prompt/extensions/next-prompt.ts#L24-L50) 监听 `context_with_system`，保存 `event.messages`，随后发送 `normalizeContext({ messages: convertToLlm([...lastRequest, reply, ask]) })`。

Pi 1.6 的该事件发生在普通 context hooks 之后，消息包含 system prompt 和工具定义；`convertToLlm()` 保留标准消息并转换摘要类消息。因此它不必自己重写 compaction 和 branch summary 规则，也保留了主请求已经采用的上下文变换。工具结果、图片与 thinking 没有被扩展自行裁剪，provider 仍会按自己的规则转换。

**优势：** 保留主任务细节、项目说明和用户表达；原前缀保留时可利用已有请求缓存。后追加的预测指令不会破坏其前面的公共前缀。

**代价：** 输入长度随主请求增长；跟随昂贵模型或高 thinking 时，预测也继承其代价。缓存失效、有效期已过或超过上下文窗口时，成本和可用性不再有小预算路线的边界。完整 system 中的主助手行为规则也可能与“只预测下一句”竞争；这属于设计风险，未做质量实测。

**不是缓存保证：** `context_with_system` 仍可能有后续 handler 返回不同的消息数组；更后面的 provider payload 变换也不在该捕获点。它保存的是一次 hook 看到的上下文，不是完整最终 HTTP 请求的快照。本机 runner 明确按顺序执行这些 hooks。README 的“exactly what Pi just sent”应理解为设计目标，并用实际请求用量确认。

### 严格的短建议与可恢复输入

[源码 L6–7、L51–60](https://github.com/Pringled/pi-extensions/blob/3471158eaf94cce696e2e1d5e06b3bae8ac4f212/packages/pi-next-prompt/extensions/next-prompt.ts#L6-L7) 要求符合用户语言、语气，少于 12 词；没有明显下一步就不输出。响应必须正常 stop、单行且不超过 100 个 JavaScript 字符长度单位，否则丢弃。

**优势：** 建议简短，避免把模型的长解释塞进输入框；规则和实现均很少。

**代价：** 包含换行或较长但有用的建议会被整体拒绝；清洗只去首尾引号，不像当前项目处理标签、代码块和解释段。严格过滤限制的是显示结果，不会追回已生成的 token 成本。`maxTokens: 2000` 与高 thinking 的配合依供应商分配规则，不能等价理解为“仅生成 100 字的成本”。

[源码 L77–98](https://github.com/Pringled/pi-extensions/blob/3471158eaf94cce696e2e1d5e06b3bae8ac4f212/packages/pi-next-prompt/extensions/next-prompt.ts#L77-L98) 中，输入文字只让 render 隐藏建议；建议状态仍在，删空后就再显示。Tab / Right 接受但不发送，Esc 丢弃。

这是当前项目可以小改吸收的体验：保留已经完成的建议，区分“暂时隐藏”和“失效”。无需为了恢复建议再发一次模型请求。

### 极简结构的收益与边界

整个扩展只有 104 行，无配置菜单、模型选择、手动入口或 debounce；失败直接静默。易读、安装后无需决策是优势，但用户无法调低独立预测预算，也不易诊断为什么没有建议。

它与当前项目一样包装现有 editor factory，而不是另起编辑器；不能把“可组合编辑器”列为当前项目独有功能。区别在于对方没有补全菜单检查、重复包装标记，也在 session_start 立即替换编辑器；两者都依赖 `lines[1]`。

[源码 L15–29、L69–104](https://github.com/Pringled/pi-extensions/blob/3471158eaf94cce696e2e1d5e06b3bae8ac4f212/packages/pi-next-prompt/extensions/next-prompt.ts#L15-L29) 只在 agent_start 和 session_tree 清理。模拟 session_start 切换后，旧请求仍未 abort，返回结果会显示在新编辑器中；该行为已通过真实模块、模拟 UI/模型的断言复现。生成中按 Esc 也未取消晚到的建议。后者同样是当前项目应补的边界，不能直接照搬。

上游包内没有功能测试文件；仓库 [CI](https://github.com/Pringled/pi-extensions/blob/3471158eaf94cce696e2e1d5e06b3bae8ac4f212/.github/workflows/check.yml#L9-L19) 做 TypeScript 检查。本次对原样源码使用本机 Pi 1.6 SDK 执行 strict/noEmit 检查通过；另做了离线请求和交互自检，没有发送真实模型请求。

## 当前 pi-nexp：已经具备的优势

### 小上下文、独立模型、独立请求

`src/context.ts:22-36` 定义最近 6 轮和预测系统提示。`src/config.ts:28-35` 默认 8,000 字符，配置限制为 1,000–64,000 字符。工具参数裁到 140 字符，工具结果裁到 400 字符，压缩摘要裁到 1,200 字符；thinking 不进入预测文本，图片只保留数量。

`src/predictor.ts:107-174` 只生成新的预测请求，不向主会话追加消息。独立模型由 `src/predictor.ts:51-81` 解析；默认跟随当前模型，指定模型缺失或未配置认证时返回错误。

**优势：** 输入量有明确边界；可选便宜、快速的专用模型；不用把完整图片和长工具输出交给预测模型。输入字符预算不等于 token 预算，也不涵盖系统提示与额外包装。

**代价：** 任务细节、约束和语言风格可能被裁掉；长工具输出只保留开头，尾部测试结论可能丢失。历史窗口滚动、工具摘要和独立系统提示均会改变原始请求前缀。

### 组合现有编辑器，预测只供编辑

`src/ghost-editor.ts:47-92` 获取现有 editor factory 并包装，保留自定义编辑器行为；用 Symbol 标记避免重复包装。`src/ghost-editor.ts:95-123` 使用 Tab / Right 接受，Esc 拒绝，键入文字后清除；不自动提交。自动补全显示时让出输入处理。

`src/index.ts:85-86` 延迟到首次预测才安装编辑器包装，避免启动 overlay 还原焦点时出错。`test/startup-focus.py` 以真实 PTY 验证该场景。

**优势：** 可与其他编辑器扩展组合，接受建议后仍可检查、修改。

**代价：** `src/ghost-editor.ts:86-91` 假设输入正文位于第二条渲染行；`src/ghost-render.ts:23-31` 假设 Pi fake-cursor 标记之后都是空格。任意编辑器布局不一定满足这些约定。当前代码会保留原行，因此可能出现建议存在但看不见的情况；这不是通用的编辑器 ghost-text API。

### 自动预测时机与可配置性

`src/index.ts:150-158` 在 `agent_settled` 后发起预测。Pi 1.6 的事件定义明确表示自动重试、压缩和排队续跑均结束后才触发。`src/context.ts:125-147` 跳过 aborted、最后 assistant 错误及无对话的分支。

`src/config.ts:101-107` 合并默认、全局与项目配置，项目优先。`src/index.ts:167-228` 提供交互式选择模型和 thinking；命令、Alt+N 支持手动预测。

**优势：** 自动触发贴近“真正轮到用户输入”的时机；项目可覆盖全局设置。

**代价：** 手动入口目前没有 `isIdle()` / `hasPendingMessages()` 门禁；没有扩展级超时与 debounce。启用 thinking 时不传 `maxTokens`，预算交给 provider/model 默认值，不能视作已经限制输出成本。

## 当前实现优先检查的正确性问题

### 压缩记录之前被明确保留的消息会被跳过

`src/context.ts:181-191` 找到最后一条 compaction 后，直接从 `i + 1` 读取历史。Pi 的 compaction 还包含 `firstKeptEntryId`，用于保留 compaction 记录之前的一段近期消息；当前类型和遍历均未使用它。

本机 Pi 1.6 源码 `dist/core/session-manager.js:200-231` 的 `buildContextEntries()` 会按 `firstKeptEntryId` 重放该区间。当前的“压缩后忽略旧消息”测试只验证裁掉旧消息，没有覆盖应保留的近期区间。

同一问题族还包括 `branch_summary`、`context_edit`：当前只处理普通 message 和一份 compaction.summary，未采用 Pi 的正式上下文投影。

最小样例已复现三项差异：

| 输入场景 | Pi 1.6 官方上下文 | 当前预测 transcript |
|---|---|---|
| compaction 保留前面的 e3、e4 | compaction summary + user + assistant | 仅 summary |
| 活动分支包含 branch_summary | 保留 branchSummary | 摘要缺失 |
| context_edit 替换 assistant 内容 | REPLACED_CONTEXT_TEXT | ORIGINAL_UNEDITED_TEXT |

复现命令：`node /tmp/pi-nexp-context-repro.mjs`。脚本使用合成数据，没有读取真实会话或调用模型。它断言的是“当前存在差异”，不是修复后的回归测试。该临时路径可能被系统清理；上表记录了复现结构和结果。

**建议：** 使用 `ctx.sessionManager.buildSessionProjection()` 作为上下文真值，再进行当前已有的摘要和预算裁剪。它保留来源信息，可区分真实用户消息与系统生成摘要。若需要 LLM 标准消息，配合公开导出的 `convertToLlm()`；不要把合成摘要当作最新用户语言或一个完整用户轮次。

API 核验：本机 Pi 1.6 的 `dist/core/session-manager.d.ts:178` 将 `buildSessionProjection` 暴露在 `ReadonlySessionManager` 上；`buildSessionContext` 没有列在该只读接口中，因此不要直接照搬 `ctx.sessionManager.buildSessionContext()`。

## 缓存与历史隔离的区别

当前 `src/predictor.ts:120-138` 为每个请求创建新 sessionId，并传 `cacheRetention: "none"`。

- **历史隔离：** 是否把预测请求和响应写进主会话。当前代码不追加；这与缓存开关是两回事。
- **请求缓存：** 服务端是否复用相同前缀的计算。受模型、provider、system prompt、tools、消息内容与顺序、缓存标记影响。
- **传输会话状态：** 一些 provider 还用 sessionId 维护连接或 continuation 状态。复用主 sessionId 需要结合当前 provider 适配器验证，不能只因它有助缓存就照搬。

本机 Pi 1.6 的 `pi-ai/dist/api/anthropic-messages.js:28-47` 在 retention=none 时不设置显式 cacheControl；`pi-ai/dist/api/openai-responses.js:255-267` 在 retention=none 时不发送 prompt_cache_key，具体缓存行为仍依供应商能力处理。新 sessionId 不是所有服务端缓存的通用隔离屏障。

不能根据代码直接得出“哪个一定更便宜或更快”。应该比较实际的 uncached input、cache read/write、output/thinking token 用量，以及端到端延迟。

官方文档也支持这一边界：

- [Anthropic prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)：缓存覆盖 tools → system → messages 的完整前缀，命中段要求完全一致；缓存写入和读取分别计费，配置与有效期也影响命中。
- [OpenAI prompt caching](https://platform.openai.com/docs/guides/prompt-caching)：缓存键的作用随模型代际变化；早期模型的键有助请求路由，但不保证命中。官方建议用实际 cached tokens、cache writes、延迟与成本评估。

因此不要把某一模型的缓存比例或 sessionId 行为推广到所有 provider。

## 最小优化路径

先保留当前项目的三个基础：独立小模型可选、受限上下文、可组合 ghost editor。优化顺序以正确性和可验证收益为准；本方案不要求引入新的依赖或多代理预测。

### 第一阶段：修正上下文真值，保留小预算

涉及 `src/index.ts`、`src/predictor.ts`、`src/context.ts` 与 `test/nexp.test.ts`。

1. 入口从 `getBranch()` 改取官方 `buildSessionProjection()`。
2. 用投影后的内容处理压缩保留区间、分支摘要和 context edit。
3. 继续沿用最近轮次和字符预算；给最近真实用户请求、最终 assistant 回复优先级。
4. 长工具结果保留首尾，至少保住测试结论；不要为了摘要增加一次模型调用。
5. 新增三种已复现场景的回归测试，并验证超预算时保留最新意图。

验收：预测输入与 Pi 当前有效上下文一致；裁剪后不超预算；既有 9 项测试与启动焦点检查保持通过。

### 第二阶段：完善建议质量和调度边界

涉及 `src/context.ts`、`src/index.ts`、`src/ghost-editor.ts`、`src/predictor.ts` 及输出/事件测试。

建议提示语明确区分“用户最可能继续输入什么”和“助手还能做什么”。没有明显下一步时允许弃答；避免默认推荐新功能、赞美或泛泛的追问。保留最近真实用户的语言与表达长度。输出清理应识别弃答值，并拒绝异常长或包含多项建议的响应；不要用一大批英语正则替代模型判断。

- 自动入口保留 `agent_settled`；手动入口也检查 idle / pending messages。
- 明确扩展级超时；用户开始编辑、切换会话、关闭自动预测时统一取消并使旧请求失效。
- 请求仍在生成时按 Esc 也取消，不只在 ghost text 已出现后清除文字。
- 显示前复查请求身份、session/leaf、idle、输入为空；避免忙碌期间或上下文改变后展示旧建议。
- debounce 只有在验证能减少无效请求时再加；当前 `agent_settled` 已经消除了很多 agent_end 过早触发的情形。

验收：用户已输入、Esc、树切换、关闭功能或超时后，延迟响应不会再显示；手动请求不会与主任务同时生成过时建议。

### 第三阶段：恢复已生成建议，稳住编辑器边界

涉及 `src/ghost-editor.ts`、`src/ghost-render.ts`、`src/index.ts` 和渲染/输入测试。

将已完成的预测分成“有建议但输入非空”和“建议失效”：键入时隐藏，删空时恢复；Esc、开始新任务、切换会话或关掉功能时才清除。继续取消用户编辑时仍在生成的请求，不必为了恢复已完成建议保留无用网络请求。验收覆盖“显示 → 键入隐藏 → 删空恢复 → Esc 后不恢复”。

继续包装当前 editor factory，保留延迟安装和“不自动提交”。把固定的 `lines[1]` 改为定位实际包含 cursor marker 的输入行；取 padding 时优先用现有编辑器公开方法。仍须检测输入为空且未显示补全菜单。

验收应覆盖真实 Pi 字宽函数下的中文、emoji、窄终端，以及自定义前缀、额外顶行、硬件光标。现有渲染单测的 `visibleWidth` 替身使用字符串长度，尚不足以验证这些场景。无需为此引入第二套编辑器。

### 第四阶段：用数据决定缓存路线

先补最少的观察量：预测延迟、输入/输出用量、cache read/write、接受/拒绝次数。保持本地统计，不保存原始对话内容。延迟同时区分“有预测的请求耗时”和“所有请求耗时”，避免弃答与失败把平均值变好看。

比较同一组会话快照上的策略，而不是凭 README 判断便宜或准确。固定模型、thinking、快照和输出规则，再独立测专用小模型带来的收益。

要取得对方的主请求缓存优势，最低限度需要：

1. 在 `src/index.ts` 捕获 `context_with_system`，记录该轮 request、模型、thinking 和会话身份；保留 `agent_settled` 作为预测触发点。
2. 在 `src/predictor.ts` 增加可选的“复用主请求”路径，保留 system/tools/messages 前缀，只在末尾追加 reply 和预测指令。不能继续把历史拼成 `<conversation>` 字符串后声称复用了主前缀。
3. 在该模式下跟随主模型和有效 thinking；显式指定独立模型时继续用当前小上下文路径。不同模型不能复用同一模型的前缀缓存。
4. 核验 provider 的缓存键与传输 continuation 是否共用 sessionId。确认不会影响主请求后，再选择共享 key 或隔离的预测 key；不能把共享 sessionId 当作跨 provider 的安全通用方案。
5. 设置可接受的上下文/时间预算并记录实际 cache usage；压缩、树切换或请求快照已过时时，回退到官方投影后的受限上下文。

第一版可以只暴露 `compact` / `reuse` 两种明确模式，默认保留 compact。暂不引入自动模型路由、自适应预算或多候选评分。是否启用 reuse，应由实际接受率、延迟和费用决定，而不是因对方使用就默认开启。

## 已运行验证

阅读范围包括当前项目全部 6 个源模块、现有单元测试、启动焦点脚本与 overlay fixture，并核对本机 Pi 1.6 的上下文投影、事件和 provider 请求适配源码。

- `npm test`：9/9 通过。
- `python3 test/startup-focus.py`：通过，真实 Pi 终端在启动 overlay 关闭后接收输入。
- `node /tmp/pi-nexp-context-repro.mjs`：通过断言，复现 compaction、branch_summary、context_edit 三种上下文语义差异。
- 上游原样源码的 TypeScript 检查：在 `/tmp/pi-next-prompt-check-3471158.e9lzoo` 运行 `node node_modules/typescript/bin/tsc --noEmit --strict --skipLibCheck --target ES2022 --module NodeNext --moduleResolution NodeNext --types node next-prompt.mts`，退出码 0。检查前用 `cmp` 确认与固定提交源码相同。
- `node /tmp/pi-next-prompt-upstream-repro.mjs`：使用真实上游模块、模拟模型和 UI，确认 system/tools/messages 前缀、同 thinking/sessionId、键入隐藏/删空恢复；复现 session_start 后旧结果继续显示和生成中 Esc 不取消。

临时自检证明代码行为，不是线上缓存、模型质量或真实 UI 全覆盖测试。

这些验证不覆盖多扩展组合的所有布局。预测质量、真实延迟和 provider 缓存命中率仍需另行测量。
