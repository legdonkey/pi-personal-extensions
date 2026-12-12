# pi-personal-extensions

个人维护的 [Pi](https://pi.dev) 扩展合集。通过单一入口 `extensions/pi-personal-extensions.ts` 加载，只向 Pi 注册 `/personal`，管理五项功能。每项功能各用一个实现文件。

## 功能演示

https://github.com/user-attachments/assets/b752ae51-9b07-481a-919d-2403c3324da7

## 安装与开发

需要 Pi ≥ 1.0.1、Node.js ≥ 22.19。在仓库根目录执行：

```bash
npm install --ignore-scripts --registry=https://registry.npmmirror.com
npm run check
pi install "$(pwd)"
```

依赖镜像使用 npmmirror。修改代码后在 Pi 中执行 `/reload`；卸载使用 `pi remove "$(pwd)"`。

## 统一管理

`/personal` 是所有功能的管理入口：选择功能后，可启停或进入其设置。上下选择、Enter 确认。三级菜单按 Esc 返回二级，二级返回一级，一级才退出；取消不保存。保存设置或查看状态后留在二级菜单，启停功能和应用配色则退出并重载。例如：

```text
/personal → 原位思考强度 → 选择分类模型
/personal → 自动会话命名 → 选择命名模型
/personal → 文件路径可点击 → 打开方式：cursor
/personal → 状态栏：额度、会话 ID 与配色 → 选择 pi-statusline 自定义配色
```

默认全部开启。禁用的功能只提供启用入口，不注册其事件。启停保存后自动重载；其他已打开的会话需各自 `/reload`。菜单显示的是功能是否已加载，各功能自身状态在对应子菜单中查看。

支持交互界面的客户端均可使用 `/personal`，包括 RPC 客户端；没有 UI 时提示并返回。批量启停可选择「批量功能开关」，或执行 `/personal switches`：空格切换、Enter 保存、Esc 取消。批量界面需要 TUI；RPC 中会提示从各功能菜单逐项启停。

| 功能 | 作用 |
| --- | --- |
| `auto-session-name` | 工作完成后后台命名，保护手动标题 |
| `statusline` | 显示会话标题、服务商剩余额度、会话 ID（末尾 8 位）和单次回复 token 速度，预览并应用 11 套配色 |
| `clickable-paths` | 将本地文件路径转换为可点击链接，支持行列定位 |
| `user-message-border` | 为 TUI 普通用户消息添加橙色圆角边框，不修改上下文 |
| `inline-effort` | 用 Jev、d1-ultra、Mammoth 27B 或 Decider v1.2 自动调整 GPT-6 Codex、Anthropic 协议分支的指定 Claude 模型和 Antigravity 分支的指定 Claude 模型的思考强度 |

`pi config` 管理整个扩展包。各功能设置均从 `/personal` 进入（例外：路径链接的 `userMessages` 只能在 `clickable-paths.json` 里改）；启停功能不会清除其独立配置。

## 自动会话命名

TUI / RPC 中每轮成功结束后，参考当前分支最近最多 5 轮对话更新标题。Print / JSON 模式不自动调用。

在 `/personal → 自动会话命名` 中查看状态、模型和实际思考强度，选择命名模型或独立思考强度，也可暂停或恢复当前会话命名。「选择命名模型」只列出已认证的 scoped-models。「预览建议标题」只预览、不改名，需等待工作结束。Pi 自带的 `/name 自定义标题` 会手动命名，并暂停自动命名。

- 默认模型为 `gpt-5.6-luna`。不可用时保留原标题，不改用主模型或其他模型。
- 默认继承 `/settings` 中该模型的默认思考强度，未配置时用 `low`；不是主会话的临时思考等级。更换命名模型后恢复继承。
- 复用 Pi 认证和代理，不改变主模型或主会话思考强度。配置保存后用于后续命名请求。
- 仅发送标题和对话文本片段：每轮用户最多 2,000 字符、助手最多 1,500 字符，不发送工具结果、思考或图片。文本仍可能包含业务信息。
- 命名及预览额外消耗所选模型额度，不计入 Pi 原生会话用量统计。
- 30 秒超时或失败时保留原名；新任务、会话切换、树导航、重载和退出会取消未完成请求。会话关闭后跳过迟到的命名事件。

## 自动思考强度

支持 GPT-6 Codex、Anthropic 协议分支的四个指定 Claude 模型，以及 Antigravity 分支的两个指定 Claude 模型。三个分支都要求 thinking 不为 `off`，并使用 OpenRouter 上的分类器。GPT-6 Codex 还需要 `openai-codex` 登录。Antigravity 还需要先安装并启用 `pi-antigravity`，由插件注册带 legacy `streamSimple` 的 `antigravity` provider；本机使用 `pi-antigravity` 0.11.0。

| 主模型分支 | provider / 接口 | 模型条件 | 调整方式 |
| --- | --- | --- | --- |
| GPT-6 Codex | `openai-codex-responses` | 模型 ID 以 `gpt-6` 开头 | Pi 1.6.1 起：按 Pi 的请求形态改写，会话还没有历史档位时改顶层 `reasoning.effort`，否则替换、删除或追加 input 末尾的 `configuration_update`，并把实际档位写回助手回复；Pi 1.6.0：替换或删除 Pi 每次追加在末尾的那一项；更早版本或关闭 `compat.supportsMidConvoEffort` 时：在当前用户消息前插入 `configuration_update` |
| Claude（Anthropic 协议） | `anthropic-messages` | 模型 ID 精确等于 `claude-opus-5`、`claude-opus-5-5`、`claude-sonnet-5-5` 或 `claude-fable-5-2`；`compat.supportsMidConvoEffort === true` | 只修改 Pi 已生成的末尾空 `system` 消息中的 `output_config.effort` |
| Claude（Antigravity） | provider `antigravity`；接口 `antigravity-api` | 模型 ID 精确等于 `claude-opus-5-5` 或 `claude-sonnet-5-5` | 临时包装 `pi-antigravity` 的原生 `streamSimple`，只修改匹配请求的 `options.reasoning` |

不新增其他模型。GPT-6 Codex 启动示例：

```bash
pi --model openai-codex/gpt-6.1-sol --thinking medium
```

在 `/personal → 原位思考强度` 中选择：

- 「查看分类模型与状态」：查看首选分类模型、失败回退策略和当前分支的最近决策。
- 「选择分类模型」：选择并保存；取消不保存。
- 「测试分类模型可用性」：固定使用通用规则与公开样例测试首选模型及其回退流程，隔离当前主模型与会话历史，明确显示实际成功的模型，不改强度或会话决策。

- 「运行判档测评」：在空闲的 Pi 终端界面确认 OpenRouter 额度消耗后运行；Esc 取消即停止。用当前分类模型和实际运行时相同的回退规则，分别测评 Opus 5.5、Sonnet 5.5、Fable 5.2 的 75 个用例。显示全部 / holdout 命中率、偏低、偏高、无效数和中位耗时；明细保存在 `getAgentDir()/inline-effort-bench/`，不含用例消息原文。测评期间首选的非 Jev 分类模型失败时不逐条弹出「正在切换」警告；结束时的汇总写明回退到 Jev 的次数和按原因的分布（例如 `回退到 Jev：225 次；原因：HTTP 429：服务限流 ×225`），明细每条也记录回退原因。正常对话中的回退提示不变。

| 选择 | 显示名称 | OpenRouter 模型 ID |
| --- | --- | --- |
| `jev` | Jev | `typesafe/jev-1.14` |
| `d1-ultra` | d1-ultra | `liquid/d1-ultra` |
| `mammoth-27b` | Mammoth 27B | `baseten/mammoth-1` |
| `decider` | Decider v1.2 | `perplexity/pplx-decider-v1.2` |

分类器只选择 `low`、`medium`、`high`、`xhigh`、`max`，不替换主聊天模型。主请求实际调档最低为 `medium`：`low` 分类也用 `medium`，分类失败、超时或恢复旧决策时遇到 `low` / `minimal` 也按 `medium` 执行。不修改 Pi 的基线，`off` 时仍不介入。GPT-6 Codex 主要通过 `configuration_update` 调整强度。Pi 1.6.1 起，Pi 把会话第一个档位放在顶层 `reasoning.effort`，之后只在档位变化时写入该项；本扩展先算出已生效的档位，再改写顶层（仅限还没有历史档位的首轮）或 input 末尾那一项，历史项不动。Pi 1.6.0 起该项由 Pi 生成，本扩展只改其档位。Anthropic 协议分支使用 Pi 原生逐消息标记，只改末尾空 `system` 消息的 `output_config.effort`；顶层 `output_config`、`thinking` 和历史消息不变。Antigravity 是独立分支，不使用 Anthropic 的消息级 `output_config`。状态栏显示实际强度及本次成功的分类模型，例如 `🧠 xhigh · 基线 medium · Jev`；非 Jev 模型回退成功时标注回退来源，例如 `Jev（d1-ultra 回退）`、`Jev（Mammoth 27B 回退）`、`Jev（Decider v1.2 回退）`。全部失败时仍标注首选模型，表示最近尝试而非分类成功。Pi 自带的 thinking 显示仅反映基线。

`pi-antigravity` 不触发 `onPayload`。因此，Antigravity 分支在 `context_with_system` 分类后，临时包装插件的原生 `streamSimple`。包装保留原 `oauth`、`headers`、`images` 和 `refreshModels`。注册和恢复 wrapper 时，扩展携带 `provider.getAllModels` 的当前动态目录，包括 chat、image 和 classifier 模型，并按 `type + id` 补回 registered model 的 `headers`。只有 `sessionId`、末条消息 `timestamp` 和模型都匹配当前主请求时，扩展才修改 `options.reasoning`，再交给插件按 `-low`、`-medium`、`-high` runtime ID 路由。`max` 和 `xhigh` 夹到 `high`。会话 thinking 和历史上下文不变。

Anthropic 协议分支和 Antigravity 分支都在 `message_end` 保存实际发送的 `providerThinkingLevel`。Anthropic 协议分支用该字段供 Pi 重放历史标记。主会话 thinking 基线不变。工具续调、同一主请求重试和会话恢复沿用原决策。

Anthropic 协议请求由提供方内部重建或重试时，扩展复用原模型快照。流式期间切换模型后，旧回复仍保存实际档位。扩展不干预 Pi 的 `max_tokens: 1` 缓存预热回放。当前没有请求 ID 可用于区分请求，因此 `max_tokens: 1` 的主请求也不自动调整；等待 Pi 暴露请求 ID 后再区分。Antigravity 的 `maxTokens: 1` 预热和辅助 session 也不干预。`session_shutdown` 只恢复原 `streamSimple`，保留第三方后来对 `headers` 等字段的部分更新；如果其他扩展已替换 `streamSimple`，则不覆盖。

三个分支都以保留缓存前缀为目标，但不保证缓存 100% 命中。缓存命中仍受 TTL、最小 token 数和其他提示变更影响。

当请求含有档位调整且主会话的 `usage.cacheRead` 下降时，扩展提示前后两次的读取量。同一会话最多提示一次，不暂停自动调档。

以下正常失效跳过本次判断，并以本次读取作为下一次比较的基准：

- 两次主会话请求的开始时刻相隔超过缓存保留时间。缓存在请求开始时读写并重新计时，Pi 的缓存预热也从请求开始计时，所以按开始时刻比较；上一轮回复很长时也不会误报。
- 上一次判断以来发生过压缩或树导航。
- 请求模型变了，包括切换主模型。

缓存保留时间取 Pi 模型目录的 `promptCache.short`。Pi 1.5.2 对 Anthropic 请求默认使用 short 保留，`cache_control` 不带 `ttl`，目录值为 300 秒；目录没有该字段（Codex、Antigravity 或旧版 Pi）时按 5 分钟。设置 `PI_CACHE_RETENTION=long` 后实际保留更久，扩展仍按 short 计算，只会多跳过判断，不会多报。

读取量下降只表示这次报告的缓存命中较少，不代表历史丢失，也不能据此认定是调档导致的。

设置 `medium` 下限前的扩展 wrapper 真实通道短时实测使用固定分类夹具，强制 `low → high → medium → low`，避免分类波动。主模型使用真实 Antigravity。`cacheRead` 分别为：`claude-opus-5-5` 的 `0 / 13981 / 13994 / 14014`，`claude-sonnet-5-5` 的 `0 / 13978 / 13991 / 14011`。请求基线始终为 `medium`，实际 runtime 后缀依次为 `low / high / medium / low`，`message_end` 保存的实际字段与之一致。Opus 在完整成功序列前另有若干次 `SAFETY` 零输出尝试，这些尝试未计入成功序列。固定分类夹具不等于真实 Jev 端到端测试。这些数字只代表本次短时实测，不是厂商保证，也不保证 TTL 到期或提示词变化后仍命中。

[Anthropic 官方文档](https://platform.claude.com/docs/en/build-with-claude/effort#change-effort-mid-conversation-beta)明确 Anthropic 协议分支的 Opus 5、Opus 5.5 和 Sonnet 5.5 支持逐消息 effort，并保持此前缓存前缀。该能力需要 beta `mid-conversation-output-config-2026-07-01`，由 Pi 负责发送。Fable 5.2 额外依据 Pi 1.5.2 目录的 `supportsMidConvoEffort: true` 和真实序列化请求形状纳入支持；Pi 仍为它发送 `thinking.type: "adaptive"` 与末尾空 `system` effort 标记。Antigravity 不增加 Fable。其他 Opus、Sonnet 版本并非全部支持，本扩展不扩大到上述四个模型之外。Pi v1.5.0 的 [Anthropic 序列化实现](https://github.com/earendil-works/pi/blob/v1.5.0/packages/ai/src/api/anthropic-messages.ts)已有原生标记；本仓库依赖的 1.0.1 也有此能力，无需升级依赖。

[Gemini 4 Argon](https://ai.google.dev/gemini-api/docs/latest-model) 已存在，但官方资料只明确 implicit cache。本次未找到「改变 `thinking_level` 仍保留缓存」的明确官方承诺，因此不支持 Gemini 4 Argon。这是缺少证据，不是证明切换档位一定丢失缓存。

- 切换从下一条尚未分类的用户消息生效，无需重载；其他会话和子代理的后续分类也读取全局选择。工作中不能切换或测试。
- 用户提交时在 `input` 事件后台启动判档，steer 和 follow-up 同样经过此入口。发请求的 `context_with_system` 直接复用完成结果；若输入扩展或近期对话变化，就丢弃旧任务并按最终上下文重判。每条新用户消息只采用一次决策；工具续调和重试不重复分类。决策跟随分支，恢复、fork、树导航和压缩后保持原结果。后台通知在独立包装上下文中缓冲，以自有属性兼容 Pi 原生只读的 `ctx.ui`，不改写宿主上下文；旧会话仍出现 `Cannot set property ui` 时，更新扩展后执行 `/reload`，再重发消息。
- 发送当前请求和近期对话文本，内容预算合计 16,000 字符；不发送系统规则、工具结果、思考或图片数据。文本可能包含业务信息，分类会增加等待时间并消耗服务额度。
- 选择非 Jev 分类模型（`d1-ultra`、`Mammoth 27B` 或 `Decider v1.2`）后，请求超时或服务报错时，警告显示安全归类的原因（例如 `HTTP 429：服务限流`、`HTTP 404：OpenRouter 策略或白名单限制`）并提示「正在切换到 openrouter/typesafe/jev-1.14」，随后只对本次请求尝试一次 Jev。回退成功后提示实际模型和档位，状态栏及会话决策记录 `Jev（〈首选模型〉 回退）`；不改全局配置，下一条新消息仍先尝试首选模型。直接选择 Jev 时不反向回退。结果无效（如缺答案、档位非法、截断，或概率缺失、非有限数、超出 [0, 1]）或有效结果的概率未达 0.5（若当前主模型将多个候选档位映射到同一执行档位，如 Antigravity 将 `high`、`xhigh`、`max` 夹到 `high`，则按合并概率比较 0.5）时均不触发回退，直接沿用当前生效强度：结果无效发一次警告，概率低于 0.5 静默沿用。
- 发请求时最多再等 5 秒。超时后本次沿用当前生效强度，中止分类并丢弃迟到结果，同轮不再改档；每个会话第一次超时 warning 一次。后台分类及可用性测试、判档测评仍保留每个模型独立 15 秒的限时与 Jev 单跳回退，并可能额外消耗 Jev 的 OpenRouter 额度。最终没有可采用的结果时沿用原档位；若有实际错误，警告只列出出错模型的安全原因，不把低置信度列为错误。沿用当前分支最近一次档位（没有决策时用基线）。HTTP 状态码和常见错误按白名单转成中文，不显示服务端原文、端点或凭据；无法识别时明确提示原因未知。
- 用户取消、切换会话或模型时停止分类和回退，不记录迟到决策；空白输入不调用。配置无效时不尝试任何模型，可在 `/personal → 原位思考强度 → 选择分类模型` 中重新保存。
- 复用 Pi 原生 classifier、OpenRouter 认证及代理；宿主目录尚未收录对应固定模型 ID 时，扩展从 OpenRouter 原生 `~typesafe/jev-latest` 模板补充公开元数据，不修改服务商目录。四个分类模型均消耗 OpenRouter 额度，价格以 OpenRouter 公开端点信息为准。
- OpenRouter 白名单需放行实际服务商（如 `typesafe`、`liquid`、`baseten`、`perplexity`）及对应模型，否则会被 Guardrail 拦截（常见表现为 HTTP 404）。
- 子代理需加载本扩展，角色 thinking 作为基线；外部 CLI 代理不经过本扩展。
- 仅 GPT-6 Codex：`configuration_update` 不能与服务端自动压缩、自动截断或 `/responses/compact` 混用；Pi 客户端压缩不受影响。Pi 1.6.0 之前或关闭 `compat.supportsMidConvoEffort` 时，Codex 请求无法与上下文对齐时不注入，并显示「未调整」。

## 路径链接与状态栏

在 `/personal → 文件路径可点击` 中查看设置、开启或暂停路径链接。通过「打开方式：vscode」等菜单项选择 `vscode`、`vscode-insiders`、`cursor`、`windsurf` 或 `file`。通过「识别裸路径」或「不识别裸路径」控制不带反引号的路径识别。

在 `/personal → 状态栏：额度、会话 ID 与配色` 中保留状态栏总开关；「独立功能开关」分别控制服务商额度、会话 ID、token 速度、pi-statusline 配色选择器和会话标题；没有旧设置时默认全开。通过「选择 pi-statusline 自定义配色」选择 11 套配色：TUI 支持实时预览，RPC 使用普通列表。应用后覆盖 `pi-statusline.json` 中的自定义配色（`palettePreset: "custom"`），并设为紧凑布局、圆角分隔符，再自动重载；不改变 Pi 主题。需另行安装并启用 pi-statusline。

额度、会话 ID、token 速度与会话标题由本包通过 `ctx.ui.setStatus` 提供，不替换 footer；默认状态栏即可显示，第三方 footer 需显示扩展状态。配色需要另行启用 `npm:@narumitw/pi-statusline`，本包不包含该状态栏本体。额度显示支持 `openai-codex` 周额度、`zai-coding-cn` 的 5 小时和周额度、`kimi-coding` 的 5 小时额度（老套餐另显示周额度，新套餐另显示月度额度），以及 `antigravity` 的当前模型配额（例如 `quota 60% left`）。

Antigravity 额度需要先安装并启用 `pi-antigravity`。扩展通过当前 provider 获取 JSON 凭据，请求 Google `fetchAvailableModels`，再按当前模型 ID、运行变体或指定别名匹配配额；多个同模型变体取最低剩余值。`quota` 是当前模型在服务端对应的配额，可能使用共享池，不是独立的 5 小时或周窗口，也不是 token 计数。找不到配额或查询失败时隐藏 Antigravity 旧值，其他服务商仍保留各自缓存。每次刷新都会重新解析当前账号凭据，账号变化在下一刷新生效；扩展不主动监听账号切换。切换模型会强制查询，不显示旧模型缓存。刷新时机和冷却不变。

### 状态栏独立功能开关

路径：`/personal → 状态栏：额度、会话 ID 与配色 → 独立功能开关`。面板列出五项当前值，选择一项后开启或关闭，保存成功立即生效，不重载：

| 项目 | 关闭与重新开启 |
| --- | --- |
| 服务商额度 | 关闭立即清空 `usage`，取消未完成查询并停止轮询；重新开启立即强制查询，不影响 ID 或 token 计时 |
| 会话标题 | 通过 `personal-session-title` 写入状态栏，不另占行、不强制右对齐；空名为「未命名会话」 |
| 会话 ID | 关闭立即清空 `session-id`；开启立即显示当前会话 ID |
| token 速度 | 关闭立即清空速度和计时；开启从下一次 `turn_start` 开始统计 |
| pi-statusline 配色选择器 | 关闭只阻止本包选择器，不回滚第三方已保存配色；「独立功能开关」仍可重新启用它 |

五项保存到 `getAgentDir()/personal-statusline.json`：`usageEnabled`、`sessionIdEnabled`、`tokenSpeedEnabled`、`styleEnabled`、`sessionTitleEnabled`，均为布尔值；前四项缺失时默认 `true`，`sessionTitleEnabled` 缺失时沿用旧 `session-title`，两者都缺失才默认 `true`。读取不写文件；保存前重新校验，先写权限 `0600` 的临时文件再 `rename`，保留未知字段。损坏配置或存储失败不覆盖原文件、不应用运行时变更；启动时配置无效会报告加载错误，需修正后重载。设置只立即作用于当前会话，其他已打开会话需各自 `/reload`。

顶层 `personal-extensions.json` 的 `statusline` 仍是总开关：关闭后整项不加载，不删除上述独立设置；重新启用总开关仍使用它们。旧版状态栏总开关的兼容关系不变。此设置不修改第三方 `pi-statusline.json`。

### token 速度口径

每次主会话助手回复结束后显示，例如 `50.0 tok/s · 等待 3.0s · 输出 2.0s`（示例）。速度 = 最终 `usage.output` ÷ 输出秒数，不按字符数估算，不做实时 token 计数。通过 `/personal → 状态栏：额度、会话 ID 与配色 → 查看 token 速度口径` 查看说明；独立开关见上节，统计不额外请求模型或额度接口。

- 等待：本次 `turn_start` 至首个 `message_update` 内容块事件，包含请求准备、网络和首内容等待，但不包含此前的输入处理。正文、思考和工具调用内容块都计入；内容块开始事件不等于精确首 token。
- 输出：首个内容块事件至 `message_end`，使用本地单调时钟，包含流传输、扩展处理和尾部用量等待。Pi 1.5.0 的 `durationMs` 包含请求等待，因此不用它直接当输出时间。
- `usage.output` 是 Pi 归一化的提供方用量，包含提供方计入的隐藏推理和工具调用输出；它不是纯正文速度，也不是服务端解码速度。提供方不返回用量或隐藏推理不发流事件时，无法据此还原真实生成过程。
- 工具续调每次回复单独统计，不累计整轮工具执行时间；下一次 `turn_start` 清空旧值。失败、取消、延后结果、无内容事件、无正 `output` 或无正输出时长时不显示。切换模型、会话、分支或重载后清空，不恢复历史速度。所有服务商均可统计，不受额度支持列表限制。

## 配置文件

默认位于 `~/.pi/agent/`：

| 文件 | 内容 |
| --- | --- |
| `personal-extensions.json` | 五项功能的布尔开关 |
| `auto-session-name.json` | 命名模型 `model` 和思考设置 `thinking` |
| `inline-effort.json` | 分类模型：`{"model":"jev"}`、`{"model":"d1-ultra"}`、`{"model":"mammoth-27b"}` 或 `{"model":"decider"}`；新文件缺失时兼容读取 `jev-inline-effort.json` |
| `clickable-paths.json` | 路径链接设置 |
| `personal-statusline.json` | 状态栏五项独立开关：`usageEnabled`、`sessionIdEnabled`、`tokenSpeedEnabled`、`styleEnabled`、`sessionTitleEnabled` |
| `pi-statusline.json` | 第三方状态栏配色 |

设置 `PI_CODING_AGENT_DIR` 后，以上文件都改用该目录。配置选择器取消不保存；命名和分类设置不修改 Pi 的 `settings.json`。

旧配置自动兼容：

- `personal-extensions.json` 中的 `substatusline` 和 `statusline-style-picker` 合并为 `statusline`。缺失的旧键按默认开启处理；任一旧键为 `true` 即开启，两个旧键都为 `false` 才关闭。
- `jev-inline-effort` 开关映射到 `inline-effort`。新键存在时以新键为准；旧键仍须为布尔值。读取不改写配置，下次保存功能开关时只写五个新键（保留旧 session-title 键）。
- 已删除的「原视频审查」留下的 `understand-video` 开关仍可读取：值须为布尔值，但不再生效，下次保存功能开关时不再写入。
- 仅在 `inline-effort.json` 缺失时读取 `jev-inline-effort.json`；保存只写新文件，保留旧文件。新文件格式或权限有误时提示错误。
- 会话中的思考决策条目类型和状态栏键仍为 `jev-inline-effort`；自动命名会话状态仍为 `personal-auto-session-name`。状态栏继续使用 `usage` 和 `session-id`，旧会话可直接恢复。

## 自动思考强度的选档规则

Opus 5.5、Sonnet 5.5、Fable 5.2、GPT-6 Astra、GPT-6.1 Sol、GPT-6.2 Astra、GPT-6.2 Sol 和 GPT-6.3 Astra 使用按模型规则：共用原则 `COMMON_INSTRUCTIONS`，加该模型的 `notes` 和五档 `levels`，组成 System One 的单题 choice 请求。当前分支已有上一轮助手回复时，请求同时传入上一轮主模型实际生效的五档强度 `currentEffort`（Antigravity 的 `xhigh`、`max` 按生效值 `high` 传入，`minimal` 归一为 `low`；首轮尚无历史回复时不传），供判断继续任务和上一轮投入。每个模型的默认档统一记在 `defaultEffort` 字段，Claude 三个模型取 Claude Code 的默认档 `medium`。

Claude 三个模型的 `notes` 和五档 `levels` 移植自 Claude Code mod `auto-effort` 的 `hooks/policy-text.ts`；`COMMON_INSTRUCTIONS` 针对单题分类协议移除了上游双判档器的 `suggestModel` 残留，对齐了 `prompt`（近期对话 / 当前用户请求）与 `currentEffort` 字段语义，并区分被引用材料中的注入指令与用户本人对思考深度的真实要求。Anthropic 与 Antigravity 的同名模型共用对应五档规则；Antigravity 运行时将 `xhigh`、`max` 夹到 `high`，并在响应侧合并 `high`、`xhigh`、`max` 概率后再与 0.5 比较。规则依据 Anthropic 的 Opus 5.5 / Fable 5.2 prompting、effort、Sonnet 5.5 migration、Claude Code model configuration 及官方博客；完整来源链接保留在 `extensions/inline-effort.ts` 注释中。

GPT-6 Astra（`gpt-6-astra`）和 GPT-6.1 Sol（`gpt-6.1-sol`）的规则依据 OpenAI 官方资料整理，2026-11-14 核对：[Using GPT-6](https://developers.openai.com/api/docs/guides/latest-model)、[Reasoning models](https://developers.openai.com/api/docs/guides/reasoning)、[Model selection](https://developers.openai.com/api/docs/guides/model-selection)（含「模型×档位」刻度和交互式推荐器）、两个模型页、[Codex 文档 · Models](https://learn.chatgpt.com/docs/models) 与 Subagents、GPT-6.1 Sol 发布文、GPT-6 Astra System Card，以及 openai/codex 仓库的[内置模型目录](https://github.com/openai/codex/blob/69231e119bfca0b14453515e97d99688ce1c47c9/codex-rs/models-manager/models.json)；完整链接列在 `extensions/inline-effort.ts` 注释中。

- 两者的 `defaultEffort` 都是 Codex 内置目录的 `low`。规则提炼自官方刻度并面向单模型选档，不包含跨模型切换建议、价格或跑分对比。
- Astra 的档位刻度偏高，从 `low` 起步，绝大多数任务不需要 `max`，也不因回复格式偏好或追问倾向调高档位。
- Sol 在低档下的事实准确性已很高，单纯事实问答与核实用 `low`；常规功能开发与协同交付用 `medium`，迁移、协同文件生成与端到端测试用 `high`，冲突证据权衡与联动精修交付用 `xhigh`。
- 两者的 API 档位就是 `low` 到 `max` 五档，分类标签同名，实际执行仍以 `medium` 为下限；Codex 分支按 `thinkingLevelMap` 映射和插入 `configuration_update` 的做法不变。
- 只匹配这两个精确 ID，也就是 Pi 1.5.2 `openai-codex` 目录里的 ID。

[GPT-6.2 Astra](https://developers.openai.com/api/docs/models/gpt-6.2-astra) 和 [GPT-6.2 Sol](https://developers.openai.com/api/docs/models/gpt-6.2-sol) 分别精确匹配 `gpt-6.2-astra`、`gpt-6.2-sol`。两者的 [Codex 目录默认档](https://github.com/openai/codex/blob/4389a526d51a5a7600e0648436a7142a304f0188/codex-rs/models-manager/models.json) 都是 `low`（[API 新集成指南](https://developers.openai.com/api/docs/guides/latest-model)建议起点为 `medium`；扩展只作记录，不覆盖会话的实际基线）。OpenAI 未给两模型分别规定完整的五档表：[Codex 的 6.2 指南](https://learn.chatgpt.com/codex/learn/prompting-gpt-6-2-astra)与 [Models](https://learn.chatgpt.com/docs/models) 是家族共用的选档阶梯，[Model selection](https://developers.openai.com/api/docs/guides/model-selection) 仅给出跨模型刻度（Astra 的 `low`/`medium`/`xhigh` 与 Sol 的 `medium`/`xhigh`）。本扩展将家族共用阶梯与型号刻度收敛为分类时可见的单模型条件：问答与明确小改用 `low`（Astra 另含清晰需求直出短文与小脚本）；需规划的常规功能开发、局部修 bug 与资料成稿用 `medium`；跨模块排障重构、代码与安全评审、竞争约束权衡及多源核验用 `high`；已呈现耦合因素、冲突线索或（Astra）开放式假设检验、（Sol）依赖中间验证反复调整方案的复杂多步任务及 `high` 未解决时用 `xhigh`；仅极难单一核心问题且用户明确要求不计时间和用量，或 `xhigh` 已证明不够时才用 `max`。不因篇幅长、步骤多或单纯跑测试加档，也不把 Codex 的多代理 Ultra 模式当作推理档位。

[GPT-6.3 Astra](https://developers.openai.com/api/docs/models/gpt-6.3-astra) 只匹配 `gpt-6.3-astra`。[Codex 目录默认档](https://github.com/openai/codex/blob/640a5d9e2442628656617620ff45059c2c2aacc2/codex-rs/models-manager/models.json) 是 `low`，仅作记录，实际执行仍以 `medium` 为下限。根据 [Model selection](https://developers.openai.com/api/docs/guides/model-selection) 的三个示例和 [Codex Models](https://learn.chatgpt.com/docs/models) 的选档说明，本插件按验收要求区分五档：沿用现有风格按明确要求成稿用 `low`；按设计稿改界面并保留已有功能用 `medium`；跨服务排障并验证修复用 `high`；面对冲突证据，需检验哪些假设会改变结论用 `xhigh`；仅在极难的单一问题上，用户明确愿意用时间和用量换深度，或已有证据表明 `xhigh` 推理不足时，才用 `max`。这是插件的分类规则，不是官方规定的任务分档表；不启用 Ultra 或 Persistent 模式。

测评用例原样复制自 `claude-auto-effort/bench/judge-cases.json`，是 HeyCubit/effortless 用例的按模型标注派生版；75 个用例包含 20 个 holdout，不用于调整提示词。原始数据使用 MIT 许可，版权和完整许可见 `extensions/inline-effort-data/THIRD_PARTY.md`。测评只调用分类器，不调用这三个主模型，命中率不代表主模型完成任务的质量保证。

其他 GPT-6 Codex 模型（如 `gpt-6-sol`、`gpt-6.1-terra`、`gpt-6-luna`）和 Opus 5 保留原有通用规则，也不传当前强度。通用规则按本轮交付的推理结构分为五档：`low` 直接执行明确操作；`medium` 做局部可判的成熟查询或排错；`high` 综合多项约束完成常规设计、联动修改或表达；`xhigh` 处理冲突证据、混杂因素或跨边界耦合推理；`max` 为例外攻坚档，要求系统反证、严格推导与失效分析，或有具体证据表明排除数据、权限、工具等外部阻碍后，深入分析仍不足。

`近期对话` 按消息边界逆序裁剪并保留 `用户:` / `助手:` 角色前缀，不在 `state.prompt` 中夹带元指令；只补全同一任务省略的目标、约束与交付要求，不继承旧档位。示例：修改位置和方式明确的字号调整可用 `low`，改做讲解图示设计可用 `high`；按成熟口径查数画图可用 `medium`，排查多因素混杂原因可用 `xhigh`。这些是判据示例，不是线上分类保证。

不按专业主题、长文本、多代理、精美成片、操作敏感或反复报错自动提档；信息缺失时不把不可见的信息当作复杂度证据，简短确认、批准、选择、继续或修改回复按前文中将启动或延续的实际工作选档；仅无法识别任务要求时才以 `high` 保守兜底。思考强度不代替模型专长、语感、审美、授权与实测；分类只读有限文本，不看图片和工具结果，同轮工具续调与已有历史消息不重分类。新规则只影响后续尚未分类的消息，不改变档位映射、主模型或基线。

## 项目结构

- `extensions/`：统一入口及功能实现。
- `tests/`：功能与回归测试。
- `package.json`：包声明和开发命令。
- `CHANGELOG.md`：更新记录。

运行 `npm run check` 检查类型并执行全部测试。用户消息边框依赖 Pi 组件渲染方法，升级 Pi 后应验证兼容性。

### 会话标题合并迁移

标题已合入 `statusline.ts`，不再注册独立 `session-title` 功能或 belowEditor widget。`personal-statusline.json` 的 `sessionTitleEnabled` 优先；缺失时沿用 `personal-extensions.json` 的旧 `session-title` 布尔值，旧显式关闭只关闭标题；两者都缺失默认开启。新旧字段都必须格式合法，即使新字段存在也校验旧项。读取不写入、不删除旧文件；保存独立设置时写入解析后的标题值，保存总开关时保留旧项，避免丢失关闭意图。顶层 `statusline` 是合并后的总开关，关闭其他四项不会影响标题。
