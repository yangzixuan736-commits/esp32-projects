# ESP32 项目总目录

[**打开可搜索的在线手册**](https://yangzixuan736-commits.github.io/esp32-projects/)　·　[中文原理手册](guide.md)　·　[下载离线手册](https://github.com/yangzixuan736-commits/esp32-projects/archive/refs/heads/main.zip)

24 个独立工程，适用于经典 **ESP32-WROOM-32**。点击项目名进入对应仓库，查看接线、配置和完整源码。点击「原理」可直接阅读该项目的工作过程和验证实验。

## 从哪里开始

- **只有核心板**　先试 [P07 信号表](https://github.com/yangzixuan736-commits/esp32-p07-wifi-signal)。用 USB 串口比较房间里不同位置的 Wi-Fi 信号。
- **想做随身热点**　已有 Wi-Fi 时看 [P12 中继路由器](https://github.com/yangzixuan736-commits/esp32-p12-wifi-router)。要用 SIM 卡上网，看 [P20 4G 热点](https://github.com/yangzixuan736-commits/esp32-p20-lte-hotspot)。它需要外接 SIM7600 模组、天线和独立电源。
- **手边有旧手机**　用 [P22 旧手机控制台](https://github.com/yangzixuan736-commits/esp32-p22-phone-panel) 在浏览器里控制灯光和风扇，查看温度变化。

## 全部项目

| 编号 | 项目仓库 | 功能 | 原理与源码 |
| :--- | :--- | :--- | :--- |
| P01 | [五灯氛围灯](https://github.com/yangzixuan736-commits/esp32-p01-ambient-light) | 选色、调光、呼吸和追逐灯效 | [原理](guide.md#p01) · [主程序](https://github.com/yangzixuan736-commits/esp32-p01-ambient-light/blob/main/P01_Ambient/P01_Ambient.ino) |
| P02 | [室温计与高温提醒](https://github.com/yangzixuan736-commits/esp32-p02-thermometer) | 设置阈值，查看温度和报警状态 | [原理](guide.md#p02) · [主程序](https://github.com/yangzixuan736-commits/esp32-p02-thermometer/blob/main/P02_Thermometer/P02_Thermometer.ino) |
| P03 | [联网电子时钟](https://github.com/yangzixuan736-commits/esp32-p03-ntp-clock) | NTP 对时、闹钟和整点报时 | [原理](guide.md#p03) · [主程序](https://github.com/yangzixuan736-commits/esp32-p03-ntp-clock/blob/main/P03_Clock/P03_Clock.ino) |
| P04 | [自动调速风扇](https://github.com/yangzixuan736-commits/esp32-p04-auto-fan) | 自动起转、调速与异常停机 | [原理](guide.md#p04) · [主程序](https://github.com/yangzixuan736-commits/esp32-p04-auto-fan/blob/main/P04_AutoFan/P04_AutoFan.ino) |
| P05 | [双人反应赛](https://github.com/yangzixuan736-commits/esp32-p05-reaction-duel) | 随机亮灯，计时并判定抢跑 | [原理](guide.md#p05) · [主程序](https://github.com/yangzixuan736-commits/esp32-p05-reaction-duel/blob/main/P05_Duel/P05_Duel.ino) |
| P06 | [蓝牙遥控器](https://github.com/yangzixuan736-commits/esp32-p06-ble-remote) | PPT 翻页、切歌和调音量 | [原理](guide.md#p06) · [主程序](https://github.com/yangzixuan736-commits/esp32-p06-ble-remote/blob/main/P06_Remote/P06_Remote.ino) |
| P07 | [Wi-Fi 信号表](https://github.com/yangzixuan736-commits/esp32-p07-wifi-signal) | 用串口比较实时信号和五次平均值 | [原理](guide.md#p07) · [主程序](https://github.com/yangzixuan736-commits/esp32-p07-wifi-signal/blob/main/P07_Signal/P07_Signal.ino) |
| P08 | [电脑性能监视器](https://github.com/yangzixuan736-commits/esp32-p08-pc-monitor) | 电脑负载、手机面板和高负载提醒 | [原理](guide.md#p08) · [主程序](https://github.com/yangzixuan736-commits/esp32-p08-pc-monitor/blob/main/P08_PCMonitor/P08_PCMonitor.ino) |
| P09 | [四键小钢琴](https://github.com/yangzixuan736-commits/esp32-p09-mini-piano) | 弹奏四个音，重播内置旋律 | [原理](guide.md#p09) · [主程序](https://github.com/yangzixuan736-commits/esp32-p09-mini-piano/blob/main/P09_Piano/P09_Piano.ino) |
| P10 | [番茄工作钟](https://github.com/yangzixuan736-commits/esp32-p10-pomodoro) | 专注与休息轮换，支持暂停和调时 | [原理](guide.md#p10) · [主程序](https://github.com/yangzixuan736-commits/esp32-p10-pomodoro/blob/main/P10_Pomodoro/P10_Pomodoro.ino) |
| P11 | [智能家居控制器](https://github.com/yangzixuan736-commits/esp32-p11-smart-home) | 三种场景和独立通道 | [原理](guide.md#p11) · [主程序](https://github.com/yangzixuan736-commits/esp32-p11-smart-home/blob/main/P11_Home/P11_Home.ino) |
| P12 | [Wi-Fi 中继路由器](https://github.com/yangzixuan736-commits/esp32-p12-wifi-router) | 自建热点，用 NAPT 转发 IPv4 流量 | [原理](guide.md#p12) · [主程序](https://github.com/yangzixuan736-commits/esp32-p12-wifi-router/blob/main/P12_Router/P12_Router.ino) |
| P13 | [按键语音助手](https://github.com/yangzixuan736-commits/esp32-p13-voice-assistant) | 离线试音，选配云端中文问答 | [原理](guide.md#p13) · [主程序](https://github.com/yangzixuan736-commits/esp32-p13-voice-assistant/blob/main/P13_Voice/P13_Voice.ino) |
| P14 | [三天天气站](https://github.com/yangzixuan736-commits/esp32-p14-weather-station) | 读取指定地点的天气与降雨概率 | [原理](guide.md#p14) · [主程序](https://github.com/yangzixuan736-commits/esp32-p14-weather-station/blob/main/P14_Weather/P14_Weather.ino) |
| P15 | [自动浇水站](https://github.com/yangzixuan736-commits/esp32-p15-irrigation) | 两点标定、缺水停泵和用量限制 | [原理](guide.md#p15) · [主程序](https://github.com/yangzixuan736-commits/esp32-p15-irrigation/blob/main/P15_Irrigation/P15_Irrigation.ino) |
| P16 | [手机遥控小车](https://github.com/yangzixuan736-commits/esp32-p16-rover) | 按住行驶，松手或断连停车 | [原理](guide.md#p16) · [主程序](https://github.com/yangzixuan736-commits/esp32-p16-rover/blob/main/P16_Rover/P16_Rover.ino) |
| P17 | [颗粒物监测仪](https://github.com/yangzixuan736-commits/esp32-p17-air-monitor) | 校验并显示三种粒径的颗粒物浓度 | [原理](guide.md#p17) · [主程序](https://github.com/yangzixuan736-commits/esp32-p17-air-monitor/blob/main/P17_Air/P17_Air.ino) |
| P18 | [电子宠物「芽团」](https://github.com/yangzixuan736-commits/esp32-p18-pixel-pet) | 喂食、睡觉和接星星小游戏 | [原理](guide.md#p18) · [主程序](https://github.com/yangzixuan736-commits/esp32-p18-pixel-pet/blob/main/P18_Pet/P18_Pet.ino) |
| P19 | [无线文件盘](https://github.com/yangzixuan736-commits/esp32-p19-sd-drive) | 浏览、上传、下载和校验文件 | [原理](guide.md#p19) · [主程序](https://github.com/yangzixuan736-commits/esp32-p19-sd-drive/blob/main/P19_SDDrive/P19_SDDrive.ino) |
| P20 | [4G 随身热点](https://github.com/yangzixuan736-commits/esp32-p20-lte-hotspot) | PPP 拨号和 Wi-Fi 网络共享 | [原理](guide.md#p20) · [主程序](https://github.com/yangzixuan736-commits/esp32-p20-lte-hotspot/blob/main/P20_LTE/P20_LTE.ino) |
| P21 | [多功能桌面助手](https://github.com/yangzixuan736-commits/esp32-p21-desk-assistant) | 一套程序整合温控、天气、闹钟与遥控 | [原理](guide.md#p21) · [主程序](https://github.com/yangzixuan736-commits/esp32-p21-desk-assistant/blob/main/P21_Desk/P21_Desk.ino) |
| P22 | [旧手机控制台](https://github.com/yangzixuan736-commits/esp32-p22-phone-panel) | 本地触摸界面和实时温度曲线 | [原理](guide.md#p22) · [主程序](https://github.com/yangzixuan736-commits/esp32-p22-phone-panel/blob/main/P22_PhonePanel/P22_PhonePanel.ino) |
| P23 | [红外遥控灯](https://github.com/yangzixuan736-commits/esp32-p23-ir-lamp) | 学习五个按键，断电保存映射 | [原理](guide.md#p23) · [主程序](https://github.com/yangzixuan736-commits/esp32-p23-ir-lamp/blob/main/P23_IRLamp/P23_IRLamp.ino) |
| P24 | [温度记录仪](https://github.com/yangzixuan736-commits/esp32-p24-temperature-logger) | 每分钟追加 CSV，可选联网校时 | [原理](guide.md#p24) · [主程序](https://github.com/yangzixuan736-commits/esp32-p24-temperature-logger/blob/main/P24_TempLogger/P24_TempLogger.ino) |

## 使用说明

- **下载源码**　在项目仓库里选择 `Code → Download ZIP`。解压后保留以 `P` 开头的工程子目录，使用 Arduino IDE 打开同名 `.ino`，或用 PlatformIO 打开含 `platformio.ini` 的目录。
- **离线阅读**　下载本仓库的压缩包，解压并双击 `index.html`。原理与实验可以离线阅读，跳转 GitHub 或下载工程需要联网。
- **上板前**　程序已通过编译检查，尚未逐一完成实机验证。断电核对底板引脚、驱动和电源，先备份现有程序。首次使用前请更换示例密码，勿提交个人凭据。
