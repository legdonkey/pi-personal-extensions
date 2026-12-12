# effort（使用者版）事实清单

当前版本：缓存读取下降仅提示读数，每会话至多一次，不中止分类。依据：`extensions/inline-effort.ts` 的 `cacheNotified` 与 `tests/inline-effort.test.mjs` 的「缓存读取下降每个会话只提示一次，后续继续调档」。

Pi 1.6.1 起的 Codex 调档（本机 Pi 1.10.0）：Pi 把会话第一个档位放在顶层 reasoning.effort，之后档位不变就不写 configuration_update，末尾项只在本轮档位变化时出现。本扩展先由顶层和非末尾的 update 算出已生效档位（ext:1097-1101），决策与 Pi 本轮档位不同时：有末尾项则替换，替换后等于已生效档位就删除（ext:1111-1115）；无末尾项时，没有同 provider、api、model 的历史档位就改顶层（ext:974-976、ext:1116），否则追加（ext:1117）；message_end 写回 providerThinkingLevel（ext:1176-1180）。Pi 侧依据：@earendil-works/pi-ai@1.10.0 dist/api/openai-responses-shared.js:171-182、326-358，dist/api/openai-codex-responses.js:402-409、434。依据测试：test「Pi 1.6.1+ 首轮调整顶层档位并写回，下一轮重放与工具续调保持前缀」(test:2252)、「Pi 1.6.1+ 无末尾项且有历史档位时追加 update，工具续调删除冗余末尾项」(test:2283)、「Pi 1.6.1+ 仅使用同 provider、api、model 且有档位的助手回复判断历史档位」(test:2305)、「Pi 1.6.1+ 决策与原生档位相同时，无末尾项的 payload 原样返回且不写回」(test:2318)。Pi 1.6.0 的形态（顶层固定 medium、末尾总有一项）沿用替换或删除末尾项，依据 test「Pi 已在末尾追加 configuration_update 时只替换该项档位，并把实际档位写回助手回复」「Pi 末尾 configuration_update 的档位与决策相同或尚无决策时不改写 payload，也不写回」。正文按这条路径描述；「在用户项前插入」和「未调整」是 Pi 1.6.0 之前或关闭 compat.supportsMidConvoEffort 时的路径。1.6.0 依据：2026-11-21 用 Pi 1.6.0、gpt-6.2-astra 实测：三轮决策 medium、max、medium 各对应一条 configuration_update，历史原位重放，缓存命中 93% 到 98%。

路径缩写：`ext` = `extensions/inline-effort.ts`，`entry` = `extensions/pi-personal-extensions.ts`，`test` = `tests/inline-effort.test.mjs`。技术版出处见 `docs/extensions-guide/src/effort.facts.md`。`report` = Codex worker 历史汇报 `/tmp/pi-inline-effort-worker-report.md`（用于 Fable 验证，不作为本次最新测评来源）。`latest` = 本次任务提供的 2026-11-14 最新 Jev 实测数据（`typesafe/jev-1.14`、Pi 1.5.2）；本次只同步该数据，不重新运行付费测评。

## 它能帮你什么

- 会话关闭后不再启动分类，也不采用迟到的分类结果 —— ext:867-897, ext:946-1044；test「会话关闭后，原位分类跳过迟到的上下文事件和分类结果」。
- 分类标签仍为 low、medium、high、xhigh、max；主请求最低使用 medium，失败、超时及恢复旧 low / minimal 决策也受下限约束，会话基线不变（ext:118-121, ext:487-505, ext:519-526, ext:988；test:1631-1663） —— ext:115, ext:451-461
- 给每条新用户消息选一个档位；同一批进入请求的新消息共用一次分类结果，空白消息不分类 —— ext:978-1037, ext:982, ext:995；test:976-982；README.md:119, README.md:123
- 只调整思考强度，主模型不变 —— README.md:90；ext:679-701, ext:1049-1148
- 图 1 的三条消息和档位是示例；「把 hello 转成大写」是「测试分类模型可用性」的固定样例 —— ext:816
- 两套规则：Opus 5.5、Sonnet 5.5、Fable 5.2、GPT-6 Astra（`gpt-6-astra`）和 GPT-6.1 Sol（`gpt-6.1-sol`）以及 6.2 Astra、Sol 和 6.3 Astra 用按模型规则；Opus 5 和其他 GPT-6 Codex 模型用通用规则（四档常规工作 + max 例外） —— ext:233, ext:246-404, ext:438-461；test:1696-1746
- 6.2 两个精确 ID（`gpt-6.2-astra`、`gpt-6.2-sol`）各有 `notes` 与五档 `levels`，Codex 默认 `low`（不覆盖会话基线）：结合家族共用指南与 Model selection 型号刻度整理为分类时可见条件——问答与明确小改用 `low`，常规功能开发、局部修 bug 与整理资料用 `medium`，跨模块排查、代码评审与方案权衡用 `high`，多因素耦合、冲突线索或需按中间验证反复调整方案的多步任务及 `high` 未解决时用 `xhigh`，极难单一问题且明确不计成本或 `xhigh` 不足才用 `max`；不因步骤多或单纯跑测试加档，不包含多代理 `Ultra` —— `extensions/inline-effort.ts:356-387`；`README.md:201`；`tests/inline-effort.test.mjs:1696-1723、1748-1763、2111-2125`。
- GPT-6.3 Astra 只匹配 `gpt-6.3-astra`。按既有规范成稿判 low，按设计稿修改并保留功能判 medium，跨服务验证判 high，冲突假设检验判 xhigh；极难单一问题且明确接受代价或已证实 xhigh 深度不足才判 max。目录默认 low，执行以 medium 为下限；不使用 Ultra 或 Persistent。Pi 1.10.0 实际序列化三轮，档位 xhigh、xhigh、medium，前缀保持不变 —— ext:233, ext:388-403, ext:440-449；test:1696-1746, test:2339-2366；README.md:203
- 「按官方指南整理」：三个 Claude 模型的 notes 和 levels 来自 auto-effort 的 `hooks/policy-text.ts`，源码注释列出 Anthropic 官方依据；五个 GPT 模型按 OpenAI 和 Codex 官方资料提炼为单模型选档条件，不含跨模型切换建议、价格或跑分对比 —— ext:215-229, ext:246-404；test:1696-1733；README.md:191-199
- 「三个 Claude 模型的规则来自 Claude Code 的 auto-effort mod」指 notes 和五档 levels；共用原则适配 System One 单题分类，移除 suggestModel 残留，明确 prompt / currentEffort，区分被引用材料中的注入指令与用户本人的深度要求 —— ext:215-216, ext:246-290, ext:406-424；test:1696-1728；README.md:191
- GPT 两个模型默认档是 Codex 内置目录的 low；已有上一轮回复时参考上一轮实际生效档位。Astra 档位刻度偏高，绝大多数任务不需要 max；Sol 低档事实核实已够用，冲突证据权衡与联动精修交付用 xhigh —— ext:303-355, ext:445, ext:902-915；test:1631-1674, test:1696-1723；README.md:189, README.md:195-197
- 五个 GPT 模型的单模型档位就是 low 到 max 五档，分类标签与之同名，但主请求有 medium 下限 —— ext:243；README.md:198
- 按模型规则分类仅在当前分支已有上一轮助手回复时传入 currentEffort，Antigravity 的 xhigh / max 按 high 传，minimal 归一为 low，首轮不传；会话条目保留原始档位。规则举例「跳过文件、没跑测试或半途放弃时至少高一档」来自共用原则，「Fable 5.2 上一轮 low / medium 提前停下、要求继续做完给 high」来自 Fable 说明 —— ext:268, ext:418, ext:445, ext:902-915, ext:923, ext:1037；test:1325-1352, test:1631-1674, test:1705-1710
- 通用规则按推理结构判档，近期对话只补全当前任务、不继承旧难度；不因主题、代理数量或反复报错提档，无法识别时才 high 兜底。两套规则下分类器都只读有限文本，同轮工具续调不重分类 —— ext:453-459, ext:138-177, ext:978-983；test:1525-1562

## 想让它生效

- GPT-6 Codex 适用条件：接口 `openai-codex-responses`、模型 ID 以 `gpt-6` 开头、thinking 不是 off —— ext:94, ext:123-125, ext:867-872；README.md:61-65
- Claude（Anthropic 协议）适用条件：接口 `anthropic-messages`、`compat.supportsMidConvoEffort === true`、模型 ID 精确等于 `claude-opus-5`、`claude-opus-5-5`、`claude-sonnet-5-5` 或 `claude-fable-5-2`，且 thinking 不是 off —— ext:127-131, ext:867-872；README.md:61-66；test:195-215, test:1676-1694
- Claude（Antigravity）适用条件：provider `antigravity`、接口 `antigravity-api`、模型 ID 精确等于 `claude-opus-5-5` 或 `claude-sonnet-5-5`，且 thinking 不是 off；需先安装并启用带 legacy streamSimple 注册的 pi-antigravity，本机使用 0.11.0；不新增其他模型 —— ext:133-136, ext:867-872；README.md:61, README.md:67-69；test:1247-1446
- 三个分支都需要 OpenRouter 认证；Codex 另需 `openai-codex` 登录；分类器走 OpenRouter —— README.md:61；ext:95
- 示例启动命令 `pi --model openai-codex/gpt-6.1-sol --thinking medium` 是 GPT-6 Codex 示例 —— README.md:69-73
- 「查看分类模型与状态」输出「适用」或「当前主模型或 thinking 不适用」；「适用」只检查主模型和 thinking，不检查登录、分类器连通 —— ext:750, ext:867-872
- 确认步骤：「测试分类模型可用性」检查分类器；发消息后看 🧠 段的档位，切换警告只表示首选报错，回退成功时采用 Jev 档位；未获合格结果才沿用最近档位（不显示「未调整」）；Pi 1.6.0 之前 Codex 出现「未调整」表示请求对齐失败、这次没有调整、按基线发出 —— ext:812-823, ext:988, ext:1023, ext:1037, ext:1119-1122, ext:1137-1148
- Codex 按 Pi 的请求形态改写：会话第一轮改顶层 effort，之后替换、删除或追加 input 末尾的 `configuration_update`（ext:1097-1117、ext:1176-1180；test「Pi 1.6.1+ 首轮调整顶层档位并写回，下一轮重放与工具续调保持前缀」(test:2252)、「Pi 1.6.1+ 无末尾项且有历史档位时追加 update，工具续调删除冗余末尾项」(test:2283)、「Pi 1.6.1+ 仅使用同 provider、api、model 且有档位的助手回复判断历史档位」(test:2305)、「Pi 1.6.1+ 决策与原生档位相同时，无末尾项的 payload 原样返回且不写回」(test:2318)），Pi 1.6.0 之前在当前用户消息前插入；Anthropic 协议分支只修改 Pi 已生成的末尾空 system 消息中的 `output_config.effort`，不改顶层 output_config、thinking、历史消息或 thinking blocks —— ext:1049-1148；test:1086-1138
- Antigravity 是独立分支；扩展临时包装插件原生 streamSimple，只改匹配主请求的 options.reasoning，由插件按 runtime ID 路由；max 和 xhigh 夹到 high，不改会话 thinking 或历史上下文 —— ext:679-701, ext:964-969；test:1247-1287；README.md:90, README.md:92
- Anthropic 协议分支内部重建或重试复用原模型快照；流式切模型后旧回复仍保存实际档位；Pi 的 `max_tokens: 1` 缓存预热回放不干预。因无请求 ID，`max_tokens: 1` 主请求也不自动调整，待 Pi 暴露请求 ID 后再区分 —— ext:674, ext:873-898, ext:1049-1075, ext:1189-1195；test:1173-1217；README.md:96
- Anthropic 官方文档明确 `claude-opus-5`、`claude-opus-5-5`、`claude-sonnet-5-5` 支持逐消息 effort 并保持此前缓存前缀；所需 beta 由 Pi 发送 —— README.md:114；https://platform.claude.com/docs/en/build-with-claude/effort#change-effort-mid-conversation-beta
- Fable 5.2 只在 Anthropic 协议分支：依据 Pi 1.5.2 目录 `supportsMidConvoEffort: true` 和本地序列化结果接入；没有向 Fable 发出真实请求，真实缓存命中未验证；Antigravity 不支持 Fable —— ext:130, ext:133-136；tests/fixtures/fable-5-2.pi-1.5.2.json；test:1676-1694；README.md:114；report「Fable 验证」
- 保留缓存前缀不保证 100% 命中；TTL、最小 token 数和其他提示变更仍影响命中 —— README.md:98, README.md:112
- Gemini 4 Argon 已存在，但官方资料只明确 implicit cache；未找到改变 thinking_level 保缓存的明确官方承诺，因此不支持。这是缺证，不是证明会丢缓存 —— README.md:116；https://ai.google.dev/gemini-api/docs/latest-model
- 仅 Codex：`configuration_update` 不能和服务端自动压缩、自动截断或 `/responses/compact` 一起用；Pi 客户端压缩不受影响 —— README.md:127
- 功能默认开启，可在 `/personal` 里关闭 —— entry:43, entry:88-90, entry:164-186

## 状态栏的 🧠 段

- 格式：实际档位与基线不同时 `🧠 实际 · 基线 基线值 · 分类器`，相同时 `🧠 基线值 · 分类器` —— ext:698, ext:1073, ext:1108, ext:1147；test:158, test:179, test:1097
- 基线 = Pi 当前的 thinking 设置，会话中修改 thinking 后基线随之变化（每次请求读取） —— ext:988, ext:1089
- 仅 Codex、Pi 1.6.0 之前：「未调整」表示这次请求没能调整，按基线发出 —— ext:1119-1122；test:272
- Pi 自带的 thinking 显示只反映基线 —— README.md:90
- 恢复会话或切换模型后 🧠 段被清空；满足适用条件的下一次请求后显示 —— ext:873-898, ext:684-700, ext:1049-1148
- 分类器一栏取最近一次决策；空白消息和等待超时的决策显示「未分类」 —— ext:109-114, ext:988-1037, ext:1014-1016, ext:698, ext:1087, ext:1147

## 想看现在的状态

- 「查看分类模型与状态」显示是否适用、后续分类器、失败回退策略、当前分支最近决策（档位 · 分类器） —— ext:736, ext:746-754
- 「测试分类模型可用性」固定使用通用规则与公开样例「把 hello 转成大写。」，隔离主模型、会话历史和同效概率合并，不写决策、不改强度 —— ext:438-453, ext:488-505, ext:812-823；test:864-914；entry:66；README.md:79
- 录屏 effort-status：二级菜单五个设置项加「禁用此功能并重载」；输出适用、后续分类 openrouter/liquid/d1-ultra、失败回退 Jev（仅本次）、最近决策「尚无」（录制环境配置） —— docs/extensions-usage/media/effort-status.png；ext:750；entry:63-69

## 想换分类器

- `/personal` → 原位思考强度 → 「选择分类模型」打开选择器，选择 Jev、d1-ultra、Mammoth 27B 或 Decider v1.2；Enter 保存（Pi 选择框通用按键），Esc 放弃 —— ext:825-858；README.md:78
- Jev 默认，四个分类模型均按输入计费；统一通过选择器切换 —— ext:13-38, ext:59, ext:825-858；README.md:124
- 新选择对所有会话生效，从下一条未分类的消息开始，已有消息的档位不变 —— ext:858, ext:935, ext:983；README.md:118
- Pi 正在工作时不能切换、测试或测评 —— ext:755-759, ext:853-855；README.md:118
- 菜单速查表四行对应四个菜单项 —— entry:64-66, entry:68；tests/personal.test.mjs:329
- 录屏 effort-model：二级菜单五个设置项；标题「思考分类模型（全局） · 当前：openrouter/liquid/d1-ultra」，四项 Jev / d1-ultra / Mammoth 27B / Decider v1.2，光标浏览至 Mammoth 27B 后回到 Jev，底部提示 enter select，Esc 回到二级菜单、不保存；默认是 Jev —— docs/extensions-usage/tapes/effort-model.tape；media/effort-model.mp4、effort-model.png；ext:59, ext:835-840；entry:63-69

## 分类失败怎么办

- 首选非 Jev 模型超时或服务出错时显示安全原因、提示正在切换到 Jev 并单跳回退一次 Jev；仍失败才沿用当前档位并警告 —— ext:96, ext:533-559, ext:988-1037；README.md:121
- 档位无效与把握不足（有效结果在同效档位合并后概率仍未达 0.5）均不触发 Jev 回退，直接沿用当前档位；无效结果发一次警告，低置信度静默。各已定义候选概率须为 [0, 1] 内有限数，总和不超过 1（容许 1e-6 浮点误差，其他候选可为 undefined）；Antigravity 将 high / xhigh / max 概率合到 high 后比较 0.5，所有主模型将 low、medium 合到 medium —— ext:467-506, ext:546-550, ext:1023；test:307-345, test:748-769, test:976-1051, test:1289-1323；README.md:121
- 当前档位 = 当前分支上一次决策，没有就是基线 —— ext:988
- 对话照常进行（沿用后照常发出请求） —— ext:1011-1036, ext:1037
- 警告显示 HTTP 状态码和白名单中文原因（携带 Guardrail 关键词时优先归类为「OpenRouter 策略或白名单限制」）；首选非 Jev 模型超时或报错先提示「正在切换到 openrouter/typesafe/jev-1.14」，最终无合格结果时沿用，只列出实际错误或结果无效，不把低置信度列为错误。未知错误不透出服务原文 —— ext:194-212, ext:537-559；test:646-746, test:1448-1523
- 警告里建议在 `/personal` → 原位思考强度 → 「选择分类模型」或「测试分类模型可用性」中检查 —— ext:1023
- 已兼容 Pi 原生只读界面上下文；旧会话仍出现 `Cannot set property ui` 时，更新扩展后执行 `/reload` 并重发消息 —— ext:926-932；test:2025-2109（原生 ExtensionRunner 上下文验证 input、context_with_system、通知缓冲及取消隔离）；README.md:119
- 提交时就在 input 事件后台分类；发请求时最多再等 5 秒，超时沿用当前档位、丢弃迟到结果，同一会话只提醒第一次；提醒原文「分类等待超过 5 秒，本次沿用 〈当前档位〉；分类已中止，迟到结果不再采用。」（图注示例填 medium） —— ext:97, ext:946-955, ext:1005-1020；test:1565-1629

## 代价和隐私

- 提交时后台分类，发请求时最多再等 5 秒；后台每个分类模型仍限时 15 秒，回退可能额外消耗 Jev 额度 —— ext:96, ext:97, ext:533-559, ext:1007；README.md:119, README.md:122
- 判档测评也消耗 OpenRouter 额度 —— ext:767；README.md:81
- 消耗 OpenRouter 额度，四个分类模型均按输入计费，价格以 OpenRouter 为准 —— ext:13-38；README.md:120, README.md:124
- 发送当前消息和之前最多 6 条用户或助手消息的文本，可能含业务信息；近期消息按消息边界从最新向前裁剪并保留 `用户:` / `助手:` 前缀，`state.prompt` 只含对话标题与文本，不夹带括号内元指令 —— ext:147-177；test:369-411；README.md:120, README.md:209
- 不发送系统提示词、工具输出、思考内容和图片数据 —— ext:138-156, ext:994；README.md:120；test:369-411

## 本轮补充

- 章节导语「不用这些模型可以跳过本章」指 GPT-6 Codex、Anthropic 协议分支的四个指定 Claude 模型和 Antigravity 分支的两个指定 Claude 模型以外的情况 —— ext:867-872（不适用时不分类）；README.md:61-68
- 图 3 对照行：Pi 自带 thinking 显示是基线，实际档位看 🧠 段 —— README.md:90；ext:698, ext:1108, ext:1147
- 换分类器步骤条（↑↓ 选择、Enter 保存、Esc 放弃）—— docs/extensions-usage/media/effort-model.png（录屏底部提示 enter select / escape/ctrl+c cancel）；ext:837-841

## 单一入口（/personal）

- 本项目只注册 `/personal`；原位思考强度的操作都在 `/personal` → 原位思考强度 的菜单项里 —— entry:43, entry:63-69, entry:130-139
- 菜单项：查看分类模型与状态、选择分类模型、测试分类模型可用性、运行判档测评 —— entry:64-66, entry:68；tests/personal.test.mjs:329
- 录屏 effort-status：/personal → 原位思考强度 → 二级菜单 → 查看分类模型与状态，显示失败回退 Jev（仅本次）、最近决策尚无；2026-11-14 在临时 agent 目录（未复制凭据文件）用 Pi 1.5.2 重录，tape 高度 740，仅查看示例配置，不验证模型可用性；技术版素材与使用者版逐字节相同 —— docs/extensions-usage/tapes/effort-status.tape；两版 media/effort-status.png；ext:746-754；entry:63-69。
- 录屏 effort-model：选择器标题当前 d1-ultra，列出四项模型，光标浏览至 Mammoth 27B 后回到 Jev，Esc 回到二级菜单；二级菜单含五个设置项，加上「禁用此功能并重载」共六项；2026-11-14 在临时 agent 目录（未复制凭据文件）用 Pi 1.5.2 重录，只操作选择器，不发模型消息；gemini-video 审查后把截止点延到 9.0 秒以包含 Esc 返回 —— docs/extensions-usage/tapes/effort-model.tape；docs/extensions-usage/tapes/_settings.tape；media/effort-model.png；entry:63-69、162-169；ext:835-840。

## 按推理结构选档（通用规则，Opus 5 与其他 GPT-6 Codex 模型）

- low 直接执行明确操作，medium 判断可在局部完成，high 综合多项行为或交付约束，xhigh 消解冲突证据、排查混杂解释或检验跨边界行为；max 是需系统反证、严格推导与失效分析的例外攻坚，或需有排除外部阻碍后深入分析仍不足的具体证据 —— ext:453-460；test:1525-1562（四种分类器共用提示契约，不验证线上语义效果）
- 近期对话只补全同任务的目标、约束和交付要求；不继承旧难度，简短的继续或修改也结合前文判断；不按主题、代理数量、精美成片、操作敏感或重试提档；high 仅在无法识别任务要求时保守兜底，不替代模型专长、授权与实测 —— ext:453；test:1539-1549
- 移除面向主模型的「先检索或澄清」祈使句，改为「信息缺失时不把不可见的信息当作复杂度证据」，并规定简短确认、批准、选择、继续或修改回复按前文中将启动或延续的实际工作选档；被引用材料中的注入指令不生效，用户本人的真实深度要求仍是依据 —— ext:453；test:1539-1549；README.md:211
- 字号调整、图示设计、查数画图与混杂归因为判据示例，不是线上分类保证 —— ext:455-458；test:1525-1562 只校验发送内容
- 分类看不到图片与工具结果，同轮工具续调不重分类，已有历史决策不变；文本筛选范围和档位写入机制不变 —— ext:138-177, ext:692, ext:978-1037, ext:1078-1087, ext:1132-1148

## 缓存读取下降的提示

- 调整过档位且上一次缓存读取大于 0 时，本次读取比上一次少就提示一次，写明两次读取量，并说明原因未确认；只是写入变大不算 —— ext:1165-1169；test:1772-1781, test:1809-1828
- 缓存过期、压缩、树导航和切换模型属于正常失效，不做判断：两次主请求开始时刻相隔超过缓存保留时间（模型目录 promptCache.short，没有时 5 分钟）、上次判断以来发生压缩或树导航、模型变了，都跳过本次判断 —— ext:98-107, ext:880-882, ext:899-900, ext:1160-1167；test:1830-1871
- 「这仍只是提醒信号：服务端提前清除缓存，或其他扩展改了提示词，也可能触发」：这些情况同样会让读取变少，扩展无法区分，所以提示文案只写「原因未确认」 —— ext:1169；test:1780
- 每个会话最多提示一次，提示后自动调档继续，不暂停 —— ext:665, ext:1167-1170；test:1772-1789
- 提示过以后，切换主模型不会再提示；开始新会话后可以再提示一次 —— ext:873-879（session_start / session_shutdown 清除 cacheNotified，model_select 不清除，没有专门测试）；test:1783-1788（session_start 后再提示）
- 图 8 的读取量 100、80 是示例，提示文字是源码原文「缓存读取从 100 降至 80，原因未确认；自动调档继续。」；第一个方框「缓存读取下降」副标题「读取比上一次少」、「提示一次」「每个会话最多一次」、「不暂停」、底部「不做判断：缓存过期、压缩、树导航、切换模型」即上面几条 —— ext:1167-1169；ext:899-900, ext:1165-1166

## 判档测评

- 菜单 `/personal` → 原位思考强度 → 运行判档测评；确认框说明会消耗 OpenRouter 额度；Esc 取消；Pi 工作时不能运行；只在终端界面 —— entry:68；ext:755-799；test:1918-1997
- 75 个用例 × Opus 5.5 / Sonnet 5.5 / Fable 5.2 三套规则 = 225 次分类；只调用分类器；结果显示命中率、偏低、偏高、无效数、中位耗时 —— ext:568, ext:598-633；test:1890-1916
- 明细在 agent 目录的 `inline-effort-bench` 文件夹，不含用例原文 —— ext:801-804；test:1945-1986
- 测评期间首选分类器失败也不逐条弹出切换警告；回退到 Jev 的次数和原因分布写在结束时的汇总里，首选非 Jev 分类器时多一行回退统计；图注中的「225 次 / HTTP 429」是示例 —— ext:533-538, ext:557, ext:603-606, ext:635-651, ext:778-781；test:1890-1916, test:1945-1986
- 用例原样来自 auto-effort（HeyCubit/effortless 用例的按模型标注版），MIT 许可全文在 `extensions/inline-effort-data/THIRD_PARTY.md`；20 个 holdout 不用于调整提示词 —— extensions/inline-effort-data/THIRD_PARTY.md；README.md:205
- 实测（2026-11-14，Jev `typesafe/jev-1.14`，Pi 1.5.2）：Opus 5.5 74/75（98.7%）、holdout 20/20（100%）、中位 417ms；Sonnet 5.5 64/75（85.3%）、17/20（85.0%）、413ms；Fable 5.2 71/75（94.7%）、20/20（100%）、438ms；225 次调用约 0.016 美元 —— latest；docs/extensions-usage/src/05-effort.html:414-424；ext:625-633（统计口径）；test:1890-1916
- 命中率只说明结果和标注一致，不代表主模型完成质量 —— README.md:205

## 改名与兼容

- 配置文件为 agent 目录下的 `inline-effort.json`；升级后原有设置自动保留（旧 `jev-inline-effort.json` 和旧开关仍能读取） —— ext:45-58, ext:72；entry:121-122；README.md:172、182-184
- Esc 逐级返回，取消不保存；设置保存后回到二级菜单，重载后结束导航；批量开关从一级进入时取消返回一级，直接 switches 取消退出 —— tests/personal-navigation.test.mjs；tests/personal.test.mjs「统一入口按开关注册五项功能」

## 自动回退与安全原因

- 只有合法档位和合法概率分布才可归为低置信度；同效档位合并后仍低于 0.5 时静默沿用，达到 0.5 可采用。各已定义候选概率须为 [0, 1] 内有限数，总和不超过 1（容许 1e-6 浮点误差）；非法概率分布、截断或缺答案视为结果无效。结果无效与低置信度均不触发 Jev 回退，直接沿用最近档位并持久化（结果无效发一次警告，低置信度静默），恢复和工具续调不重复分类 —— ext:467-506, ext:546-550；test:307-345, test:748-769, test:976-1051。
- 固定样例测试仅低置信度时返回普通 info 提示，不发 warning、不回退，不写决策或改变状态 —— test:864-888。

- 首选非 Jev 模型（`d1-ultra`、`mammoth-27b`、`decider`）在请求超时或服务报错时，依次尝试首选模型、Jev（`typesafe/jev-1.14`），先发切换 warning；Jev 返回低置信度时仅警告首选模型的真实错误并沿用当前强度，Jev 返回结果无效或报错时合并列出两条错误并沿用。每模型独立 15 秒，最多约 30 秒；全局选择不变，下条新消息重新尝试首选 —— ext:533-559；test:646-746, test:801-820。
- 回退成功记录 classifier=jev、fallbackFrom=首选模型键；状态栏显示 `Jev（〈首选模型〉 回退）`。恢复和工具续调沿用，不破坏历史前缀；Claude、Antigravity 同样生效 —— test:771-799, test:844-862。
- HTTP 429 显示服务限流、携带 Guardrail 关键词的 404/403 显示 OpenRouter 策略或白名单限制、5xx 显示上游服务异常；未知原因明确提示未识别。不输出服务端原文或凭据。回退警告在 Jev 调用前出现；成功后显示实际模型和档位，未获合格档位时只列出实际错误或结果无效，低置信度不警告 —— ext:194-212；test:646-746, test:1448-1523。
- 用户取消或生命周期切换不继续回退，不写迟到决策或显示完成通知；已经发出的切换提示保留。空白输入不调用、配置无效不尝试任何模型 —— test:347-367, test:504-531, test:822-842。
- 固定样例可用性测试走同一回退流程，固定用通用规则并隔离主模型与历史；不把 Jev 成功说成首选模型成功，不改会话决策、状态或基线 —— ext:812-823；test:864-914, test:1448-1523。
- 图 6 底部说明「当前档位：上一条消息的档位；没有上一条消息时，用基线」：当前强度取最近一次决策，没有决策时取基线，两者都取下限 medium，所以基线为 low 时实际是 medium，页面这句没有写出下限；使用版页面没有演示区，演示在技术版页面 —— ext:988, ext:119-121；test:1631-1650（minimal 基线首轮取 medium）；docs/extensions-usage/src/05-effort.html:335

- 本轮重录 personal-menu、personal-switches、statusline-style，后者包含第五项标题开关及状态栏标题；其他认证/聊天录屏保留历史画面并在紧邻图注中标明标题位置已变化，不伪造模型调用 —— docs/extensions-usage/tapes/；两版页面可见历史录屏图注。
- 删除原视频审查后（/personal 一级菜单和批量开关各少一项），在按 _settings.tape 创建的临时 agent 目录重录 personal-menu、personal-switches、statusline-style、clickable-paths-status、effort-status、effort-model，画面中一级菜单为五项功能加「批量功能开关」；前三个录制前移除了临时目录里的凭据文件，后三个保留凭据文件但不发送模型消息；随后重录 auto-name-model、auto-name-status（旧画面的一级菜单还有已合并的「右下角会话标题」），保留凭据文件但不发送模型消息，两个 tape 去掉一级菜单里多余的一次下移；未重录的只剩 chat-turn —— docs/extensions-usage/tapes/；docs/extensions-usage/media/；extensions/pi-personal-extensions.ts:16-47

## 朗读构建

- 原朗读缓存使用 Plus 音色 `longanhuan_v3.1`。0.8.4 仅对技术版 effort-01r、effort-01s 和使用版 effort-02a、effort-02f 使用工作台默认豆包音色合成，再临时挂接这四段构建，未改脚本默认音色。原缓存键、合并与时长校验见 docs/extensions-guide/build.mjs:20-21, 84-100, 125-146；文案见 docs/extensions-guide/src/06-effort.html:20-21、docs/extensions-usage/src/05-effort.html:19,24。
