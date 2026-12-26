# Bochoy Grinder Projects

**English** | [简体中文](README.zh-CN.md)

A central index of applications, firmware, tools, and integrations built around the Bochoy CRYSTAL coffee grinder.

This repository only organizes and links to the related projects. Source code and full documentation are maintained in each project's own repository.

## 1. Bochoy Grinder Decaid Plugin

A Decaid plugin that controls a Bochoy CRYSTAL grinder through a compatible external Bluetooth-to-HTTP gateway.

- Starts and stops grinding, and adjusts the grind setting and motor RPM.
- Reads the current grind setting and RPM through the gateway.
- Includes a test panel for connection checks, device information, parameter changes, and start/stop operations.

[View repository →](https://github.com/xiaoyu830411/bochoy-grinder-decaid-plugin)

## 2. Bochoy Grinder Gateway

An independent, single-grinder Bluetooth-to-HTTP gateway for the Bochoy CRYSTAL. It manages the physical BLE connection and exposes high-level grinder operations to HTTP clients.

- Provides device discovery and binding, parameter loading, smart start, stop, and recheck operations.
- Manages BLE connectivity and persists accepted operations.
- Includes a versioned HTTP contract, schemas, and conformance testing tools.

[View repository →](https://github.com/xiaoyu830411/bochoy-grinder-gateway)

## 3. Bochoy Grinder for Android

An Android app for controlling a CRYSTAL grinder over Bluetooth Low Energy and managing grinding configurations locally.

- Manages beverages, coffee beans, and grinding configurations, including grind setting, motor and feed RPM, and an optional reference dose.
- Supports grinding workflows with one to five steps and on-demand BLE connections.
- Records grinding duration and per-step results in an optional local history.
- Supports English and Simplified Chinese, with a demo mode that does not require hardware.

[View repository →](https://github.com/xiaoyu830411/bochoy-grinder-android)

## 4. Bochoy Grinder for iOS

An iOS app for controlling a CRYSTAL grinder over Bluetooth Low Energy and managing grinding configurations locally.

- Manages beverages, coffee beans, and grinding configurations, including grind setting, motor and feed RPM, and an optional reference dose.
- Supports grinding workflows with one to five steps, with separate preparation and start for each step.
- Records grinding duration and per-step results in an optional local history.
- Supports English and Simplified Chinese, with a demo mode that does not require hardware.

[View repository →](https://github.com/xiaoyu830411/bochoy-grinder-ios)

## 5. Bochoy Grinder MD50ET Local Controller

Firmware for the VIEWESMART UEDX46460015-MD50ET touch knob display, providing a standalone local controller for a Bochoy grinder.

- Pairs with one grinder over BLE, reconnects automatically, and supports status monitoring, parameter synchronization, start, and stop.
- Stores 20 grinding presets and one free-grinding profile, with one to five steps per profile.
- Supports knob, touch, short-press, and long-press interaction, with runtime English and Chinese switching.
- Provides SoftAP-based Wi-Fi provisioning; the LAN HTTP interface is limited to profile synchronization and read-only status.

[View repository →](https://github.com/xiaoyu830411/bochoy-grinder-MD50ESP32-1.5inch-Touch-Knob-Display)

## 6. Bochoy Grinder Emulator

A macOS Bluetooth peripheral simulator for the Bochoy CRYSTAL, designed for client development and integration testing without a physical grinder.

- Emulates the CRYSTAL BLE GATT interface, including reads, writes, and notifications.
- Simulates manual, timed, and smart grinding, as well as grind-setting and apply operations.
- Includes CLI and web consoles with real-time logs, event recording, and English and Chinese interfaces.
- Provides built-in scenarios and fault injection for repeatable testing.

[View repository →](https://github.com/xiaoyu830411/bochoy-grinder-emulator)
