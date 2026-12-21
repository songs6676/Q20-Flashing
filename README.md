# Q20-Flashing

一台 Q20 平板换用 crDroid 12.12（Android 16）的实机记录。使用的是面向 ARM64 A/B 设备的社区通用系统镜像（GSI），带 Google 应用。Q20 没有出现在镜像名称里，这次记录仅对应手头这台设备。

[查看实机启动短片](media/boot.mp4) · [查看 Recovery 原图](media/03-recovery.jpg) · [查看初始设置原图](media/04-setup.jpg)

| 原厂 Android Recovery | 新系统首次设置 |
| --- | --- |
| ![平板进入 Android Recovery，屏幕显示恢复出厂设置和关机选项](media/03-recovery.jpg) | ![平板显示 Android 欢迎页和开始按钮](media/04-setup.jpg) |

## 这次留下了什么

- 原厂状态下，Recovery 界面显示的系统版本为 Android 11。项目保留了这台设备的原始分区备份与校验记录。
- 新系统使用了 crDroid 12.12 GSI。短片记录启动画面，右图记录新系统进入初始设置的状态。设备后来已进入日常桌面。
- 进入桌面只能说明这台设备可以启动。相机、音视频、待机和长期稳定性没有完整的测试记录，也无法据此判断其他批次是否兼容。

公开仓库只保留实机记录。原始分区、设备标识、私人桌面信息和系统镜像均未公开。
