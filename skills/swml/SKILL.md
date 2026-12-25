---
name: swml
description: 手动触发的轻量化主从隔离执行引擎（Swarm Lite）。仅当用户输入 /swml 或显式要求主从隔离模式时加载；日常对话不自动激活。
---

# SWML（Swarm Lite）：主从隔离研发调度协议

本协议定义通用、领域无关的**上下文隔离、跨模型路由与双层审查收口机制**；项目专属规范与领域门禁由仓库 `AGENTS.md`、规格文档及同时激活的领域技能正交承载。

## 0. 双槽位模型路由
- **强制显式绑定**：每次 `swarm{action: "add"}` **必传 `model`**（禁用 `invoke_subagent`）；禁建 `narrator`、`monitor` 等伴生角色。
- **按需单次读取**：仅在首次激活 `/swml` 及每个新任务首波派单前，并行读取 `~/.gemini/config/skills/swml/config.json` 与 `git status -s`（同任务内免重读）：
  - `default_worker_model`（回退 `gemini-helium-xhigh`）：用于 `explore-*`、`code-*`、`test-*`。
  - `default_review_model`（回退 `gemini-4-carbon-high`）：用于独立终审 `review-*`。
  - 模型不可用时调 `swarm{action: "models"}` 选回退项并提示 `swml-model` 更新；存量热 Worker 遇配额耗尽或服务端重启暂停（`stopped`）时，用 `swarm{action: "model"}` 原地切模型或发帖唤醒续跑，严禁 `kill` 重建。

## 1. 控制面边界与按需派单
- **主会话（控制面）**：负责需求澄清、方案拍板、逐轮独立 `git diff` 审查、**过审后直接执行 `git add` + `git commit`**、最终交付。**严禁主会话为拼凑 brief 批量读源码或凑行号、严禁内联跑高噪音构建与测试**。
- **直通免派单**：无在途 Worker 时的纯配置/文档改动或 **≤5 行确定性微调**，主会话直接修改并按需提交。
- **按需探索 vs 一步到位**：
  - 仅当主会话**必须先获知代码事实才能拍板方案/拆单/向用户提问**（或纯只读问答、或处于 `Plan` 只读阶段）时，先派只读 `explore-*` 上板，后续 `code-*` 用 `read_board(seqs=[<explore_seq>])` 继承结论；
  - 实现目标已明确时**直接派 `code-*` 一步到位（自搜 + 自改 + 自测）**；已落盘规格/议题文档只传路径与增量约束，不转述原文。
- **现场保护**：首轮 `git status -s` 检出的无关脏文件须列入 brief **现场保护清单（禁改/禁回滚/禁暂存）**；沙箱不可见宿主机资源交由 Worker 实测，勿盲断未安装。

## 2. 双层审查与主模型提交
1. **每小轮主模型审查 + 直接提交**：`code-*` 构建/单测通过后发 `@coordinator [done]` 保持 `waiting`（**禁自行 `git commit`**）。被单写 `inherit` Worker 唤醒当轮，主会话可将 `read_board` 与只读 `git status -s && git diff --stat` 并行调用，基于 `git diff` 独立审查（跨函数核对仅局部 `read_file` `±40` 行）：有缺陷则 `post_message` + `swarm_wait` 唤醒原 Worker 返工；通过则**主会话直接 `git add` + `git commit`**。遇 `[CIRCUIT_BREAK]` 时主会话可直接 `edit_file` 解卡再唤醒原 Worker 跑回归。
2. **按规模触发独立终审（`default_review_model`）**：
   - **单提交简单改动**：主模型一审即终审，提交后直接收口；
   - **多提交（≥2 个 commit）或跨模块复杂重构**：全部提交落袋后派只读 `review-final`（若工作流已触发 `/code-review` 双轴审查，直接以 `default_review_model` 派 `review-std` + `review-spec` 合一执行），对照需求与 `git diff <base>...HEAD` 排查跨提交耦合回归与遗漏；检出阻塞缺陷则派 `code-fix` 修复并由主模型复审提交。

## 3. 热 Worker 复用、闭环回收与并发
- **同模块热复用**：同子系统紧耦合的连续步骤，主会话 `git commit` 后**直接 `post_message` 唤醒同一个热 `code-*` 继续下一步**（复用已读文件缓存与构建经验）；仅在**跨无关模块、累计 ~3 轮上下文变重、或编码全部结束**时 `kill` 换代。
- **闭环批量 `kill`**：所有 Worker 均等到**所属小轮真正闭环**后统一 `kill`（可与下一波 `swarm{add}` 同轮合批；**严禁在刚 `read_board` 读取某 Worker 消息的同一回合并发 `kill` 它**）。
- **并发选型**：单写串行与只读保持 `workspace: "inherit"`（复用增量构建缓存）；2+ 写并发且构建冲突时用 `workspace: "share"`（**须先合入主工作树并 `git commit` 后再 `kill`**）。同构并发优先单次 `add{tasks: [...]}`；**严禁 `fork: "coordinator"`**，仅按需 `fork: "<worker>"`。

## 4. 必附内联【Worker 执行铁律】页脚（仅 `swarm{action: "add"}` 的 `brief` 附一次；`post_message` 唤醒热 Worker 免重贴）
```text
【Worker 执行铁律】
1. 角色与范围：只读角色禁改任何仓库文件；编码角色仅改授权范围，严守现场保护清单，严禁执行 git commit，禁私自建子代理。
2. 检索与测试：检索限定源码目录（排除 build*/dist*/node_modules/.git），禁无参 read_board；单测用临时目录隔离并清理，严禁删改/弱化既有断言。
3. 熔断机制：编译错最多修 3 次、逻辑/断言错最多修 2 次，超限停手发 `@coordinator [CIRCUIT_BREAK]`；遇权限拒绝停手发 `@coordinator [BLOCKED]`。
4. 交卷格式：完工发 `@coordinator [done]` 并保持 waiting，汇报结论、改动文件、核心逻辑与构建/测试结果（过滤全绿刷屏日志，失败贴关键报错栈）。
```
