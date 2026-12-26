# Physicshower

**简体中文** | [English](README.en.md)

[![GitHub Stars](https://img.shields.io/github/stars/WangZiCh/physicshower?style=social)](https://github.com/WangZiCh/physicshower/stargazers)
[![GitHub Forks](https://img.shields.io/github/forks/WangZiCh/physicshower?style=flat-square&logo=github&label=Forks)](https://github.com/WangZiCh/physicshower/forks)
[![GitHub Issues](https://img.shields.io/github/issues/WangZiCh/physicshower?style=flat-square&logo=github&label=Issues)](https://github.com/WangZiCh/physicshower/issues)
[![Last Commit](https://img.shields.io/github/last-commit/WangZiCh/physicshower?style=flat-square&logo=git&label=Last%20Commit)](https://github.com/WangZiCh/physicshower/commits)
[![License](https://img.shields.io/github/license/WangZiCh/physicshower?style=flat-square&label=License)](LICENSE)
[![Top Language](https://img.shields.io/github/languages/top/WangZiCh/physicshower?style=flat-square&label=Top%20Language)](https://github.com/WangZiCh/physicshower/search?l=python)

[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![PySide6](https://img.shields.io/badge/PySide6-Qt%206-41CD52?style=flat-square&logo=qt&logoColor=white)](https://doc.qt.io/qtforpython-6/)
[![numpy](https://img.shields.io/badge/numpy-2.x-013243?style=flat-square&logo=numpy&logoColor=white)](https://numpy.org/)

> 面向初中物理教学的电路绘制与仿真工具

在画布上放置电路元件、用导线连接成电路，程序会自动求解并实时显示各元件的电流、电压示数，帮助理解串联、并联及混联电路。

---

## 目录

- [功能特点](#功能特点)
- [元件一览](#元件一览)
- [操作指南](#操作指南)
- [电路求解原理](#电路求解原理)
- [环境要求](#环境要求)
- [安装与运行](#安装与运行)
- [打包为可执行文件](#打包为可执行文件)
- [项目结构](#项目结构)
- [已知限制](#已知限制)
- [GitHub 统计](#github-统计)
- [许可证](#许可证)

---

## 功能特点

- **丰富的电路元件**：电池、电池组、开关、灯泡、定值电阻、滑动变阻器、二极管、电流表、电压表共 9 种元件。
- **自由绘制电路**：点击右侧面板按钮添加元件；在元件端口附近按住左键拖拽即可连接导线，导线严格横平竖直。
- **自动仿真**：添加/删除元件、移动元件、切换开关、增删导线或修改属性后，电路会自动重新求解，无需手动刷新。
- **实时示数**：电流表、电压表直接显示仿真读数；灯泡亮度随实际功率变化。
- **短路提醒**：电池短路（或负载过大）时电池变为橙色警示，不弹窗打断操作。
- **精细交互**：单击开关切换通断，拖拽只移动位置；元件按 10×10 像素网格移动，导线随元件自动跟随。
- **属性窗口**：右键元件可查看/修改其电气参数，如电压、内阻、电阻值、滑动变阻器位置等。

---

## 元件一览

| 元件 | 默认参数 | 属性窗口中可编辑 | 说明 |
| --- | --- | --- | --- |
| 电池 🔋 | 电动势 3V，内阻 0.5Ω | 电压、内阻 | 短路时变橙色 |
| 电池组 🔋🔋 | 电动势 6V，内阻 1.0Ω | 电压、内阻 | 两个电池串联 |
| 开关 🔘 | — | 不可编辑（只读状态） | 单击切换闭合/断开 |
| 灯泡 💡 | 电阻 10Ω | 电阻 | 亮度由实际功率决定，2W 为满亮度 |
| 电阻 ⚡ | 电阻 10Ω | 电阻 | 画布上标注阻值 |
| 滑动变阻器 🎚 | 总电阻 10Ω，位置 50% | 总电阻、位置百分比 | 有效阻值 = 总电阻 × 位置% |
| 二极管 ▶\| | — | 只读电流、电压 | 正极在左、负极在右 |
| 电流表 Ⓐ | 内阻 1e-6Ω | 只读电流、电压 | 理想电流表 |
| 电压表 Ⓥ | 内阻 1e9Ω | 只读电流、电压 | 理想电压表 |

---

## 操作指南

### 鼠标操作

| 操作 | 效果 |
| --- | --- |
| 点击右侧面板元件按钮 | 在画布中心添加一个元件 |
| 左键拖动元件 | 按 10×10 像素网格移动元件，导线自动跟随 |
| 在元件端口附近（20 像素内）按住左键拖拽 | 拉出预览导线，松开在另一端口即可连接 |
| 单击开关 | 切换开关的闭合/断开状态 |
| 右键点击元件 | 弹出菜单：属性 / 删除 |
| 右键点击导线 | 弹出菜单：删除导线 |

### 使用步骤

1. 点击右侧面板中的元件按钮，将元件添加到画布。
2. 在元件端口附近按住鼠标左键拖拽，拉出导线并连接到另一个端口。
3. 拖动元件调整位置，导线会自动跟随。
4. 单击开关切换通断状态。
5. 右键元件打开属性窗口修改参数；电路变化后仿真自动刷新，观察各元件示数。
6. 右侧的 **刷新 🔄️** 可手动重新仿真，**🗑 清空画布** 可一键清除所有元件和导线。

---

## 电路求解原理

采用**改进节点分析法（MNA）**，基于 numpy 求解线性方程组，支持含内阻电源、串并联及混联电路。

求解流程：

1. **节点识别**：使用并查集将所有元件的端口按导线连接关系合并为电路节点。
2. **参考节点**：优先选择电池/电池组的负极作为地节点。
3. **电源建模**：将电池拆分为“理想电压源 + 串联内阻”的模型，引入内部节点。
4. **矩阵填充**：按元件类型将导纳/电压源约束填入 MNA 矩阵，并加入极小电导 `GMIN = 1e-12` 防止浮空节点导致奇异。
5. **二极管迭代**：理想二极管正向电阻 1e-6Ω、反向电阻 1e9Ω，先假设导通求解，再根据两端电压迭代修正状态（最多 10 次）。
6. **结果回写**：计算各元件的电压、电流并写回元件，用于更新示数与绘制。

元件模型：

- 电阻、灯泡：线性电阻
- 滑动变阻器：有效阻值 = 总电阻 × 位置百分比
- 开关：断开时不计入求解，闭合时以极大导纳模拟零电阻
- 电流表 / 电压表：极小 / 极大电阻的理想模型
- 电池短路检测：电流达到 `emf / internal_r` 时标记为短路警告

---

## 环境要求

- Python 3.11+
- PySide6
- numpy

---

## 安装与运行

```bash
pip install PySide6 numpy
python main.py
```

---

## 打包为可执行文件

```bash
pip install pyinstaller
pyinstaller physicshower.spec
```

打包产物位于 `dist/physicshower.exe`。

---

## 项目结构

```
physicshower/
├── main.py        # 主程序入口：主窗口布局与仿真调度
├── canvas.py      # 电路画布：元件管理、导线连接、属性对话框、仿真调度
├── components.py  # 电路元件定义：基类、各元件绘制与交互
├── panel.py       # 右侧元件选择面板
├── solver.py      # 电路求解器（MNA + numpy）
├── physicshower.spec  # PyInstaller 打包配置
├── logo.ico / logo.svg
└── README.md
```

---

## 已知限制

- 仅支持直流稳态电路，不涉及交流电、电容、电感及瞬态过程。
- 二极管采用理想分段线性模型，不模拟真实伏安特性曲线。
- 当前不支持保存/加载电路文件。

---

## GitHub 统计

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=WangZiCh&repo=physicshower&show_icons=true&hide_border=true" alt="GitHub 统计" height="165" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=WangZiCh&repo=physicshower&layout=compact&hide_border=true" alt="主要语言" height="165" />
</p>

<p align="center">
  <img src="https://api.star-history.com/svg?repos=WangZiCh/physicshower&type=Date" alt="Star 历史" width="600" />
</p>

如果这个项目对你有帮助，欢迎点一个 ⭐ Star 支持一下！

---

## 许可证

本项目基于 MIT 许可证开源，Copyright (c) 2026 王子宸。

---

> 说明：代码含有 AI 生成内容。
