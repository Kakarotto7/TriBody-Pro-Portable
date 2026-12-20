# TriBody 三体多 Agent 监工台（研究生科研便携版）

开源声明：本项目基于开源项目 AFangTeam/TriBody-Agents（https://github.com/AFangTeam/TriBody-Agents ，MIT License，原作者 AFangTeam）进行二次开发。上游源码与原版演示图版权归原作者所有，本衍生版本继续遵循 MIT 协议开源。

## 项目定位

这是一个在前人开源基础上持续打磨的衍生版本，未来目标是做一个专属研究生科研工作的三体多 Agent 工作台，围绕做实验、写代码、写论文与严守实验设定红线的真实日常，帮助合理分工 Gemini（中枢）、Codex（执行）与 Claude Opus（高门槛把关）。

## 界面预览

![协同监工台主页](cockpit-dark.png)

![全屏 3D 协同星盘](orbit-fullscreen.png)

## 当前便携增强亮点

1. 全部三张角色卡片同时显示 5h 额度与周额度（7d）及重置倒计时。
2. 内置 Codex 本地 rate_limits 只读解析，单进程自动同步 5h 与周额度，重置后自动回满。
3. 自动探测本机 Python 3.10+、agy.exe 与 codex.exe，无硬编码路径，后台运行不闪窗。
4. Windows 解压后双击「一键启动三体工作台.cmd」即可直接使用。

## 快速上手

1. 在右侧 Releases 下载最新版 TriBody-Pro-Portable.zip 并解压。
2. Windows 双击「一键启动三体工作台.cmd」；macOS / Linux 运行 bash scripts/setup.sh && bash scripts/start.sh。
3. 启动后浏览器会自动打开你本机的本地监工台页面即可使用。
