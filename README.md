# FluxGrid Hardware

FluxGrid 是一套基于 ESP32-S3、ADXL345 和 16×16 WS2812 矩阵的可扩展灯光设备。
硬件由独立的 16×16 WS2812 灯板和 ESP32-S3 驱动板组成。本仓库保存两块板的可编辑
立创 EDA 专业版工程，以及后续用于打样、装配和结构设计的导出资料。

配套项目：

- [FluxGrid Firmware](https://github.com/zhukeyu8303/fluxgrid-firmware)：ESP32-S3 固件和插件 SDK；
- [FluxGrid Desktop](https://github.com/zhukeyu8303/fluxgrid-desktop)：Windows 桌面控制台。

## 仓库内容

```text
eda/
├── FluxGrid-LED-Matrix.eprj2  16×16 WS2812 灯板工程
└── FluxGrid-Controller.eprj2  ESP32-S3 驱动板工程
production/
└── README.md            Gerber、BOM 和坐标文件发布约定
mechanical/
└── README.md            外壳、定位和装配资料约定
```

打开两个 `.eprj2` 文件需要立创 EDA 专业版。提交制造订单前，应分别从同一发布版本
下已经审核的灯板和驱动板工程重新导出 Gerber、BOM 和贴片坐标，不要混用不同日期或
不同提交的生产文件。

## 固件接口约定

以下引脚表是硬件与固件之间的接口契约；修改硬件工程时必须同步更新固件配置和文档。

| 外设 | ESP32-S3 引脚 |
| --- | --- |
| ADXL345 SDA / SCL | GPIO 4 / GPIO 5 |
| WS2812 DATA | GPIO 9 |
| 电池电压采样（100K/100K 分压） | GPIO 1 / ADC1_CH0 |
| 充电状态输入 / 充电管理输出 | GPIO 8 / GPIO 18 |
| 5V、3.3V 电源指示灯开关 | GPIO 12 |
| Wi-Fi 物理开关 | GPIO 17 |
| MODE1 / MODE2 按钮 | GPIO 10 / GPIO 11 |
| INMP441 SCK / SD / WS | GPIO 7 / GPIO 15 / GPIO 16 |

目标主控配置为 ESP32-S3 N16R8，即 16 MB Flash 和 8 MB Octal PSRAM。

## 发布检查

硬件 Release 建议使用 `hw-vMAJOR.MINOR.PATCH` 标签，并至少包含：

- 带版本号和日期的原理图 PDF；
- Gerber/钻孔文件 ZIP；
- BOM CSV；
- SMT 坐标文件；
- PCB 正反面预览和装配说明；
- 对应固件版本及 SHA-256 校验值。

当前仓库只确认保存了两块板的可编辑工程；制造导出文件尚未纳入，因此打样前仍需分别
完成 ERC/DRC，并复核板间连接、电源网络、封装方向和生产文件。

## 许可证

本项目采用 [MIT License](LICENSE)。第三方器件模型、封装和数据手册遵循各自许可证；
没有明确再分发许可的文件不应提交到本仓库。
