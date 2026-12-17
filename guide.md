# ESP32 中文原理手册

[返回项目总目录](README.md)　·　[在线搜索](https://yangzixuan736-commits.github.io/esp32-projects/)　·　[下载离线手册](https://github.com/yangzixuan736-commits/esp32-projects/archive/refs/heads/main.zip)

每一章先梳理信号流向，再结合实际函数讲解处理过程。实验中的现象是根据程序推导的预期结果。动手前请先查看对应仓库的接线和安全说明。

<a name="contents"></a>

## 章节目录

[P01 五灯氛围灯](#p01)　·　[P02 室温计与高温提醒](#p02)　·　[P03 联网电子时钟](#p03)

[P04 自动调速风扇](#p04)　·　[P05 双人反应赛](#p05)　·　[P06 蓝牙遥控器](#p06)

[P07 Wi-Fi 信号表](#p07)　·　[P08 电脑性能监视器](#p08)　·　[P09 四键小钢琴](#p09)

[P10 番茄工作钟](#p10)　·　[P11 智能家居控制器](#p11)　·　[P12 Wi-Fi 中继路由器](#p12)

[P13 按键语音助手](#p13)　·　[P14 三天天气站](#p14)　·　[P15 自动浇水站](#p15)

[P16 手机遥控小车](#p16)　·　[P17 颗粒物监测仪](#p17)　·　[P18 电子宠物「芽团」](#p18)

[P19 无线文件盘](#p19)　·　[P20 4G 随身热点](#p20)　·　[P21 多功能桌面助手](#p21)

[P22 旧手机控制台](#p22)　·　[P23 红外遥控灯](#p23)　·　[P24 温度记录仪](#p24)

<a name="p01"></a>

## P01 · 五灯氛围灯

[项目仓库与接线](https://github.com/yangzixuan736-commits/esp32-p01-ambient-light)　·　[主程序](https://github.com/yangzixuan736-commits/esp32-p01-ambient-light/blob/main/P01_Ambient/P01_Ambient.ino)　·　[下载工程](https://github.com/yangzixuan736-commits/esp32-p01-ambient-light/archive/refs/heads/main.zip)

**主要器材**　五颗 WS2812B

> 手机选色 → 网页校验参数 → 计算每颗灯的亮度 → WS2812B 灯带

1. **接收手机指令**　ESP32 自己开热点并提供控制网页。手机把改动发到 `/control`，`control()` 会检查亮度是否在 0～100 之间、颜色是否由六位十六进制数字组成。合格的设置才会写入变量，随后网页从响应中读回当前状态。
2. **算出每颗灯的亮度**　`animateLamp()` 把颜色拆成红、绿、蓝三个分量，用同一个比例 `gain` 缩放，调暗时就能大致保持原来的颜色。呼吸模式再乘上随时间平滑变化的系数，让亮度在设定值的十分之一和全部之间往返。
3. **让亮点沿灯带移动**　追逐模式用 `(now / 230) % 5` 算出最亮的灯珠编号。除法把毫秒换成步数，取余让编号从 4 回到 0。`board::pixel()` 给其他四颗灯的各颜色分量取约十二分之一，衬托出移动的亮点。

**动手验证**　选晴蓝、亮度 20% 和追逐模式，随后关闭浏览器。观察同一颗灯连续两次最亮的间隔，预计约为 1.15 秒。五步走完一圈，手机断开后灯效仍由板子独立计算。

[返回手册目录](#contents)　·　[返回项目总目录](README.md)

<a name="p02"></a>

## P02 · 室温计与高温提醒

[项目仓库与接线](https://github.com/yangzixuan736-commits/esp32-p02-thermometer)　·　[主程序](https://github.com/yangzixuan736-commits/esp32-p02-thermometer/blob/main/P02_Thermometer/P02_Thermometer.ino)　·　[下载工程](https://github.com/yangzixuan736-commits/esp32-p02-thermometer/archive/refs/heads/main.zip)

**主要器材**　DS18B20、蜂鸣器

> DS18B20 测温 → 校验读数 → 比较报警与解除阈值 → 数码管和蜂鸣器

1. **把测温分成两步**　`board::temperature()` 先让 DS18B20 开始测量，记下约 800 毫秒后的读取时间。等待期间，主循环仍能处理按键。到时间再读回九个字节，用循环冗余校验检查传输是否出错，并把带符号的温度原始值除以 16，换算成摄氏度。
2. **给报警留出回差**　温度达到 `limitC` 时，程序将 `alarmOn` 设为真。降到 `limitC - 1` 才解除报警。两个门槛之间保留上一次的状态，这样即使读数在上限附近来回波动，蜂鸣器也不会反复启动和停止。
3. **单独记录静音状态**　`silenced` 只控制本次报警是否发声，温度显示仍会更新。读数无效时，程序显示横线并暂停提示音，保留之前的报警状态，避免把传感器断线当作室温已经下降。

**动手验证**　假设室温稳定在 24.5 ℃，先把上限调到 25 ℃，此时应安静。再降到 24 ℃ 触发报警，随后调回 25 ℃。室温虽然低于上限，提示音仍会继续。调到 26 ℃ 后应停止，这就是回差的作用。

[返回手册目录](#contents)　·　[返回项目总目录](README.md)

<a name="p03"></a>

## P03 · 联网电子时钟

[项目仓库与接线](https://github.com/yangzixuan736-commits/esp32-p03-ntp-clock)　·　[主程序](https://github.com/yangzixuan736-commits/esp32-p03-ntp-clock/blob/main/P03_Clock/P03_Clock.ino)　·　[下载工程](https://github.com/yangzixuan736-commits/esp32-p03-ntp-clock/archive/refs/heads/main.zip)

**主要器材**　Wi-Fi、数码管、蜂鸣器

> 网络时间服务器 → 系统时钟 → 每分钟判断一次 → 显示时间与报时

1. **从网络取得时间**　`serviceNetwork()` 在首次连上无线网络后调用 `configTime()`，让系统在后台向时间服务器校时。`UTC_OFFSET_SECONDS` 默认设为八小时对应的秒数，`localtime_r()` 据此把时间戳换算成北京时间。校时后短暂断网，系统时钟仍会继续走。
2. **每分钟只判断一次**　主循环每秒运行很多次。`epoch / 60` 用整数除法舍去秒数，结果与 `lastMinute` 不同时才检查提醒。程序还要求当前秒数不超过 3，避免刚连上网络时补响已经过去大半分钟的闹钟。
3. **安排不同的提示音**　闹钟和整点报时重合时优先响闹钟。`ringing` 记录是否正在提醒，`lastBeep` 控制两次短音间隔约 800 毫秒。程序每轮都能检查按键，因此不必等满 30 秒才能停铃。

**动手验证**　校时成功后，把闹钟设在接下来一两分钟内并开启。响铃时按一次 K3，再看串口打印的闹钟时间。分钟数应保持不变，这一分钟内也不会再次响铃。停铃操作已经消耗了这次按键。

[返回手册目录](#contents)　·　[返回项目总目录](README.md)

<a name="p04"></a>

## P04 · 自动调速风扇

[项目仓库与接线](https://github.com/yangzixuan736-commits/esp32-p04-auto-fan)　·　[主程序](https://github.com/yangzixuan736-commits/esp32-p04-auto-fan/blob/main/P04_AutoFan/P04_AutoFan.ino)　·　[下载工程](https://github.com/yangzixuan736-commits/esp32-p04-auto-fan/archive/refs/heads/main.zip)

**主要器材**　温度探头、电机和驱动

> 温度读数 → 判断启停 → 计算占空比 → 驱动器调节风扇

1. **判断是否允许起转**　`speedFor()` 同时查看温度、暂停开关和上一次的运行状态。读数无效、用户暂停或温度降到 `startC - 2` 时，程序清除运行标记并返回零。停下后必须重新达到 `startC` 才能启动，减少温度小幅变化引起的频繁启停。
2. **先起转再调速**　电机从静止开始转动时需要克服静摩擦。`startedAt` 记住启动时刻，前 500 毫秒给出 100% 的驱动指令。起转后以 45% 为下限，温度从启动点升高 8 ℃ 的过程中，指令逐渐增加到 100%。
3. **把百分比变成电脉冲**　`board::fan()` 把百分比换算成 0～255 的控制值。ESP32 在 GPIO16 上输出每秒两万个周期的脉冲，改变每个周期内高电平的占比。电机驱动器据此供电，实际转速还受负载影响。

**动手验证**　保持电机电源断开，只用串口看指令。假设室温稳定在 24 ℃，把启动点从 25 ℃ 调到 24 ℃，应先看到 100%，约半秒后变为 45%。再把启动点降到 20 ℃，公式取整后的结果应为 72%。

[返回手册目录](#contents)　·　[返回项目总目录](README.md)

<a name="p05"></a>

## P05 · 双人反应赛

[项目仓库与接线](https://github.com/yangzixuan736-commits/esp32-p05-reaction-duel)　·　[主程序](https://github.com/yangzixuan736-commits/esp32-p05-reaction-duel/blob/main/P05_Duel/P05_Duel.ino)　·　[下载工程](https://github.com/yangzixuan736-commits/esp32-p05-reaction-duel/archive/refs/heads/main.zip)

**主要器材**　按键、彩灯、蜂鸣器

> 随机等待 → 亮灯计时 → 读取两个按键 → 判断抢跑、胜负或平局

1. **给按键分工**　开始键和复位键通过 `board::pressed()` 读取，电平稳定至少 22 毫秒后才确认按下，避免触点抖动造成重复操作。两名选手的按键则用 `board::down()` 直接读取，尽量让计时结果接近第一次按下的时刻。
2. **区分抢跑和有效反应**　`state` 记录当前比赛阶段。程序用 `esp_random()` 选取 2000～5000 毫秒的等待时间，期间仍然检查按键。在 `READY` 阶段按下会判抢跑。发出绿灯信号后，程序记下 `goAt` 并进入 `GO_NOW`，这时才开始计算成绩。
3. **给平局留出时间**　首次检测到选手按键时记下 `firstAt`。另一个键若也在 5 毫秒内被检测到，就判平局。`finishRound()` 显示的是 `firstAt - goAt`，等待另一人的时间不会加到成绩里。

**动手验证**　用同一个 K1 做对照。第一局在黄灯时按，红灯下的数字 `1` 代表抢跑者编号。第二局等绿灯亮后再默数一秒按下，蓝灯下应显示约一千毫秒。两局黄灯持续多久都不会计入有效成绩。

[返回手册目录](#contents)　·　[返回项目总目录](README.md)

<a name="p06"></a>

## P06 · 蓝牙遥控器

[项目仓库与接线](https://github.com/yangzixuan736-commits/esp32-p06-ble-remote)　·　[主程序](https://github.com/yangzixuan736-commits/esp32-p06-ble-remote/blob/main/P06_Remote/P06_Remote.ino)　·　[下载工程](https://github.com/yangzixuan736-commits/esp32-p06-ble-remote/archive/refs/heads/main.zip)

**主要器材**　四个按键、蓝牙电脑

> 按键消抖 → 选择翻页或音乐模式 → 蓝牙发送按下和松开报告

1. **识别一次按键**　`board::pressed()` 只在按键稳定地从松开变为按下时报告一次。主循环还会检查 K3 和 K4 是否同时按住，等 30 毫秒再确认。切换模式后，`combo` 会保持到两键都松开，防止按住不放时连续切换。
2. **选择电脑能读懂的格式**　ESP32 通过低功耗蓝牙把自己声明为人机接口设备。描述表 `keymap` 告诉电脑怎样解释两份输入报告。编号 1 用八个字节表示键盘状态，编号 2 用一个字节中的不同位表示音量和切歌操作。变量 `slideMode` 决定 K1、K2 使用哪一份报告。
3. **发送按下与松开**　`sendButton()` 先调用 `report.notify()` 通知电脑按下了哪个键。约 45 毫秒后，它把报告内容清零再发一次，让电脑知道按键已松开，避免一直重复翻页。

**动手验证**　在自己的电脑上打开一份多页文档，进入翻页模式。按住 K2 两秒，页面应只向下移动一次。松开片刻再按一次，才会继续向下移动。对比两次操作，就能看到一次按键事件与持续按住的区别。

[返回手册目录](#contents)　·　[返回项目总目录](README.md)

<a name="p07"></a>

## P07 · Wi-Fi 信号表

[项目仓库与接线](https://github.com/yangzixuan736-commits/esp32-p07-wifi-signal)　·　[主程序](https://github.com/yangzixuan736-commits/esp32-p07-wifi-signal/blob/main/P07_Signal/P07_Signal.ino)　·　[下载工程](https://github.com/yangzixuan736-commits/esp32-p07-wifi-signal/archive/refs/heads/main.zip)

**主要器材**　核心板、已有无线网络

> 已连接的 Wi-Fi → 读取 RSSI → 保存最近五次读数 → 串口和灯光提示

1. **读取接收信号强度**　连上家中接入点后，程序约每秒调用一次 `WiFi.RSSI()`，得到以 dBm 表示的信号强度。这里采用对数刻度，数值从 −70 升到 −60，接收功率约变成原来的十倍。程序只接受大于 −127 且小于 0 的读数。
2. **用五个位置保存最近的样本**　数组 `samples` 存放读数，`nextSlot` 指向下次写入的位置。每写一次，程序就把位置加一再对 5 取余。从末尾回到开头时，新值刚好覆盖最旧的值，连续运行也只需要五个存储位置。
3. **平滑短时波动**　`displaySignal()` 用实际样本数 `countSamples` 作分母，求出这些 dBm 读数的算术平均值并四舍五入。刚连接时只算已有的读数，断线后清空样本，避免旧位置的数据影响新一轮显示。

**动手验证**　保持板子位置不变，在串口记录连续六行有效的 `Now` 值，期间不要按键。用第 2～6 行的五个数相加再除以 5，四舍五入后应与第 6 行的 `mean(5)` 一致。第 1 行已经被新样本替换。

[返回手册目录](#contents)　·　[返回项目总目录](README.md)

<a name="p08"></a>

## P08 · 电脑性能监视器

[项目仓库与接线](https://github.com/yangzixuan736-commits/esp32-p08-pc-monitor)　·　[主程序](https://github.com/yangzixuan736-commits/esp32-p08-pc-monitor/blob/main/P08_PCMonitor/P08_PCMonitor.ino)　·　[下载工程](https://github.com/yangzixuan736-commits/esp32-p08-pc-monitor/archive/refs/heads/main.zip)

**主要器材**　USB、Python、可选灯和按键

> 电脑采样 → USB 串口传输 → ESP32 校验 → 手机浏览器显示

1. **把电脑负载写成一行文本**　电脑端的 `sample()` 用 `psutil` 统计一秒内的处理器占用率，再读取内存占用率。两个百分数取整后组成类似 `PC,45,63` 的文本。末尾的换行符标记一条记录结束，方便开发板分辨连续到达的数据。
2. **收到完整记录再更新**　`receiveSample()` 逐个接收字符，遇到换行才解析。程序检查开头的 `PC`、两个数值的范围和末尾是否有多余字符。只有合格的记录才会刷新 `lastSample`，因此一行错误数据不会覆盖上一次有效读数。
3. **区分零负载和失去联系**　网页从 `/data` 读取占用率和在线标记。超过 4.5 秒没有有效记录时，程序把 `haveData` 设为假。网页下一次刷新就会隐藏旧数字，避免让人误以为电脑仍在发送数据。

**动手验证**　先关闭电脑端脚本，用串口监视器逐行发送带换行的 `PC,0,50` 和 `PC,101,50`。第一行应让网页显示处理器占用率为 0%。第二行超出范围，页面不会显示 101%。停止发送几秒后，数字应变为横线。

[返回手册目录](#contents)　·　[返回项目总目录](README.md)

<a name="p09"></a>

## P09 · 四键小钢琴

[项目仓库与接线](https://github.com/yangzixuan736-commits/esp32-p09-mini-piano)　·　[主程序](https://github.com/yangzixuan736-commits/esp32-p09-mini-piano/blob/main/P09_Piano/P09_Piano.ino)　·　[下载工程](https://github.com/yangzixuan736-commits/esp32-p09-mini-piano/archive/refs/heads/main.zip)

**主要器材**　按键、无源蜂鸣器

> 按键或旋律表 → 查出音高和时长 → 蜂鸣器发声、数码管显示音级

1. **把一次按键识别为一个音**　机械按键刚接通时，触点可能反复开合。单键演奏时，`board::pressed()` 等电平稳定至少 22 毫秒才确认按下，持续按住不会反复触发。程序用从零开始的编号查表，所以第四个按键对应数组下标 `3`。
2. **分别记录弹什么和弹多久**　自动演奏时，`phrase` 存按键编号，`beats` 存拍数。第三个音占两拍，共 480 毫秒，其中最后 45 毫秒留白，让相邻的音听起来更清楚。主循环用 `millis()` 判断何时换音，等待期间仍能响应按键。
3. **用同一个编号控制声音和显示**　`playKey()` 从 `frequencyHz` 取频率交给 `ledcWriteTone()` 驱动无源蜂鸣器，再从 `noteNumber` 取简谱音级。所有音共用一个输出通道，新音会直接替换旧音。

**动手验证**　等开机小曲结束，按住 K2 两秒，再松开重按。第一次应只响约 0.24 秒，串口只新增一条含 `587 Hz` 的记录。第二次按下才会再响一次，数码管两次都显示 `2`。

[返回手册目录](#contents)　·　[返回项目总目录](README.md)

<a name="p10"></a>

## P10 · 番茄工作钟

[项目仓库与接线](https://github.com/yangzixuan736-commits/esp32-p10-pomodoro)　·　[主程序](https://github.com/yangzixuan736-commits/esp32-p10-pomodoro/blob/main/P10_Pomodoro/P10_Pomodoro.ino)　·　[下载工程](https://github.com/yangzixuan736-commits/esp32-p10-pomodoro/archive/refs/heads/main.zip)

**主要器材**　按键、数码管、蜂鸣器

> 按键设置 → 计算已过时间 → 切换专注与休息 → 显示和提示音

1. **区分待机和暂停**　`started` 记录这一轮是否已开始，`running` 决定是否扣减时间。按下暂停时，前者仍为真，后者变为假。这样程序能记住当前阶段和剩余时间，也能避免暂停期间误按调时键改变本轮计划。
2. **按实际经过的时间倒数**　`advanceTimer()` 用当前毫秒数减去 `lastTick`。即使暂停，它也会更新这个时间点，恢复时就不会把暂停的几秒一并扣掉。如果专注阶段只剩 3 毫秒，两次检查相隔 5 毫秒，多出的 2 毫秒会计入休息阶段，避免每次切换都多等一点。
3. **把毫秒换成读得懂的时间**　程序将剩余时间向上取整到秒，再用整除和取余拆成分、秒交给 `board::showTime()`。因此最后半秒仍显示 `0001`。切换阶段时，`updateIndicator()` 会更新灯色，蜂鸣器也会提示。

**动手验证**　开始倒计时，按 K1 暂停并记下读数。等五秒再按 K1，黄灯应转回绿灯，倒计时从原读数继续，数字不会一下少五秒。

[返回手册目录](#contents)　·　[返回项目总目录](README.md)

<a name="p11"></a>

## P11 · 智能家居控制器

[项目仓库与接线](https://github.com/yangzixuan736-commits/esp32-p11-smart-home)　·　[主程序](https://github.com/yangzixuan736-commits/esp32-p11-smart-home/blob/main/P11_Home/P11_Home.ino)　·　[下载工程](https://github.com/yangzixuan736-commits/esp32-p11-smart-home/archive/refs/heads/main.zip)

**主要器材**　灯、风扇、低压继电器

> 手机选择场景 → 拆分指令 → 控制灯、风扇与带定时的辅助输出

1. **让手机发送具体指令**　`beginPanel()` 在 ESP32 上建立热点并提供控制页。点击“回家”时，网页向 `/control` 发送 `scene=1`。板上的 `numberArg()` 检查参数是否为允许范围内的十进制数，避免把空输入误当成关闭指令。
2. **把一个场景拆成三路动作**　`control()` 先断开辅助输出，再调用 `turnLamp()` 和 `turnFan()`。“回家”选择暖黄灯和风扇中档。中档的编号是 `2`，查表得到 `duty[2]` 为 75，表示每个脉冲周期内约四分之三的时间输出高电平。实际转速还取决于电机和负载。
3. **让板子负责定时关断**　接通辅助输出前，`turnAux()` 先启动一次性定时器。约 60 秒后系统调用 `cutAux()` 断开继电器。手机每秒读取一次 `/state` 来更新倒数，关闭页面也不会取消定时器。

**动手验证**　辅助端只接带限流电阻的低压演示灯。接通后立即关掉网页，观察灯约一分钟后是否自行熄灭。重新打开页面，辅助按钮应恢复为“接通”。

[返回手册目录](#contents)　·　[返回项目总目录](README.md)

<a name="p12"></a>

## P12 · Wi-Fi 中继路由器

[项目仓库与接线](https://github.com/yangzixuan736-commits/esp32-p12-wifi-router)　·　[主程序](https://github.com/yangzixuan736-commits/esp32-p12-wifi-router/blob/main/P12_Router/P12_Router.ino)　·　[下载工程](https://github.com/yangzixuan736-commits/esp32-p12-wifi-router/archive/refs/heads/main.zip)

**主要器材**　核心板、2.4 GHz 上游网络

> 手机连入 ESP32 热点 → 转换地址和端口 → 上游 Wi-Fi → 外网

1. **先让板子成为上游网络的用户**　`WiFi.begin()` 让 ESP32 像手机一样连接已有的无线网络。取得 IPv4 地址后，`shareNetwork()` 还会检查 DNS 服务器地址。手机访问网站时通常要先将域名解析为地址，所以程序会等这项信息就绪再开放热点。
2. **给下游设备划分独立网段**　`WiFi.AP.config()` 配置热点的网关和地址分配参数，并把上游提供的 DNS 交给客户端。默认网关是 `192.168.4.1`。如果上游地址的前三段也是 `192.168.4`，程序就改用 `192.168.83.1`，避开常见的网段冲突。
3. **按地址和端口转发数据**　`WiFi.AP.enableNAPT(true)` 开启网络地址与端口转换。多台设备可以共用板子的上游地址访问外网，返回的数据依据转换记录送回各自的设备。上游地址或 DNS 改变时，程序会关闭旧热点，再按新配置重建。

**动手验证**　在自己管理的网络里，只让一台手机加入下游热点。观察串口约每十秒打印的 `clients`，再让手机主动断开。接入数应从 1 变为 0，板子仍会报告上游的信号强度。

[返回手册目录](#contents)　·　[返回项目总目录](README.md)

<a name="p13"></a>

## P13 · 按键语音助手

[项目仓库与接线](https://github.com/yangzixuan736-commits/esp32-p13-voice-assistant)　·　[主程序](https://github.com/yangzixuan736-commits/esp32-p13-voice-assistant/blob/main/P13_Voice/P13_Voice.ino)　·　[下载工程](https://github.com/yangzixuan736-commits/esp32-p13-voice-assistant/archive/refs/heads/main.zip)

**主要器材**　INMP441、MAX98357A、扬声器、电脑

> 按键录音 → I²S 采样 → USB 传给电脑 → 分块回传 → 扬声器播放

1. **把声音变成数字**　按下 K1 后，`capture()` 通过 I²S 读取麦克风，先丢弃约 80 毫秒的数据，等时钟稳定。麦克风选用左声道，程序从交替排列的左右声道中取出 `input[2*i]`，再将每个采样值缩放并限制在 16 位有符号整数范围内。
2. **边录边交给电脑**　每秒采集 16,000 个样本，录制 4 秒，每个样本占 2 字节，合计 128,000 字节。板子先发出 `MIC 128000`，随后每次发送 128 个样本，节省板载内存。电脑上的 `bridge.py` 默认原样回传录音，只有启用 `--chat` 才会将录音交给在线服务转写，再生成回答并合成语音。
3. **让播放端决定传输节奏**　`playback()` 每发一次 `NEXT`，电脑就发送最多 512 字节。板子把单声道样本的幅度缩至约四分之一，再复制到左右声道送往功放。分块请求可以避免电脑一次发送过多数据。

**动手验证**　选择本地回放，让扬声器远离耳朵。按键后隔半秒轻敲桌面两次，停一秒再敲一次。回放时应听到相同的节奏，电脑随后提示“可再次按 K1”。

[返回手册目录](#contents)　·　[返回项目总目录](README.md)

<a name="p14"></a>

## P14 · 三天天气站

[项目仓库与接线](https://github.com/yangzixuan736-commits/esp32-p14-weather-station)　·　[主程序](https://github.com/yangzixuan736-commits/esp32-p14-weather-station/blob/main/P14_Weather/P14_Weather.ino)　·　[下载工程](https://github.com/yangzixuan736-commits/esp32-p14-weather-station/archive/refs/heads/main.zip)

**主要器材**　Wi-Fi、可选 SSD1306

> 经纬度与网络时间 → HTTPS 获取预报 → 校验数据 → 串口或屏幕显示

1. **按坐标查询当地天气**　`configTime()` 启动网络校时，让 ESP32 能判断服务器证书是否在有效期内。`weather::download()` 用经纬度发起 HTTPS 请求，参数 `timezone=auto` 让服务按查询地点的时区返回日期，`forecast_days=3` 指定从当地今天起的三天。
2. **先检查整份预报**　`parse()` 把当前天气和逐日数据读入临时变量 `next`。若某天最低温高于最高温，程序就放弃这次更新，避免把新旧预报拼在一起。降水概率允许缺失，程序用 `-1` 标记，屏幕显示 `--`，这样就能与明确的零概率区分开。
3. **把联网更新和屏幕翻页分开**　请求成功后，`lastSuccess` 记下获取时间。`drawWeather()` 每约 6 秒切换当前天气和预报页，两页共用同一份数据。网络正常时约 15 分钟才重新请求一次，既方便阅读，也减少重复下载。

**动手验证**　首次成功获取天气后同时观察屏幕和串口约一分钟。屏幕应多次翻页，底部距上次获取的时间应从 `0M AGO` 变为 `1M AGO`，串口不会每翻一页就打印一次新的 HTTP 状态。

[返回手册目录](#contents)　·　[返回项目总目录](README.md)

<a name="p15"></a>

## P15 · 自动浇水站

[项目仓库与接线](https://github.com/yangzixuan736-commits/esp32-p15-irrigation)　·　[主程序](https://github.com/yangzixuan736-commits/esp32-p15-irrigation/blob/main/P15_Irrigation/P15_Irrigation.ino)　·　[下载工程](https://github.com/yangzixuan736-commits/esp32-p15-irrigation/archive/refs/heads/main.zip)

**主要器材**　土壤探头、浮球、泵、继电器

> 土壤读数与水位 → 标定和稳定性判断 → 检查用量 → 短时驱动水泵

1. **把探头电压换成土壤湿度百分比**　`sample()` 每次读取 8 个模数转换值并取平均。组内最大值与最小值相差超过 250，或相邻两组均值相差超过 250，程序都会重新等待 1.5 秒。读数稳定后，程序按干点到湿点的跨度计算百分比。即使探头遇水后读数下降，湿度仍会随之上升。
2. **分清短暂波动和持续干燥**　在自动模式下，只有水位、探头、存储和用量限制都允许浇水时，`drySince` 才开始记录湿度不高于 30% 的持续时间。中途一旦超过阈值就重新计时，连续达到 15 秒才尝试启动。
3. **先记录用量，再接通水泵**　`startDose()` 先把本次用量写入断电后仍能保存的存储区，再复查水位和湿度。独立任务负责停泵，单次约 1.5 秒，湿度达到 55% 会提前结束。缺水或探头异常时，`halt()` 还会关闭自动模式。

**动手验证**　断开水泵电源，保持自动关闭。完成标定后，将探头从干土移到湿土。若两次采样的均值突变超过 250，网页应短暂显示“信号异常或等待稳定”，随后恢复较高的湿度读数。

[返回手册目录](#contents)　·　[返回项目总目录](README.md)

<a name="p16"></a>

## P16 · 手机遥控小车

[项目仓库与接线](https://github.com/yangzixuan736-commits/esp32-p16-rover)　·　[主程序](https://github.com/yangzixuan736-commits/esp32-p16-rover/blob/main/P16_Rover/P16_Rover.ino)　·　[下载工程](https://github.com/yangzixuan736-commits/esp32-p16-rover/archive/refs/heads/main.zip)

**主要器材**　底盘、双电机、DRV8833、电源

> 手机按住方向键 → 定期更新指令 → 分别驱动两轮 → 超时停车

1. **让每次按住都有独立的行驶许可**　手指按下方向键时，网页先请求 `drive::arm()` 分配一个新编号 `key`。申请许可本身不会驱动车轮。手指仍按住时，网页才带着编号、方向和速度发送行驶指令。松手会请求停车并撤销许可，迟到的旧指令无法凭旧编号重新起步。
2. **把方向换算成两个车轮的动作**　`drive::task()` 分别计算左右轮的驱动值。前进时两轮向前，左转时左轮后退、右轮前进。`wheel()` 按正负号选择电机驱动器的输入端，用脉冲宽度调制控制输出强度。速度滑块设置的是占空比，实际车速还会受电量和地面阻力影响。
3. **让控制板自行判断何时停止**　独立任务反复调用 `check()`。按下实体停车键、约 450 毫秒未收到有效续行指令，或本次许可满 8 秒，程序都会清除许可并拉低驱动器的 `nSLEEP` 引脚。即使网页卡住，板子也能执行停车判断。

**动手验证**　断开电机电源，只给开发板供电。按住网页的“前进”约九秒，状态应先显示“前进”，约八秒后自行回到“停止”。保持按住也不会再次启动。这个实验只验证控制状态，车轮滑行距离需另行测试。

[返回手册目录](#contents)　·　[返回项目总目录](README.md)

<a name="p17"></a>

## P17 · 颗粒物监测仪

[项目仓库与接线](https://github.com/yangzixuan736-commits/esp32-p17-air-monitor)　·　[主程序](https://github.com/yangzixuan736-commits/esp32-p17-air-monitor/blob/main/P17_Air/P17_Air.ino)　·　[下载工程](https://github.com/yangzixuan736-commits/esp32-p17-air-monitor/archive/refs/heads/main.zip)

**主要器材**　PMS5003、可选 SSD1306

> PMS5003 串口数据 → 找到帧头 → 校验完整性 → 显示三组颗粒物浓度

1. **寻找一帧的起点**　PMS5003 连续发送字节，开发板可能恰好从一帧中间开始接收。每次 `Serial2.read()` 取出一个字节，`sensor.accept()` 就检查缓冲区开头。帧头或长度不符时只移走一个字节，保留后面可能属于下一帧的数据。即使途中丢了一个字节，程序也有机会重新对准帧头。
2. **验证后再换算**　收齐 32 字节后，程序把前 30 字节相加，与末尾两个字节组成的校验值比较。通过后，`wordAt(12)` 才把大气环境下 PM2.5 的高、低字节合成读数。若高字节为 1、低字节为 2，结果是 1 × 256 + 2，即 258。
3. **分开处理读数和提醒**　`reportAir()` 用 `GAIN` 和 `OFFSET` 修正 PM2.5，再与 `ALERT_UG` 比较。串口保留原值 `raw`，便于区分浓度变化和提醒条件变化。

**动手验证**　在代码副本中把 `ALERT_UG` 暂改为 0，上传并等预热结束。只要读数有效，即使浓度为零也应看到 `HIGH`。实验后恢复默认值 75，无需制造烟雾。

[返回手册目录](#contents)　·　[返回项目总目录](README.md)

<a name="p18"></a>

## P18 · 电子宠物「芽团」

[项目仓库与接线](https://github.com/yangzixuan736-commits/esp32-p18-pixel-pet)　·　[主程序](https://github.com/yangzixuan736-commits/esp32-p18-pixel-pet/blob/main/P18_Pet/P18_Pet.ino)　·　[下载工程](https://github.com/yangzixuan736-commits/esp32-p18-pixel-pet/archive/refs/heads/main.zip)

**主要器材**　SSD1306、按键

> 按键操作与时间流逝 → 更新宠物状态 → 绘制像素画面 → OLED 显示

1. **一次按下只算一次**　机械按键接通时可能在高低电平之间跳动。`pressed()` 记录电平最后变化的时刻，等它连续稳定至少 24 毫秒才接受新状态。按住不放时，`held` 会阻止同一次按压反复触发动作。
2. **按当前场景解释按键**　`act()` 根据 `scene` 决定 K2 的用途。空闲且饱食度、体力足够时，它启动游戏并用 `sceneAt` 记录起点。游戏中再次按下，程序就检查星星中心的横坐标是否落在 52 到 76 之间，两个端点也算命中。
3. **用经过的时间画动画**　`starX()` 根据游戏已持续的毫秒数计算位置。画面约每 55 毫秒刷新一次，命中判断也用同一个函数。即使某帧画得慢，下一帧仍能按时间算出星星应该到达的位置。

**动手验证**　刚开机时按住 K2 超过 9 秒。星星应来回移动，最后出现 `TIME UP`。松开再按才能开始下一局，这说明长按没有被当成第二次接星操作。

[返回手册目录](#contents)　·　[返回项目总目录](README.md)

<a name="p19"></a>

## P19 · 无线文件盘

[项目仓库与接线](https://github.com/yangzixuan736-commits/esp32-p19-sd-drive)　·　[主程序](https://github.com/yangzixuan736-commits/esp32-p19-sd-drive/blob/main/P19_SDDrive/P19_SDDrive.ino)　·　[下载工程](https://github.com/yangzixuan736-commits/esp32-p19-sd-drive/archive/refs/heads/main.zip)

**主要器材**　FAT32 microSD 卡、SPI 卡座

> 浏览器上传 → 临时文件 → 核对长度与 CRC32 → 移入共享目录

1. **先记下原文件的特征**　浏览器用 `crc32()` 根据文件内容计算校验值，再通过请求头 `X-Bytes` 和 `X-CRC32` 分别发送字节数和校验值。两个文件即使一样长，内容也可能不同，所以只核对大小还不够。
2. **分块写入临时文件**　开发板核对登录信息和页面令牌后，`checks::safeName()` 检查文件名。`receive()` 把陆续收到的数据写进卡根目录的临时文件，累计已写字节数。这样既省下整份文件占用的内存，又能让未写完的内容留在共享目录之外。
3. **读回校验后再共享**　`verify()` 每次最多读回 1024 字节，逐块更新校验值。`finish()` 确认长度和校验值都匹配、目标文件仍不存在，才调用 `SD.rename()` 把文件移入 `/SHARE`。

**动手验证**　在已备份的卡上试传一个名为 `empty.txt` 的零字节新文件。串口应先显示 `Receiving 0 bytes`，再显示 `Saved`，网页列出 `0 B`。空文件有明确的长度和校验值，也能完成一次有效上传。

[返回手册目录](#contents)　·　[返回项目总目录](README.md)

<a name="p20"></a>

## P20 · 4G 随身热点

[项目仓库与接线](https://github.com/yangzixuan736-commits/esp32-p20-lte-hotspot)　·　[主程序](https://github.com/yangzixuan736-commits/esp32-p20-lte-hotspot/blob/main/P20_LTE/P20_LTE.ino)　·　[下载工程](https://github.com/yangzixuan736-commits/esp32-p20-lte-hotspot/archive/refs/heads/main.zip)

**主要器材**　SIM7600、SIM 卡、天线和独立供电

> 手机连入热点 → ESP32 转发 → 串口 PPP 链路 → SIM7600 接入蜂窝网络

1. **先让模组接入运营商网络**　`PPP.setApn()` 指定运营商的数据接入点。`PPP.attached()` 在命令模式下查询模组是否已附着到移动数据网络。确认后，程序切到数据模式，用 PPP 协议在串口上传送网络数据包。
2. **把拨号和建热点分开**　`PPP.hasIP()` 表示开发板拿到了上游地址。手机要按域名访问网站，还需要 DNS 服务器的地址。因此 `shareNetwork()` 遇到全零的 DNS 地址时会等待。若此时掉线，程序会尝试切回命令模式，才能再次查询网络状态。
3. **把回包送回对应设备**　`WiFi.AP.enableNAPT(true)` 启用网络地址和端口转换。手机发出的连接共用蜂窝网络分配的地址，开发板记录端口对应关系，收到回复时据此找到发起连接的手机。

**动手验证**　等串口显示 `NAPT ready` 后，将手机连上热点，查看 Wi-Fi 详情中的网关或路由器地址。它应与日志里的 `AP` 一致。再对照 `upstream`，就能分辨手机连接的网关和蜂窝网络分配的地址。

[返回手册目录](#contents)　·　[返回项目总目录](README.md)

<a name="p21"></a>

## P21 · 多功能桌面助手

[项目仓库与接线](https://github.com/yangzixuan736-commits/esp32-p21-desk-assistant)　·　[主程序](https://github.com/yangzixuan736-commits/esp32-p21-desk-assistant/blob/main/P21_Desk/P21_Desk.ino)　·　[下载工程](https://github.com/yangzixuan736-commits/esp32-p21-desk-assistant/archive/refs/heads/main.zip)

**主要器材**　时钟、温度探头、风扇、灯、红外

> 本地传感器与联网预报 → 更新共享状态 → 时钟、温控和手机面板

1. **区分两种时间输入**　网页上的每日闹钟和倒计时都交给 `applyCommand()` 处理。闹钟用 `alarmMinute` 保存从当天零点算起的分钟数，例如早上七点半对应 450。倒计时只关心还要等多久，`startCountdown()` 把时长换成毫秒，加到开机计时 `millis()` 上。
2. **分别判断何时提醒**　`tickClock()` 用校准后的北京时间匹配闹钟，用开机计时判断倒计时是否到期。主循环在一分钟内会执行很多次，`lastAlarm` 记住已经响过的那一分钟，避免连续触发。
3. **让其他功能继续响应**　到点后 `ring()` 启动蜂鸣器，主循环约 1.4 秒后关掉它。联网查天气也由独立的 `weatherLoop()` 执行，通过队列交回最新结果，主循环不必停下来等网络响应。

**动手验证**　只用核心板，留空 `HOME_WIFI`，断电再上电后先在网页启动两分钟倒计时。等剩余时间开始减少，再点“用手机校时”。时钟应从横线变成当前时间，倒计时则继续递减。

[返回手册目录](#contents)　·　[返回项目总目录](README.md)

<a name="p22"></a>

## P22 · 旧手机控制台

[项目仓库与接线](https://github.com/yangzixuan736-commits/esp32-p22-phone-panel)　·　[主程序](https://github.com/yangzixuan736-commits/esp32-p22-phone-panel/blob/main/P22_PhonePanel/P22_PhonePanel.ino)　·　[下载工程](https://github.com/yangzixuan736-commits/esp32-p22-phone-panel/archive/refs/heads/main.zip)

**主要器材**　旧手机、DS18B20、灯、风扇、蜂鸣器

> 旧手机打开网页 → 发送控制指令 → 板端执行 → 页面刷新温度曲线

1. **手机把点击变成请求**　页面由 ESP32 提供。点“暖光”时，网页调用 `send('lamp=1')`，把选项编号发到 `/control`。开发板用 `numberArg()` 检查每个字符和数值范围，避免把空值或拼错的指令误认成关灯。
2. **实体按键和网页共用状态**　`control()` 收到灯光指令后调用 `lightMode()`。按下 K1 也会调用它，更新同一个变量 `lamp`，再把对应的颜色发给灯珠。这样两种操作方式可以轮流使用，无需互相传递按键记录。
3. **浏览器定期核对结果**　页面在前台时，`refresh()` 通常每秒向 `/state` 查询一次。若查询发出后又点了按钮，`changeId` 就会增加，旧回复因编号不符而被忽略，避免按钮高亮跳回上一次的选择。

**动手验证**　只接核心板，在同一部手机的两个浏览器标签页中打开面板。在第一个页面选“夜蓝”，再切到第二个页面。等它更新后，“夜蓝”也应高亮，说明当前选择保存在开发板上。

[返回手册目录](#contents)　·　[返回项目总目录](README.md)

<a name="p23"></a>

## P23 · 红外遥控灯

[项目仓库与接线](https://github.com/yangzixuan736-commits/esp32-p23-ir-lamp)　·　[主程序](https://github.com/yangzixuan736-commits/esp32-p23-ir-lamp/blob/main/P23_IRLamp/P23_IRLamp.ino)　·　[下载工程](https://github.com/yangzixuan736-commits/esp32-p23-ir-lamp/archive/refs/heads/main.zip)

**主要器材**　NEC 遥控器、接收头、彩灯

> 红外接收头 → 解码 NEC 信号 → 查找已学习的按键 → 切换灯光

1. **用脉冲间隔识别按键**　红外接收头把光信号转换为高低电平。每次电平由高变低，`onIrEdge()` 就计算与上一次下降沿的间隔。约 13.5 毫秒的间隔表示一帧开始，随后约 1.125 毫秒代表 0，约 2.25 毫秒代表 1。
2. **拼出完整编码再校验**　收齐 32 位后，中断把结果放入 `pendingCode`，交给主循环处理。`receiveCode()` 检查命令字节和反码是否逐位相反。若两者按位异或的结果不等于 `0xff`，程序就丢弃这帧，减少误触发。
3. **将编码对应到灯光动作**　学习时，程序检查 `savedCodes`，防止同一个按键同时代表两种动作，再用 `lampPrefs.putUInt()` 把新编码写入断电后仍能保留的存储区。正常使用时，程序按完整编码查找动作，再由 `useAction()` 选择颜色或切换开关。

**动手验证**　选一个已学会开红灯的遥控键。串口发送 `3`，在 15 秒内短按这个键，应看到 `Already used`。发送 `x` 取消学习，再按原键应仍亮红灯。

[返回手册目录](#contents)　·　[返回项目总目录](README.md)

<a name="p24"></a>

## P24 · 温度记录仪

[项目仓库与接线](https://github.com/yangzixuan736-commits/esp32-p24-temperature-logger)　·　[主程序](https://github.com/yangzixuan736-commits/esp32-p24-temperature-logger/blob/main/P24_TempLogger/P24_TempLogger.ino)　·　[下载工程](https://github.com/yangzixuan736-commits/esp32-p24-temperature-logger/archive/refs/heads/main.zip)

**主要器材**　DS18B20、microSD 卡

> 读取温度 → 生成时间和状态字段 → 追加 CSV → 检查写卡结果

1. **把测温和写卡分开**　DS18B20 完成一次温度转换需要时间。`board::temperature()` 发出转换命令后先返回上一次读数，约 800 毫秒后再取回新结果、校验数据并启动下一次转换。等待期间主循环仍能处理联网和计时。
2. **按开机时间安排记录**　`nextLog` 依据 `esp_timer_get_time()` 计算下次记录时刻，间隔为 60 秒。联网校时只影响记录里的日期时间。若程序错过采样点，就跳到下一个时刻，避免拿一个新读数填满过去几分钟。
3. **让缺失数据可以辨认**　`recordSample()` 遇到无效读数会把温度列留空，并标记 `SENSOR_ERROR`，这样真实的零摄氏度仍能与测量失败区分。程序先把整行发到串口，再由 `appendCsv()` 尝试写卡。

**动手验证**　断电后只留核心板，不插卡、不接探头，按默认离线配置启动。串口应先显示带有 `SENSOR_ERROR` 的记录，再提示写卡失败。约一分钟后应再出现一行，启动编号相同，开机秒数增加约 60。

[返回手册目录](#contents)　·　[返回项目总目录](README.md)
