# 《降维》FLATLAND

[![在浏览器中试玩](https://img.shields.io/badge/▶%20立即试玩-wang--sunyang.github.io%2Fflatland-6c5ce7?style=for-the-badge)](https://wang-sunyang.github.io/flatland/)

**试玩地址：** <https://wang-sunyang.github.io/flatland/>

[English README](README.md) · 单文件、可直接用浏览器打开的多维度交互原型。无需构建工具、无需服务器、除 Three.js CDN 外无外部资源。

> 你在场，世界就显现；你离开，世界就隐没。你不是它的神，你是它的一体。

## 六章

| 章节 | 模式 | 意象 |
|---|---|---|
| 一 · 平面 | `2d` | 界碑与留白：看不见的，也在 |
| 二 · 裂隙 | `iso2.5d` | 等距深度，折叠光墙把柱子压进平面 |
| 三 · 深度 | `3d` | Three.js 真 3D：伸入雾中的轴、呼吸的光点 |
| 四 · 切片 | `slice4d` | 切 W 层看见"另一种可能"的颜色 |
| 五 · 回响 | `echo` | 过去的自己留下轨迹，停下时追上你 |
| 终章 · 降维 | — | 四句主题，世界隐入近黑 |

没有敌人、没有分数、没有失败。这是一个用来"走一走"的地方。

## 操作

| 操作 | 键盘 | 触屏 | 手柄 |
|---|---|---|---|
| 移动 | 方向键 / A D | 左侧虚拟摇杆 | 左摇杆 |
| 跳跃 | 空格 / J | 跳 | A |
| 切换 W 切片 | Q / E | W− / W＋ | LB / RB |
| 慢动作 | L | 慢 | B |
| 切换章节 | 1 – 5 | 顶部章节条 | Select |
| 设置 | Esc / P | 设 | Start |

启动页点「进入」开始；设置面板可调音量、全屏、高性能模式、调试面板。

直接深链到某章：`#mode=2d|iso2.5d|3d|slice4d|echo`，加 `&skip` 跳过序章。
例：`https://wang-sunyang.github.io/flatland/#mode=echo&skip`

## 架构

全部在单个 `index.html` 中，三层画布（`#stage` / `#stage3d` / `#overlay`）+ `AXIS` 命名空间：

- **`IDimensionMode`** —— 五个模式统一实现 `enter / exit / update / render / worldToScreen`，共享逻辑坐标 `(x, y, z)`。
- **`Director`** —— 基于时间轴的演出系统，效果以注册表组合（闪白、震屏、推拉、粒子、冲击波、字幕、钟声、低频轰鸣……）。
- **`Audio`** —— 纯 Web Audio 合成：持续环境底噪随维度换根音，钟声使用非整数泛音比。
- **`Presence`** —— 现实时间回调：隔很久回来，世界会提起你离开多久。
- **`Atmosphere` / `Progress` / `Boot` / `Settings` / `Gamepad` / `TouchControls` / `Store` / `UI`** —— 氛围、六章进度、启动、设置与多端输入。

键盘、触屏、手柄输入合并为统一的限幅向量，任一设备都能完整游玩。

## 仓库文件

| 文件 | 说明 |
|---|---|
| `index.html` | 完整可玩原型 |
| `README.md` | 英文 README（GitHub 默认显示） |
| `降维-核心设计文档.md` | 母题、情绪规范、中国美学底色 |
| `降维-设定大纲与剧本.md` | 世界观与剧本 |
| `降维-技术方案与架构.md` | 技术方案、接口定义、六阶段记录 |
| `降维-代码审查报告.md` | 22 项审查发现与修复记录 |

## 设计底色

刻意做减法：只守一个母题——**你不是世界的主宰，你是它的一体**——用维度的变化而不是文字去说。视觉语言取自中国美学：**留白、虚实、顿悟、大音希声**。
