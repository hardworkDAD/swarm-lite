# SWML (Swarm Lite)

给 [Antigravity](https://antigravity.google/) 用的轻量化主从分工技能（输入 `/swml` 触发），配套 0 延迟终端模型切换工具 `swml-model`。

一句话总结：**让聪明的主模型只当“大脑”——聊需求、定方案、最后看 diff 验收；把翻代码、改代码、跑编译、跑测试这些又长又吵的脏活累活，全都甩给独立的执行面 Worker（默认 `gemini-helium-xhigh`，随时可换）去干。**

> **为什么叫 `swml`？**  
> `swml` 是 **Sw**ar**m** **L**ite 的缩写：敲 `/swml` 只有 4 个字母顺手好记，意思就是“精简版 Swarm”。

---

## 为什么做这个？

平时用 AI 写稍微复杂点的需求，经常会遇到两个头疼问题：

1. **主模型上下文很快被垃圾日志塞满**：翻十几个文件、改几轮代码、跑编译报错几百行，贵又聪明的主模型（Neon / Carbon / Opus 等）上下文一下就脏了，越聊越慢、越聊越糊涂，还特别烧额度。
2. **完整的 Swarm 又太重**：普通开发任务动不动拉起旁白、监控、专职审查员一堆角色，反而啰嗦、耗时、费 Token。

**SWML 的做法很直接：**

- **大脑和手脚分开**：主会话只管和你对齐需求、设计方案和基于 `git diff` 的只读验收；查大文件、改代码、跑构建和测试、修报错、做 Git 提交，全部隔离在可配置模型的执行面 Worker（默认 `gemini-helium-xhigh`）里完成，满屏日志不会污染主对话。
- **不养闲人**：只建真正干活的 Worker，严禁创建旁白（narrator）、监控（monitor）之类的陪跑角色。
- **干完一阶段就换干净的 Worker**：先派只读 Worker 查清楚代码，查完直接销毁；真正写代码时再开全新的 Worker，不把查代码时的废话带进编码阶段。
- **分级提交 + 严格终审**：高风险核心改动由主模型先看 `git diff` 终审（含 GUI 布局/字体/配色门禁）再放行提交；低风险标准改动支持预授权自检后直接提交，显著减少协议空转回合。真碰到改 2~3 次还过不了的硬骨头，Worker 会自动停手交给主模型接管。
- **懂沙箱、护现场**：Pre-flight 明确区分“沙箱隔离不可见 ≠ 宿主机缺失”（避免误判缺 ROS/Docker）；每轮新需求派单前自动跑 `git status -s` 保护用户本地未提交文件，防止误改或无谓 `[BLOCKED]`。
- **小改动不折腾**：只是改改文档，或者 5 行以内一眼看穿的小修改，主模型直接顺手改了，绝不杀鸡用牛刀。

---

## 工作流程长这样

```text
你输入 /swml + 需求
  ↓
主会话（大脑）：读 config.json 模型配置 + git status -s 保护现场 + 对齐需求定方案
  ├─ 需要摸清代码？先派只读 Worker 去查，结论回来就销毁
  ↓
执行面 Worker（手脚）：拿到完整方案，自己去改代码、跑编译、跑单测
  ├─ 编译报错最多修 3 次，逻辑/断言失败最多修 2 次，超限自动停手求助
  ↓
主会话（验收）：优先看 git diff（含 GUI 门禁）确认无误 ➔ 落袋提交 ➔ 销毁清场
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

> 请确保 `~/.local/bin` 在你的 `PATH` 中，之后在任意终端敲 `swml-model` 即可秒开模型选择器。

### 方式二：装成 Antigravity 插件

```bash
git clone https://github.com/hardworkDAD/swarm-lite.git
agy plugin install ./swarm-lite
# 如需 0 延迟终端切换子代理模型，同样把脚本拷到 ~/.local/bin：
mkdir -p ~/.local/bin && cp swarm-lite/bin/swml-model ~/.local/bin/swml-model && chmod +x ~/.local/bin/swml-model
```

### 方式三：只在某一个项目里用

把仓库里的 `skills/swml` 复制到目标项目的 `.agents/skills/swml/` 目录下即可。

---

## 怎么用

- **平时不会乱触发**：这是手动开关，日常聊天完全不会自动启动。
- **干重活时开启**：在 Antigravity CLI 或 IDE 对话里输入 `/swml`（或者直接说“用主从隔离模式”）就会生效。
- **能和其他技能一起用**：它只管“谁来干活、怎么隔离上下文”，和你平时用的 `/tdd`、设计规范、Code Review 技能完全不冲突。

### 0 延迟切换子代理模型（`swml-model`）

Worker 默认模型保存在 `~/.gemini/config/skills/swml/config.json`（默认 `gemini-helium-xhigh`）。在任意终端直接运行 `swml-model`，像原生 `/model` 一样 0ms 秒弹交互选择器：

```bash
swml-model                  # 打开 0 延迟终端 TUI 选择器（↑/↓ 选择、打字筛选、Ctrl+R 刷新、Enter 生效、Esc 取消）
swml-model current          # 查看当前默认子代理模型
swml-model list             # 列出全部内置、同步及自定义模型
swml-model helium-high      # 直接按 ID 或简写一键切换（如 helium-xhigh / hydrogen-high / sonnet-high / opus-high）
swml-model sync             # 立即调用 agy models 同步并缓存最新可用模型（不影响 0ms 启动）
swml-model sync --clear     # 清除本地同步缓存，恢复仅使用内置目录
swml-model --custom <ID>    # 写入任意自定义模型 ID（适配未来新模型）
swml-model reset            # 一键恢复默认 gemini-helium-xhigh
```

> **无感自动更新官方模型（零后台轮询）**：`swml-model` 不安装任何常驻进程或定时任务。只有在你主动打开 `swml-model`（或交互终端运行 `swml-model list`）时，若本地缓存超过 **24 小时**或检测到 `agy` 刚升级，才会自动在后台异步调 1 次官方 `agy models` 并原地热刷新列表（失败自动退避 1 小时；设 `SWML_AUTO_SYNC=0` 可关闭自动刷新，仍可随时按 `Ctrl+R` 或手动运行 `swml-model sync`）。
>
> SWML 会在激活 `/swml` 以及**每轮新任务开始派单前**自动重读 `config.json`——在旁边终端切完模型，下一波新派发的 Worker 立刻生效；如果只想临时切换某个正在等待的在途 Worker，直接在对话里说一声即可（不改默认配置）。

---

## 目录说明

```text
swarm-lite/
├── skills/swml/
│   ├── SKILL.md           # 核心技能协议文件（真正起作用的就是它）
│   └── config.json        # 默认执行面 Worker 模型配置
├── bin/swml-model         # 零延迟原生终端 TUI 模型选择器（纯 Python 3 标准库）
├── plugin.json            # Antigravity 插件信息（支持 agy plugin install）
├── assets/logo.svg        # 插件图标
├── README.md
└── LICENSE                # MIT 协议
```

---

## License

[MIT](LICENSE)
