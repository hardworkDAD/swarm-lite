# SWML (Swarm Lite)

给 [Antigravity](https://antigravity.google/) 用的轻量化主从分工技能（输入 `/swml` 触发），配套 0 延迟双槽位终端模型选择器 `swml-model`。

一句话总结：**让聪明的主模型只当“大脑”——聊需求、定方案、每步审 `git diff` 并亲自 `git commit`；把翻代码、改代码、跑编译、跑测试这些又长又吵的重活甩给高吞吐执行 Worker（默认 `gemini-helium-xhigh`），多步任务全部收口后再由独立终审 Worker（默认 `gemini-4-carbon-high`）做一次跨提交全局体检。**

> **为什么叫 `swml`？**  
> `swml` 是 **Sw**ar**m** **L**ite 的缩写：敲 `/swml` 只有 4 个字母顺手好记，意思就是“精简版 Swarm”。

---

## 为什么做这个？

平时用 AI 写稍微复杂点的需求，经常会遇到两个头疼问题：

1. **主模型上下文很快被源码和构建日志撑爆**：翻十几个文件、改几轮代码、跑编译报错几百行，贵又聪明的主模型（Neon / Carbon / Opus 等）上下文一下就脏了，越聊越慢、越聊越糊涂，还特别烧额度。
2. **原生 `/swarm` 又太重太费额度**：原生 `/swarm` 强制全员继承主会话模型（`Quota Heavy`），还常驻拉起旁白（`narrator`）、监控（`monitor`）和网状互聊的验证员，跑串行工程议题时既啰嗦又烧配额。

**SWML 2.0 的做法很直接：**

- **三层异构分工，省配额且防盲区**：
  - **主会话（大脑）**：对齐需求、拍板方案、每小步亲自审 `git diff` 并直接 `git add` + `git commit`（严禁主会话为拼 brief 去批量读源码凑行号）。
  - **执行 Worker（手脚，默认 `gemini-helium-xhigh`）**：隔离承接搜代码、改代码、跑全量编译与单测，严禁自行 `git commit`。
  - **独立终审 Worker（第二视角，默认 `gemini-4-carbon-high`）**：多提交（≥2 个 commit）或跨模块重构全部落袋后，独立对照原始需求与完整 `<base>...HEAD` 排查跨提交耦合回归与遗漏（单步简单改动主模型一审即终审，不空转）。
- **不养闲人、不套娃**：严禁创建 `narrator`、`monitor` 等陪跑角色，严禁 Worker 私自嵌套生子代理。
- **同模块热复用 + 小轮闭环统一回收**：紧耦合的连续步骤在主会话提交后直接唤醒同一个热 `code-*` 继续下一步（100% 复用已读文件缓存与构建经验）；跨模块、满 ~3 轮变重或阶段结束时，等小轮真正闭环后统一合批 `kill`。
- **按需探索，不读双倍代码**：只有主会话必须先拿到代码事实才能拍板方案/拆单时才派只读 `explore-*`；目标明确时直接派 `code-*` 一步到位。
- **护现场、硬熔断、小改动直通**：首轮自动 `git status -s` 保护本地未提交脏文件；编译错最多修 3 次、逻辑/断言错最多修 2 次，超限停手交主会话接管；≤5 行确定性微调或纯文档/配置改动主会话直接顺手完成。

---

## 工作流程长这样

```text
你输入 /swml + 需求
  ↓
主会话（大脑）：读 5 行 config.json 双槽位配置 + git status -s 保护现场 + 拍板方案
  ├─ 需先摸清代码才能定方案？派只读 explore-* 上板，code-* 按 #seq 零损耗接力
  ↓
执行 Worker（默认 Helium XHigh）：自搜 + 自改 + 跑编译单测（禁 git commit）➔ waiting 交卷
  ↓
主会话（逐轮把关）：并行读看板与 git diff 审查 ➔ 主会话直接 git commit
  ├─ 同模块下一步？直接唤醒原热 Worker 继续  │  已完成全部步骤？闭环 kill
  ↓
独立终审 Worker（默认 Carbon High，多步/跨模块任务触发）：全局审 <base>...HEAD ➔ 交付
```

---

## 安装方式

选一种你顺手的就行：

### 方式一：装成全局 Skill + 终端 `swml-model` 命令（推荐，最省事）

```bash
git clone https://github.com/hardworkDAD/swarm-lite.git
mkdir -p ~/.gemini/config/skills ~/.local/bin
cp -r swarm-lite/skills/swml ~/.gemini/config/skills/swml
cp swarm-lite/bin/swml-model ~/.local/bin/swml-model
chmod +x ~/.local/bin/swml-model
```

> 请确保 `~/.local/bin` 在你的 `PATH` 中，之后在任意终端敲 `swml-model` 即可秒开双槽位模型选择器。

### 方式二：装成 Antigravity 插件

```bash
git clone https://github.com/hardworkDAD/swarm-lite.git
agy plugin install ./swarm-lite
mkdir -p ~/.local/bin && cp swarm-lite/bin/swml-model ~/.local/bin/swml-model && chmod +x ~/.local/bin/swml-model
```

### 方式三：只在某一个项目里用

把仓库里的 `skills/swml` 复制到目标项目的 `.agents/skills/swml/` 目录下即可。

---

## 怎么用

- **平时不会乱触发**：这是手动开关，日常聊天完全不会自动启动。
- **干重活时开启**：在 Antigravity CLI、Kettu 或 IDE 对话里输入 `/swml`（或者直接说“用主从隔离模式”）就会生效。
- **领域无关、正交叠加**：本协议只管“上下文隔离、跨模型路由与双层审查收口”，不硬编码特定框架规则，和你项目里的 `AGENTS.md`、`/tdd`、`/code-review` 完全正交配合。

### 0 延迟双槽位模型配置（`swml-model`）

双槽位默认模型保存在精简的 5 行 `~/.gemini/config/skills/swml/config.json` 中（官方模型同步缓存独立存放在 `~/.cache/swml/models_cache.json`，不污染主会话读取开销）：

- **执行 Worker**（`default_worker_model`）：默认 `gemini-helium-xhigh`
- **终审 Review**（`default_review_model`）：默认 `gemini-4-carbon-high`

```bash
swml-model                      # 秒开双槽位 TUI（Tab / ← / → 切槽位、Space 原地保存、Enter 确认退出、Ctrl+R 刷新）
swml-model review               # 直接打开 [终审 Review] 槽位的交互式 TUI
swml-model current              # 同时查看当前执行 Worker 与终审 Review 默认模型
swml-model list                 # 列出全部模型（标记 [W] 执行 / [R] 终审）
swml-model helium-high          # 一键切换执行 Worker 模型
swml-model review neon-high     # 一键切换独立终审 Worker 模型
swml-model sync [--clear]       # 调用 agy models 同步（或清除）本地模型缓存
swml-model [review] --custom ID # 写入任意自定义模型 ID
swml-model reset [--all]        # 恢复执行默认（加 --all 同时恢复执行与终审默认）
swml-model review reset         # 恢复终审默认 gemini-4-carbon-high
```

> **无感自动更新官方模型（零后台轮询）**：只有在你主动打开 `swml-model`（或终端运行 `swml-model list`）且缓存超过 **24 小时**或检测到 `agy` 升级时，才会在后台异步调 1 次 `agy models` 原地热刷新（设 `SWML_AUTO_SYNC=0` 可关闭自动刷新）。

---

## 目录说明

```text
swarm-lite/
├── skills/swml/
│   ├── SKILL.md           # 核心调度协议（43 行高信噪比精简版）
│   └── config.json        # 双槽位默认模型配置（执行 Worker + 终审 Review）
├── bin/swml-model         # 零延迟双槽位终端 TUI 模型选择器（纯 Python 3 标准库）
├── plugin.json            # Antigravity 插件元数据（v2.0.0）
├── assets/logo.svg        # 插件图标
├── README.md
└── LICENSE                # MIT 协议
```

---

## License

[MIT](LICENSE)
