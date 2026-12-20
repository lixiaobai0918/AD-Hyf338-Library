# 国内常用 AD 库 · 单片机、无线模块与接口

**按手上的器件选库。** 已知系列时先用对应的专用库。想找常用芯片、插座或模块时，先搜[两套综合库的符号对照表](./Symbols-CN.md)，可省去下载两个大封装库逐个翻找的时间。

| 文件夹 | 里面有什么 | 适合用在哪里 | 大小 |
|---|---|---|---:|
| [STM32封装库](./STM32%E5%B0%81%E8%A3%85%E5%BA%93) | 7 份 IntLib，另有 F1 和 STM8L 的可编辑源库 | STM32 最小系统、控制板、STM8L 项目 | 5.8 MiB |
| [ESP12](./ESP12) | [ESP12.SchLib](./ESP12/ESP12.SchLib) 和 [ESP12.PcbLib](./ESP12/ESP12.PcbLib) | ESP12 模块底板，有明确后缀时优先查下一行 | 1.1 MiB |
| [ESP8266_modules_libraries](./ESP8266_modules_libraries) | 7 个模块子目录，每个都有 SchLib 和 PcbLib | 做 Wi-Fi 模块载板，按完整丝印选版本 | 3.4 MiB |
| [Type-C库](./Type-C%E5%BA%93) | [Type_C.SchLib](./Type-C%E5%BA%93/Type_C.SchLib)、[Type_C.PcbLib](./Type-C%E5%BA%93/Type_C.PcbLib) 和库工程 Type_C.LibPkg | USB-C 母座，核对引脚数、固定脚、板边和沉板深度 | 4.5 MiB |
| [mpu9250](./mpu9250) | [mpu9250.SchLib](./mpu9250/mpu9250.SchLib) 与 [MPU9250.PcbLib](./mpu9250/MPU9250.PcbLib) | 惯性测量，先确认购买的是芯片还是带排针的模块 | 131 KiB |
| [我的封装库](./%E6%88%91%E7%9A%84%E5%B0%81%E8%A3%85%E5%BA%93) | 逸芬的库鸭，155 条符号名称，含 ESP-12F、Type_C-16P、MPU9250、PC817 | 无线、传感器、隔离和接插件 | 48.7 MiB |
| [电协封装库](./%E7%94%B5%E5%8D%8F%E5%B0%81%E8%A3%85%E5%BA%93) | 集大电协1.5，140 条符号名称，含 ESP-12、CP2102、LM358、L298N | 串口调试、模拟采样、电机驱动 | 45.4 MiB |

### STM32 与 STM8 选哪个文件

- **直接放器件**　选对应集成库：[STMicroelectronics STM32 F0.IntLib](./STM32%E5%B0%81%E8%A3%85%E5%BA%93/STMicroelectronics%20STM32%20F0.IntLib)、[STMicroelectronics STM32 F1.IntLib](./STM32%E5%B0%81%E8%A3%85%E5%BA%93/STMicroelectronics%20STM32%20F1.IntLib)、[STMicroelectronics STM32 F2.IntLib](./STM32%E5%B0%81%E8%A3%85%E5%BA%93/STMicroelectronics%20STM32%20F2.IntLib)、[STMicroelectronics STM32 F4.IntLib](./STM32%E5%B0%81%E8%A3%85%E5%BA%93/STMicroelectronics%20STM32%20F4.IntLib)、[STMicroelectronics STM32 L1.IntLib](./STM32%E5%B0%81%E8%A3%85%E5%BA%93/STMicroelectronics%20STM32%20L1.IntLib)、[STMicroelectronics STM32W.IntLib](./STM32%E5%B0%81%E8%A3%85%E5%BA%93/STMicroelectronics%20STM32W.IntLib)、[STMicroelectronics STM8L.IntLib](./STM32%E5%B0%81%E8%A3%85%E5%BA%93/STMicroelectronics%20STM8L.IntLib)。
- **要改引脚或焊盘**　打开 [STMicroelectronics STM32 F1](./STM32%E5%B0%81%E8%A3%85%E5%BA%93/STMicroelectronics%20STM32%20F1) 或 [STMicroelectronics STM8L](./STM32%E5%B0%81%E8%A3%85%E5%BA%93/STMicroelectronics%20STM8L) 内的 SchLib 与 PcbLib。其余系列在这里仅列出集成库。
- **例如 STM32F103C8T6**　可以先在 F1 库查找，也可在上述两套综合库中按完整名称查找。保留一个来源，避免同名元件混用。

### ESP8266 模块版本

| 丝印系列 | 对应目录 | 选型时检查 |
|---|---|---|
| ESP-01 系列 | [ESP-01&01S Module](./ESP8266_modules_libraries/ESP-01%2601S%20Module)、[ESP-01M Module](./ESP8266_modules_libraries/ESP-01M%20Module)、[Esp-01F Lib](./ESP8266_modules_libraries/Esp-01F%20Lib) | 01 与 01S 共用一个目录，01M、01F 分开存放。先对照实际安装方式。 |
| ESP-07 系列 | [ESP-07 Module](./ESP8266_modules_libraries/ESP-07%20Module)、[ESP-07S Module](./ESP8266_modules_libraries/ESP-07S%20Module) | 区分 07 和 07S，核对天线位置与模块边界。 |
| ESP-12 系列 | [ESP-12E&F Module](./ESP8266_modules_libraries/ESP-12E%26F%20Module)、[ESP-12S Module](./ESP8266_modules_libraries/ESP-12S%20Module) | 12E 与 12F 同目录，12S 独立。对照底边焊盘和天线禁布区。 |

沿用仓库实际目录名 Esp-01F Lib。上游清单将它写成了 ESP-0F。模块使用前请阅读[原作者说明](./ESP8266_modules_libraries/%E5%85%8D%E8%B4%A3%E5%A3%B0%E6%98%8E.txt)。

### 安装与备份

在 AD 的 Components 面板打开 File-based Libraries Preferences，选择 Install，添加下载的库文件。不同版本的菜单位置可能不同。放置符号后检查 Models 中关联的 Footprint，核对引脚号与焊盘号、1 脚方向和实际尺寸。 IntLib 可直接安装，LibPkg 是库工程。建议把修改版另存到自己的项目目录。

[Type-C 的 History](./Type-C%E5%BA%93/History) 和 [ESP-12S 的 History](./ESP8266_modules_libraries/ESP-12S%20Module/History) 保存旧版压缩备份。日常选用上一级的正式库即可，.htm 是报告文件。文件大小按当前 Git 树中的未压缩文件计算，统计不含本次添加的说明。文件数与器件型号数不同。

**其他 AD 库**　[Celestial · 数据库与 3D](https://github.com/lixiaobai0918/AD-issus-Library) · [ChilaBoard · 按型号查库](https://github.com/lixiaobai0918/AD-chilaboard-Library) · [社区库 · Net Tie 与独立库](https://github.com/lixiaobai0918/AD-Altium-Designer-addons-Library)

---

## 上游原始说明

# AD_Library
收集的AD（Altium Designer）硬件封装库，自用的原理图库和PCB库


# List
- ESP_12 ：乐鑫wifi模块
- ESP8266_modules_libraries : 乐鑫wifi模块
	- ESP-01&01S Module
	- ESP-0F Lib
	- ESP-01M Module
	- ESP-07 Module
	- ESP-07S Module
	- ESP-12E&F Module
	- ESP-12S Module
- MPU9250 ： 九轴传感器
- Type-C库 ： Type-C接口母座





# COMMIT MESSAGE
Revise for added items:pencil: