# NodeVision - Dynamic Noise Typography Lab

NodeVision 是一个开源的动态噪点文字生成实验室。它利用 HTML5 Canvas 技术，通过高密度的随机噪点在浏览器中渲染出独特的动态文字效果。

该项目旨在探索“无序中的有序”，即通过混沌的随机像素点构建出可识别的清晰排版，创造出一种类似赛博朋克或复古信号故障（Glitch）的视觉体验。

![License](https://img.shields.io/badge/license-MIT-blue.svg)

## 功能特点 (Features)

*   **动态噪点渲染**：基于 Canvas 2D 的高性能实时噪点生成。
*   **多种运动模式**：内置多种噪点运动算法，包括流场 (Flow)、线性运动 (Linear)、黑客帝国风格 (Hacker) 和高频抖动 (Vibrate)。
*   **完全可定制**：可实时调整文字内容、字体大小、粗细、噪点密度、运动速度及方向。
*   **智能 GIF 导出**：支持录制当前效果并导出为**完美循环**的 GIF 动图，系统会自动计算最佳循环帧数。
*   **丰富预设**：内置多款精心调制的视觉预设，如 "Flux"（能量流）、"Hacker"（黑客风暴）、"Doomsday"（末日余辉）等。
*   **轻量级**：单文件架构，无复杂依赖，即开即用。

## 快速开始 (Quick Start)

### 在线体验
您可以直接下载本项目中的 `index.html` 文件，用现代浏览器（Chrome, Edge, Firefox, Safari）打开即可开始创作。

### 本地开发
1.  克隆本仓库：
    ```bash
    git clone https://github.com/shuaiplus/NodeVision.git
    ```
2.  直接在浏览器中打开 `index.html`。

## 使用指南 (Usage)

界面分为两个主要部分：
1.  **视图窗口 (Window)**：模拟复古操作系统窗口，展示实时渲染效果。您可以拖拽标题栏移动窗口，或拖拽边缘改变窗口大小。
2.  **控制面板 (Controls)**：右侧的控制栏用于调节各种参数。

### 导出 GIF
在控制面板中找到 "Export GIF" 区域，设置好帧率 (FPS)，点击 **"导出循环 GIF"** 按钮。程序会自动录制并生成一个无缝循环的 GIF 文件供您下载。

## 许可证 (License)

本项目基于 [MIT License](LICENSE) 开源。
这意味着您可以自由地使用、修改和分发本项目的代码，无论是用于个人学习还是商业用途。

---
*Created by [shuaiplus](https://github.com/shuaiplus)*