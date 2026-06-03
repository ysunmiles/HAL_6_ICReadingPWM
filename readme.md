# HAL_6_PWMI

## 简介

本项目基于 STM32F103 系列 MCU 和 STM32 HAL 库，演示了 TIM2 PWM 输出与 TIM3 输入捕获测量。
主程序使用 `TIM2_CH1` 在 `PA0` 上产生 PWM 波形，并通过 `TIM3` 在 `PA6` 上捕获输入信号的上升沿与下降沿。
捕获结果显示在 OLED 屏幕上，适合 PWM 占空比、周期测量与信号捕获演示。

## 主要功能

- 使用 STM32 HAL 初始化 STM32F103 MCU
- 配置 `TIM2` 为 PWM 输出，预分频 720，周期 100，输出频率 1 kHz，初始占空比约 30%
- 配置 `TIM3` 为输入捕获，`CH1` 捕获上升沿，`CH2` 捕获下降沿
- 通过 `HAL_TIM_IC_CaptureCallback` 读取 CCR 值，并显示 `CapturePeriod` 与 `CaptureDuty`
- OLED 采用软件 I2C 驱动，支持字符和数字显示
- 结合 STM32CubeMX 生成的 HAL 代码与手工扩展的捕获逻辑

## 关键文件

- `CMakeLists.txt`：项目根 CMake 构建脚本
- `CMakePresets.json`：CMake 预设配置
- `config.ioc`：STM32CubeMX 项目配置
- `Core/Src/main.c`：主程序入口，初始化外设并显示捕获结果
- `Core/Src/tim.c`：TIM2 PWM 和 TIM3 输入捕获初始化
- `Core/Src/gpio.c`：GPIO 初始化，包含 OLED 软件 I2C 引脚配置
- `Core/Src/OLED.c`：OLED 控制逻辑与软件 I2C 实现
- `Core/Inc/main.h`：GPIO 引脚定义和函数声明
- `Core/Inc/OLED.h`：OLED 接口声明
- `Core/Inc/OLED_Font.h`：OLED 字库数据
- `Drivers/`：STM32 HAL 库源文件和 CMSIS 头文件

## 构建环境与依赖

- CMake 3.22 及以上
- Ninja 构建器
- ARM GCC 交叉编译器（例如 `arm-none-eabi-gcc`）
- STM32 HAL 库（已包含 `Drivers/` 目录）

## 构建步骤

推荐使用 VS Code 的 CMake 工具或命令行：

```bash
cd d:/Electronics/HAL_Projects/HAL_6_PWMI
cmake --preset Debug
cmake --build --preset Debug
```

## 运行与下载

1. 使用 ST-Link 或其他支持的下载工具将生成的固件烧录到目标板。
2. 上电后，OLED 将显示 TIM3 捕获的周期和占空比值，TIM2 在 `PA0` 输出 PWM 信号。

## 硬件说明

- 目标 MCU：STM32F103 系列
- OLED 软件 I2C 引脚：
  - `PB8`：SCL
  - `PB9`：SDA
- PWM 输出引脚：
  - `PA0`：TIM2_CH1
- 输入捕获引脚：
  - `PA6`：TIM3_CH1（`TIM3_CH2` 为间接通道，用于下降沿捕获）

## 备注

MIT License
