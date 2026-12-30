# DoubleROI-OpenMV · 快速通道识别小车

[中文](#zh) · [English](#english)

STM32 firmware and OpenMV design notes from a robot car built during an engineering workshop at South China University of Technology.

<a id="zh"></a>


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


<a id="english"></a>

## English

### How the car is organized

The OpenMV camera identifies the passage. The STM32 reads sensor data and runs the motion controller. This fork builds on the [team’s STM32 project](https://github.com/Ryan-Big-Data-grade24-scut/GC--2---2-) and adds notes about stabilizing the camera’s region of interest (ROI).

1. Check [GC.ioc](GC.ioc) for the STM32F103C8Tx target and peripheral assignments. The [Keil project](MDK-ARM/GC.uvprojx) opens the firmware.
2. Follow peripheral setup and interrupt-driven serial reception in [main.c](Core/Src/main.c). The ranging interfaces are [VL53L0X](User/VL53L0X_HAL/) and [VL6180X](User/VL618X_HAL/).
3. Compare the [PID implementation](User/PID/gc_pid.c) with its [parameter file](User/PID/gc_pid_data.c).

### What the camera notes cover

The [OpenMV notes](OpenMV%20Algorithms/README.md) describe four scripts. The second nests a small detection window inside a larger one to stabilize recognition. Only the notes are present on `master`. Replaying the camera pipeline requires the missing `main1.py` through `main4.py` scripts.

The project permits study of the ROI design and asks that it be excluded from commercial use and patent applications.

[返回中文](#zh)
