<div align="center">

# MikuMikuRig

**【Blender 自制插件】傻瓜式 MMD K帧插件**

**[Blender Homemade Plugin] Foolproof MMD Keyframe Plugin**

<img width="617" alt="MikuMikuRig 界面预览" src="https://github.com/user-attachments/assets/08400b7d-e782-4d0c-97f3-99aa8b25f480" />
</div>

## 前言 / Foreword

因为原 0.56 版的 MMR 插件对高版本 Blender 的支持不太好，想要更新这个插件，却发现原代码写得太绝对了——一个不对就崩。而我要的是**稳定性**，不是速度，于是就有了这个 MMR。

> 这个版本的 MMR 插件是**完全重构版**，与小威廉伯爵大佬的版本不相同，功能上有很多区别，请不要看作是 0.56 版的更新。

The original 0.56 version of the MMR plugin did not support higher Blender versions well. I wanted to update it, but found that the code was written too rigidly—any little issue would cause a crash. What I need is **stability**, not speed, so I created this version of MMR.

> This version of the MMR plugin is a **complete rewrite**. It is different from the version by 小威廉伯爵 (Xiao Weilian Bojue), with many functional differences. It should not be seen as an update to version 0.56.

---

## 功能 / Functions

| 功能 | 说明 | Description |
| --- | --- | --- |
| **一键生成控制器** | 为任何骨骼生成 Rigify 控制器 | Generate Rigify controllers for any skeleton with one click |
| **动作导入导出** | 快速导入 / 导出动作 | Import and export actions |
| **更好的 MMD 物理** | 增强版物理模拟 | Better MMD Physics |
| **表演面板** | 更好的形态键管理 | Performance panel (better Morph key) |

---

## 推荐插件 / Recommended Addons

- [MorphRig](https://github.com/RyuuRead/MorphRig) by @RyuuRead — 程序化表情板与 2D 口型摇杆生成器，可直接嵌入 MMR 的 `RIG-*` 骨架与 N 面板。在 MMR 自带的表情面板完成前，推荐用它管理形态键表情。
  Procedural facial board & 2D mouth joystick generator that docks into MMR's `RIG-*` armature and N-Panel. Recommended until MMR's built-in expression panel is finished.

---

## 视频教程 / Video Tutorials

- [视频演示（Bilibili）](https://www.bilibili.com/video/BV1FnzpYKE8R)
- [MMR 插件基础使用教学（Bilibili）](https://www.bilibili.com/opus/1167803398842482693)

---

## 贡献 / Contributing

MikuMikuRig needs contributions such as:

MikuMikuRig 需要以下贡献：

- Document writing / translation 文档撰写/翻译
- Video creation / translation 视频制作/翻译

- Bug reports 错误报告
- Feature requests 功能请求
- Pull requests 拉取请求

---

## 分支状态 / Branch Status

- **Blender 5.2**：当前活跃版本，持续更新 / Actively maintained
- **Blender 4.5**：最终版本为 [4.5-4.10 LTS](https://github.com/XiaoFFGel/MikuMikuRig/releases/tag/MikuMikuRig-4.5-4.10-LTS)，**已停止更新** / Final release, **no longer updated**
- **Blender 3.6**：最终版本为 [3.6-3.10 LTS](https://github.com/XiaoFFGel/MikuMikuRig/releases/tag/MikuMikuRig-3.6-3.10-LTS)，**已停止更新** / Final release, **no longer updated**

---

## 调用项目 / Credits

- [BoneAnimCopy Tool](https://github.com/kumopult/blender_BoneAnimCopy)
- [MMD Tools](https://github.com/MMD-Blender/blender_mmd_tools)
