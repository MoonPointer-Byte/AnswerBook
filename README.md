# 🔮 The Omniscient Tome | 全知之书

> 一个基于手势识别的 3D 沉浸式互动体验。
> A 3D immersive interactive experience powered by Hand Tracking.


## 📖 项目介绍 (Introduction)

**全知之书 (The Omniscient Tome)** 是一个融合了古典神秘学美学与现代 Web 技术的互动艺术项目。

它利用 **Three.js** 构建了一个宏大的 3D 图书馆场景，并通过 **Google MediaPipe** 实现了无需接触的 AI 手势控制。用户可以通过手势隔空浏览、选中并翻阅巨大的魔法典籍，获取随机的神谕指引。

## ✨ 核心特性 (Features)

*   **🧙‍♂️ AI 手势控制**：完全摆脱鼠标键盘，使用手势进行交互。
*   **📚 逼真的 3D 书籍**：程序化生成的皮革纹理、烫金工艺以及物理拟真的翻页动画。
*   **🌟 电影级视觉效果**：基于 Post-processing 的泛光 (Bloom)、体积光照及粒子系统。
*   **🎲 无限神谕**：每次翻开书页，都会通过算法随机生成独特的答案与魔法阵。

## 🎮 操作指南 (Controls)

本项目使用摄像头捕捉手部动作，请确保环境光线充足。

| 手势 | 图示 | 功能 |
| :--- | :---: | :--- |
| **单手张开** (One Hand) | ✋ | **浏览 (Browse)**：左右移动手掌以巡视书库。 |
| **双手张开** (Two Hands) | 🙌 | **开启 (Open)**：双手同时张开，聚焦能量翻开书籍。 |
| **握拳** (Fist) | ✊ | **重置 (Shuffle)**：握拳以重洗命运，关闭书籍。 |

## 🛠️ 技术栈 (Tech Stack)

*   **核心引擎**: [Three.js](https://threejs.org/) - 3D 渲染与场景构建
*   **计算机视觉**: [MediaPipe Hands](https://developers.google.com/mediapipe/solutions/vision/hand_landmarker) - 实时手部骨骼追踪
*   **动画引擎**: [GSAP (GreenSock)](https://greensock.com/) - 丝滑的过场与翻页动画
*   **着色器**: Custom Shaders / Procedural Textures - 程序化生成皮革与纸张纹理

## 🚀 快速开始 (Quick Start)

1.  VScode运行HTML文件

## 📸 截图 (Screenshots)

*静谧虚空*
![Library View](9dc69f8e5fa65bd19d55bfd25421961c.png)

*真理瞬间*
![Open Book](81766fd42f5131d181212cc23612460c.png)

## 📄 许可证 (License)

本项目基于 MIT 许可证开源 - 详见 [LICENSE](LICENSE) 文件。

---
<div align="center">
Made with ❤️ by MoonPointer
</div>
