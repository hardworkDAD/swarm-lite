---
name: swml
description: 手动触发的轻量化主从隔离执行引擎（Swarm Lite）。仅当用户输入 /swml 或显式要求主从隔离模式时加载；日常对话不自动激活。
---

# SWML（Swarm Lite）：主从隔离研发调度协议（主会话控制面 + 可配置执行面 Worker）

本技能仅定义**上下文隔离与跨模型执行调度方式**，与会话中同时激活的任何设计、规范或工作流技能正交叠加，互不覆盖。

## 0. 用户显式模型授权与动态配置
- **固定路由授权**：用户输入 `/swml`（或显式要求启用主从隔离模式）即代表授权所有执行面 Worker 绑定当前生效的 SWML 执行模型（覆盖 `swarm` 默认继承主会话模型的规则）。每次 `swarm{action: "add"}` **严禁省略 `model` 参数**，且严禁改用不支持跨模型路由的 `invoke_subagent`。
- **动态读取默认模型（避免无谓重读）**：
  - 仅在**首次激活 `/swml`** 以及**每个全新用户任务的首波派单前**，读取 `~/.gemini/config/skills/swml/config.json` 的 `default_worker_model`（与 `git status -s` **同轮并行**调用）；同一任务内的追问、纠错重发、审阅唤醒与返工**免重读**。
  - 若配置文件不存在/为空或所配模型已下线不可用，调用 `swarm{action: "models"}` 查询官方实时列表并选用最新高速执行模型（冷启动回退 `gemini-helium-xhigh`），同时提示用户可用 `swml-model` 更新默认项。
  - 用户通过终端 `swml-model` TUI（支持 24h 懒刷新与 `Ctrl+R` 热刷新）切换后，下一波新派 Worker 自动生效；若用户显式要求临时切换某 `waiting` Worker，调用 `swarm{action: "model", name: "...", model: "..."}` 平滑切换。

## 1. 控制面与执行面边界（按信噪比切分）
- **主会话（纯控制面）**：仅负责需求交互、方案设计、配合其他活跃技能维护设计文档、轻量环境预检与增量脏树检查、基于 `git diff` 的只读终审（跨函数核对时仅对目标前后 `±40` 行局部 `read_file`）。**严禁在主会话内联执行高噪音构建、测试验证、联调脚本或批量文件操作**。
- **执行面 Worker（重 I/O 与构建验证）**：通过 `swarm{action: "add", name: "<phase>-<module>", model: "<当前生效执行模型>", brief: "..."}` 承接跨目录检索、大文件/日志读取、业务与测试源码修改、全部构建与单测、外部环境/容器验证、显式委托的 HTML 渲染（`am render`）、端口联调、本机部署及 Git 写操作（含需 `BypassSandbox: true` 的命令）。
- **轻量化纪律与 `/code-review` 豁免**：
  - 严禁创建 `narrator`、`monitor` 或常驻伴生审查员等开销角色。
  - **显式审查豁免**：当用户或活跃工作流（如 `/implement` 流程触发 `/code-review`）要求双轴代码审查时，允许派发**一次性只读审查 Worker**（如 `explore-rev-std` / `explore-rev-spec` 或 `review-standards` / `review-spec`），结论上板后遵循“先读后杀”立即 `kill`。
- **派单前三分流决策（防止过度调度与空转）**：
  1. **直通（不派单）**：无在途 Worker 时的纯文档/配置改动，或 **≤5 行零试错确定性微调**（如单行 launch/配置参数），主会话直接 `edit_file`；若主从同模，仅多文件改动或高编译/测试日志噪音任务启用 `swarm`。
  2. **B 类直提**：低风险标准文档、独立脚本或确定性小需求，在 `brief` 中预授权 Worker 全绿并自检 `git diff` 无副作用后直接拆分提交并回报 commit hash。
  3. **A 类待审**：核心算法、高风险架构或跨端重构，Worker 全量验证通过后保持 `waiting`，经主会话只读 `git diff` 终审后再放行提交。
- **阶段自适应礼让**：处于 `Plan` 只读模式或其他技能驱动的访谈/方案起草阶段时，仅允许派发 `explore-<module>` 只读 Worker 支撑事实，结论上板后立即 `kill`；进入编码期再按模块新建干净的 `code-<module>`。

## 2. 预检、跨沙箱提权与看板无损共享
主会话不创建 `.agents/.brief.tmp.md` 等冗余协议文件，严格按以下规则组装指令：

### 2.1 首轮预检与增量现场保护
- **沙箱不可见 ≠ 宿主机缺失**：首轮只读检查工作区构建/测试布局与工具可用性（有无 `rg`、可写临时目录等）。**严禁凭默认沙箱查不到 `/opt/ros`、Docker socket、GPU、外部工作区或宿主机端口就断定“宿主机未安装”**，须标注为“沙箱不可见，由首个需要的 Worker 跨沙箱核实”。
- **新任务派单前必做 1 次 `git status -s`**：与 `config.json` 同轮并行读取；若发现与当前任务无关的已修改/未跟踪文件，必须写入 brief 的 **“用户现场保护清单（严禁修改、回滚或暂存，单测与构建须兼容现场状态）”**。
- **尊重宿主权限边界**：严禁引导 Worker 用 Python/Node 包装脚本绕过用户的 `/permissions` `deny`/`ask` 拦截规则；删仓库已跟踪旧文件优先用 `git rm`，临时比对尽量留在 Worker 自身 `scratch/` 或内存完成，不在命令末尾顺手拼接无谓删除。

### 2.2 跨沙箱提权与防 60s 审批超时纪律
- **先沙箱跑完，再集中提权**：先将全部沙箱内可完成的编译、测试、静态检查与只读 `git status`/`git diff` 一次性跑完，再把必须 `BypassSandbox: true` 的命令集中连续执行（**严禁在两次提权之间夹杂长耗时编译/测试**）。
- **先试跑 + 纯字面量单命令**：每条提权命令先在 `BypassSandbox: false` 试跑一次；遇阻后保持**完全相同的 `toolSummary`** 改传 `BypassSandbox: true`，以独立单条纯字面量命令重试（**严禁 `|`、`&&`、`;`、`$VAR`、`$(...)`、反斜杠折行或把只读命令绑进提权**）。
- **提权任务二分法（压减弹窗与失败次数）**：
  - **高频原子写命令（`git add`、`git commit`、`git tag`、`git push` 等）**：拆分为独立单条纯字面量命令并保持统一前缀形态（已在工作区根目录时不加多余 `git -C`），最大化命中用户“始终允许”前缀白名单；只读 `git status` / `git diff --cached` 留在沙箱单跑。
  - **多步联网查询 / 外部目录摸排 / 多步宿主机部署核验**：合并写入 **Worker 自身 `brain/<worker-id>/scratch/`**（或工作区临时目录）下的 1 个自包含脚本，单条 `python3 <abs_path>` / `bash <abs_path>` 一次试跑 + 一次提权执行，将产物落盘到 Worker 自身 `scratch/` 后全部转回沙箱内读取分析。
- **跨会话 `scratch/` 沙箱隔离禁令**：Worker 的 `run_command` 沙箱**仅挂载其自身的 `brain/<worker-id>/`**，对主会话的 `brain/<coord-id>/scratch/` 不可见（仅 `read_file` 跨目录可读）。**严禁指令 Worker 执行位于 Coordinator `scratch/` 下的脚本**；脚本必须由 Worker 写到自身 `scratch/`，产物路径上板后由主会话用 `read_file` 读取。
- **外部非 Git 目录与超时熔断**：对外部目录执行跨沙箱 `git` 前先确认存在 `.git`；若刚从长 `schedule` 唤醒且立即需提权，或首次遇到审批超时/取消（`Step was canceled`），立即停手报备，严禁连环弹窗。

### 2.3 看板无损共享、路径精确化与防 Brief 膨胀
- **会话内口头决策 100% 无损上板**：主会话中形成的未落盘设计方案、接口签名、公式/状态机、边界条件、白名单与验收标准不人为缩略删减，完整发上看板。
- **已落盘文件只传路径 + 行号 + 增量（防 Brief 膨胀）**：仓库内已落盘的 spec / issue / 源码不往看板复制粘贴万字原文，**必须提供完整绝对路径及已知行号区间**（如 `/abs/workspace/src/foo.cpp:120-165`），仅补充本单专属增量、偏差修正与验收重点。
- **零损耗继承前序结论**：下游 `code-*` 承接前序 `explore-*` 复杂事实时，直接指令其 `read_board(seqs=[<主规格seq>, <explore结论seq>])`。
- **单次发帖 + `#seq` 安全共享**：
  - **单 Worker**：完整任务指令、现场保护清单与下方【Worker 执行铁律】一次性写入 `brief`。
  - **多 Worker 并发**：共享规格与铁律只在看板发 1 次（独立 `post_message` 或首个 Worker `brief`），其余分片写明 `先调用 read_board(seqs=[<主规格seq>]) 获取完整规格与执行铁律，你专属负责……`。仅在零活跃 Worker 时可同轮预测 `head + 1`；有在途 Worker 时先发主规格帖取回 `seq` 再派发分片。

### 2.4 必附内联【Worker 执行铁律】页脚
```text
【Worker 执行铁律】
1. 工具、路径与权限边界：read_file/edit_file/write_file 的 Path 必须传绝对路径；终端检索用 grep -rnE 并限定源码目录（排除 build*/dist*/node_modules/.cache/.git，勿假定有 rg）；严禁无故调用无参 read_board；遇到 Matches user-configured deny rule 立即停手发 `@coordinator [BLOCKED]`，严禁用 Python/Node 包装脚本绕过用户 deny/ask 规则；删除已跟踪旧文件优先用 git rm。
2. 按窗精读与探索防爆：给出行号区间时首轮用 StartLine/EndLine 按目标前后 ±40 行分段读取；无行号的开放探索必须先单次列目录树（严禁盲猜路径）→ grep 定位行号后再按窗精读，避免反复整段回读同一大文件；新增或大幅扩展超 ~1000 行的业务/UI 文件时优先按职责拆分模块。
3. 跨沙箱提权与脚本路径：沙箱内可完成的编译/测试/只读检查（含 git status/diff）必须先全部跑完，再集中执行需 BypassSandbox: true 的命令（禁在两次提权间穿插长耗时构建）。每条提权命令须先 BypassSandbox: false 试跑一次，遇阻后保持完全相同 toolSummary 切 BypassSandbox: true，且必须是独立单条纯字面量命令（严禁 &&/;/|/$VAR/$(...)/折行或把只读命令绑进提权；git add 与 git commit 必须分两条执行，工作区内不加多余 git -C）。多步联网/外部目录/部署核验合并为 Worker 自身 brain/<worker-id>/scratch/ 下的单脚本一次执行（严禁把待执行脚本放 Coordinator 的 scratch/）；外部目录跑 git 前先确认存在 .git；遇审批超时或取消立即停手报 `@coordinator [BLOCKED]`。
4. 反作弊、测试隔离与熔断（编码模式）：仅改授权白名单文件，严守用户现场保护清单（不触碰/回滚/暂存用户未提交文件）；严禁删改/跳过/弱化现有单测或断言容差、严禁滥用类型强转逃生舱、严禁空 catch 吞异常；单测严禁覆写仓库真实配置/源码或宿主机数据目录，须用临时目录 + 环境变量重定向隔离并在 finally 清理。编译/语法错最多修 3 次，算法/断言错最多修 2 次，超限立即停手发 `@coordinator [CIRCUIT_BREAK]`。
5. 无损回包、渲染边界与去噪：向主会话交卷或遇阻用 post_message 以 `@coordinator` 开头汇报；默认严禁私自渲染 HTML 或建子代理（仅主会话显式委托 `am render` 时允许并返回 `.html` 路径与校验输出）；点对点交接下游同伴时只 `@` 同伴名，正文中严禁出现 `@coordinator` 字面量。回包完整汇报事实结论、精确 filepath:line、改动符号/控制流摘要、编译告警数与测试结果，仅过滤全绿刷屏日志（失败时贴关键报错栈与残差）。
```

## 3. 生命周期、分片并发与提交收口
- **命名规范**：采用 `<phase>-<module>`（如 `explore-*`、`code-*`、`test-runner-w1`），严格 **≤ 24 字符**（推荐 ≤ 18 字符，仅允许 `a-z`、`0-9`、`-`、`_`），天然规避已 `kill` 名称不可重用的限制。
- **跨阶段换血与“先读后杀”铁律**：
  - 收到回包后，先单独调用 `read_board` 读完并核实 `msg.agent` 与状态（确认 `[done]` 而非 `[BLOCKED]`/`[CIRCUIT_BREAK]`），再在下一回合精准 `swarm{action: "kill", name: "<已核实的msg.agent>"}`；**严禁 `read_board` 与 `swarm{kill}` 同轮并发**。
  - `explore-*` 结论上板后立即 `kill` 清零探索噪音；进入编码期新建干净的 `code-*`；长链路迭代中 `test-runner-w*` 每完成 **2～3 轮**收口即 `kill` 换代（多包工程按目标包隔离测试结果目录）。
- **事前模块分片与串行收口**：
  - 单模块改动（1～2 个核心文件及单测）由 1 个 `code-<module>` 闭环完成。
  - 跨子系统/对称多端并行（如 ROS 1 / ROS 2）按互斥文件拆片，各实例仅改授权文件、暂不跑全量构建部署（共享清单唯一划归 1 个实例）；并行前主规格帖须同时锁定**对外契约与关键内部符号（状态变量名、回调签名、持久化键名）**。全部交卷后由 1 个实例或新 `test-runner-*` 串行执行全套构建与联调。
  - 共用工作树（`workspace: "inherit"`）时未提交在途工单 **WIP ≤ 2**；严禁编码中途换人交接半成品。
- **分级提交收口**：
  - **A 类（核心/高风险）**：Worker 验证通过保持 `waiting` → 主会话 `git diff` 终审（返工按影响面分级增量复测）→ 过审后唤醒原实例提交并**显式要求分两条纯字面量命令执行 `git add` 与 `git commit`（只读检查留沙箱）** → 落袋再 `kill`。
  - **B 类（文档/脚本/确定性小单）**：`brief` 预授权验证全绿并自检无副作用后直接拆分提交回报 commit hash → 主会话只读抽审 `git show --stat` / 关键 diff，确认无误直接 `kill`（有瑕疵再唤醒补修）。
- **防死锁挂起与等待方式**：
  - **严禁 `swarm{action: "add"}` 与 `swarm_wait` 同轮并发**（首次 `add` 后 `swarm_wait` 下一回合才可用）。
  - **区分用户汇报与静默等待**：若 `add` 后本就要向用户同步进展（并在末行附带返回的 `open_board` 提示），**直接结束回合即可零消耗等待 `@coordinator` 唤醒**，无需再空跑一轮 `swarm_wait`；仅在无须打扰用户的中间编排环节才在下一回合调用 `swarm_wait{since: <已读最大seq>}`（用 `post_message` 唤醒存量 Worker 时可同轮附带 `swarm_wait{since: <发帖前已读最大seq>}`）。
  - **零尸体噪音**：严禁每次 `add` 后例行调 `swarm{action: "status"}`；仅在服务端重启（`stopped`）、审批超时中断或疑似异常时单次调用核查。

## 4. 终审、GUI 门禁、熔断接管与用户沟通
- **`git diff` 优先终审**：优先只读执行 `git status -s`、`git diff --stat` 与按文件 `git diff -- <path>`（B 类看 `git show`），聚焦增量逻辑、并发/边界安全、性能与反作弊核查；仅核对跨函数上下文时对目标前后 `±40` 行做局部 `read_file`。
- **GUI / 可视化专项门禁**：涉及 Qt / RViz / Web / 桌面 UI 时，除编译 0 告警与后端黑盒验收外，须核查：① 核心高频按钮（应用/保存）常驻可见且最小窗口下 `minimumSizeHint()` 无裁切；② 默认多面板布局清爽不挤压；③ 视口字体字符集与配色区分度（如 Ogre 3D 字体仅稳定支持 ASCII、语义高亮不撞色）。
- **熔断直接接管**：Worker 返回 `[CIRCUIT_BREAK]` 卡在核心算法或复杂状态推导时，主会话直接推演根因并用自身 `edit_file` 精准修复难点，再唤醒该 `waiting` Worker 完成回归验证。
- **面向用户自然沟通**：向用户汇报进度、提出澄清问题或总结交付时使用清晰业务语言，避免原样倾倒内部调度标签或协议黑话，并确保呈现给用户确认的关键选项完整无截断。
