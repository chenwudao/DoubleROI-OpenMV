# 华工金工实习 · 快速通道识别小车

小车项目涉及两部分工作。OpenMV 端负责图像感兴趣区域（ROI）的识别，STM32 端负责传感器数据处理和运动控制。此仓库派生自 [小组的 STM32 工程](https://github.com/Ryan-Big-Data-grade24-scut/GC--2---2-)，并补充了 OpenMV 方案说明。

## 从哪里开始读

| 想了解的内容 | 对应文件 |
| --- | --- |
| 主控型号和外设配置 | [GC.ioc](GC.ioc)，目标芯片为 STM32F103C8Tx |
| 初始化、串口接收与控制流程 | [Core/Src/main.c](Core/Src/main.c) |
| PID 控制与参数 | [控制代码](User/PID/gc_pid.c) 和 [参数](User/PID/gc_pid_data.c) |
| 测距传感器接口 | [VL53L0X](User/VL53L0X_HAL/) 和 [VL6180X](User/VL618X_HAL/) |
| Keil 工程 | [MDK-ARM/GC.uvprojx](MDK-ARM/GC.uvprojx) |

## OpenMV 的 ROI 方案

[算法笔记](OpenMV%20Algorithms/README.md) 介绍了四个识别脚本，其中 `main2` 使用大框套小框的方式改善识别稳定性。当前 `master` 分支的该目录仅含笔记，尚未包含 `main1.py` 至 `main4.py`。仅凭此仓库可以阅读主控实现，但无法完整复现摄像头端的识别流程。

## 使用说明

欢迎学习参考和复用 OpenMV 的 ROI 稳定性算法。按原项目说明，该方案已有专利布局，请勿用于专利申请或商业用途。
