# TriBody 三体多 Agent 监工台（便携增强版）

> **开源来源与版权声明（MIT License）**  
> 本项目基于开源项目 **[AFangTeam/TriBody-Agents](https://github.com/AFangTeam/TriBody-Agents)**（原作者：阿方 EricFang / AFangTeam，MIT License © 2026 AFangTeam）进行二次开发与便携化增强。  
> 所有上游核心架构、3D 星盘与原版演示素材版权均归原作者所有；本衍生版本继续完整遵循 MIT License 开源分发。

---

## 这是什么？

**TriBody** 是一套本地运行的「三体多 Agent 协同中枢与 3D 星盘监工台」，帮助同时使用 **Antigravity（Gemini / Claude Opus）** 与 **Codex** 的用户明确分工、保护高配模型额度，并在本地浏览器直观查看三体协作状态：

- **Hub（Gemini · Antigravity）**：日常沟通、需求拆单、研究讨论、回执验收。
- **Executor（Codex）**：多文件写代码、写-跑-修调试循环、数据处理与自动化测试。
- **Advisor（Claude Opus · 高门槛把关）**：仅守视觉与气质、重大方案分叉、两轮返工仲裁与关键定稿审查（`<=3KB` 纯文字简报，避免被日常杂活耗尽额度）。

## 相对上游原版的便携增强亮点

1. **全三体 5h + 周额度（7d）双窗口展示**：三张角色卡片同时显示 5 小时与周额度进度条及各自重置倒计时，移除冗余手动校准按钮。
2. **内置 Codex 本地 `rate_limits` 自动同步**：零凭证、只读解析本机 `~/.codex/sessions` 标准事件中的 `rate_limits`，单进程自动同步 Codex 5h 与周额度，重置时间一过自动刷新回满 `100%`。
3. **零硬编码工具自动探测**：自动发现任意电脑上的 Python 3.10+（含 Conda）、`agy.exe` 与 Codex 桌面端内置 `codex.exe`，后台调用全程静默不闪黑框。
4. **Windows 一键便携启动**：解压后直接双击 `一键启动三体工作台.cmd` 即可自动初始化并打开本地监工台。

## 3 步快速上手（Windows）

1. 前往本仓库右侧 **Releases** 下载最新版 `TriBody-Pro-Portable.zip` 并解压到任意文件夹。
2. 双击根目录 **`一键启动三体工作台.cmd`**（需要 Python 3.10+；若未安装 Antigravity CLI `agy`，按提示输入 `Y` 一键安装即可自动同步 Gemini / Claude 额度）。
3. 浏览器自动打开 `http://127.0.0.1:8765/`（全屏 3D 星盘为 `/orbit`）。如需按个人习惯定制规则，用 Antigravity 打开解压目录并发送：「按本仓库配置我的三体多 Agent 工作流」。

> macOS / Linux 用户可在解压目录终端运行 `bash scripts/setup.sh && bash scripts/start.sh`。

## 致谢与许可

- 上游原项目：[AFangTeam/TriBody-Agents](https://github.com/AFangTeam/TriBody-Agents)（© 2026 AFangTeam）
- 开源协议：MIT License
