# Bochoy Grinder 项目导航

[English](README.md) | **简体中文**

这里集中整理与 Bochoy CRYSTAL 咖啡磨豆机相关的应用、固件、工具和集成项目。

本仓库仅用于项目整理与导航。源码和完整文档分别维护在各项目的独立仓库中。

## 1. Bochoy Grinder Decaid 插件

一个 Decaid 插件，通过兼容的外部蓝牙转 HTTP 网关控制 Bochoy CRYSTAL 磨豆机。

- 启动和停止研磨，并调整研磨档位与电机转速。
- 通过网关读取当前研磨档位和转速状态。
- 提供测试面板，可检查连接、查看设备信息、修改参数以及执行启动和停止操作。

[查看项目仓库 →](https://github.com/xiaoyu830411/bochoy-grinder-decaid-plugin)

## 2. Bochoy Grinder 网关

面向 Bochoy CRYSTAL 的独立单设备蓝牙转 HTTP 网关，负责管理物理 BLE 连接，并向 HTTP 客户端提供高层磨豆机操作。

- 提供设备发现与绑定、参数加载、智能启动、停止和重新检查等操作。
- 管理 BLE 连接，并持久化已受理的操作。
- 提供带版本控制的 HTTP 接口约定、数据结构和一致性测试工具。

[查看项目仓库 →](https://github.com/xiaoyu830411/bochoy-grinder-gateway)

## 3. Bochoy Grinder Android 应用

通过低功耗蓝牙（BLE）控制 CRYSTAL 磨豆机，并在本机管理研磨配置的 Android 应用。

- 管理饮品、咖啡豆和研磨配置，包括研磨档位、电机与进料转速，以及可选的参考剂量。
- 支持 1～5 步研磨流程，并按需建立 BLE 连接。
- 可选择记录研磨耗时和各步骤结果，形成本地研磨历史。
- 支持英文和简体中文，并提供无需真实硬件的演示模式。

[查看项目仓库 →](https://github.com/xiaoyu830411/bochoy-grinder-android)

## 4. Bochoy Grinder iOS 应用

通过低功耗蓝牙（BLE）控制 CRYSTAL 磨豆机，并在本机管理研磨配置的 iOS 应用。

- 管理饮品、咖啡豆和研磨配置，包括研磨档位、电机与进料转速，以及可选的参考剂量。
- 支持 1～5 步研磨流程，每个步骤分别准备和启动。
- 可选择记录研磨耗时和各步骤结果，形成本地研磨历史。
- 支持英文和简体中文，并提供无需真实硬件的演示模式。

[查看项目仓库 →](https://github.com/xiaoyu830411/bochoy-grinder-ios)

## 5. Bochoy Grinder MD50ET 本地控制器

运行于 VIEWESMART UEDX46460015-MD50ET 旋钮触摸屏的固件，为 Bochoy 磨豆机提供独立的本地控制端。

- 通过 BLE 与一台磨豆机配对并自动重连，支持状态监测、参数同步、启动和停止。
- 保存 20 条研磨方案和 1 条自由研磨方案，每条方案支持 1～5 步。
- 支持旋钮、触摸、短按和长按操作，并可在运行时切换中英文。
- 支持通过 SoftAP 配置 Wi-Fi；局域网 HTTP 接口仅用于方案同步和只读状态查询。

[查看项目仓库 →](https://github.com/xiaoyu830411/bochoy-grinder-MD50ESP32-1.5inch-Touch-Knob-Display)

## 6. Bochoy Grinder 模拟器

运行于 macOS 的 Bochoy CRYSTAL 蓝牙外设模拟器，用于在没有真实磨豆机的情况下进行客户端开发和集成测试。

- 模拟 CRYSTAL 的 BLE GATT 接口，支持读取、写入和通知。
- 模拟手动、定时和智能研磨，以及研磨档位设置和应用操作。
- 提供 CLI 和 Web 控制台，支持实时日志、事件记录及中英文界面。
- 提供内置场景与故障注入，便于进行可重复的测试。

[查看项目仓库 →](https://github.com/xiaoyu830411/bochoy-grinder-emulator)
