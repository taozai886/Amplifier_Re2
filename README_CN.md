# Amplifier-Re²｜便携式 USB 解码耳放

[English](README.md) · [硬件工程](hardware/) · [完整技术报告](docs/Technical_Report.pdf)

![实物照片](images/cover.jpg)

本项目面向有线耳机使用场景，将 USB 音频接收、DAC 数模转换和 Class AB 耳机放大集成在一块六层 PCB 上。通过 USB-C 接收数字音频及 5 V 电源，解决部分电脑耳机接口驱动能力有限，以及部分音源缺少 3.5 mm 接口的使用需求。样机已完成手工焊接及实际音频播放验证。

## 硬件参数

| 项目 | 设计方案 |
| --- | --- |
| USB 音频接收 | PCM2706C，最高 16 bit / 48 kHz |
| DAC | PCM5102A，I²S 输入 |
| 耳机放大 | TPA6120A2，Class AB 电流反馈架构 |
| 输入 | USB-C，5 V 供电及 USB 音频 |
| 功放电源 | A0509S-2WR3 隔离式 DC-DC，标称 ±9 V |
| 输出 | 3.5 mm 单端立体声 |
| 音量 | 双联模拟电位器 |
| 标称增益 | 2 倍，可通过 R23/R24 调整 |
| PCB | 六层，裸板约 70 × 48 mm |
| 输出功率目标 | 200 mW @ 32 Ω（尚未仪器验证） |

## 系统架构

```text
USB-C → PCM2706C → I²S → PCM5102A → 音量调节 → TPA6120A2 → 3.5 mm
  │
  └── 5 V ──┬── LDO 3.3 V（USB 接收 / DAC）
             └── DC-DC ±9 V（耳机放大）
```

选择 Class AB 是在静态功耗和交越失真之间的工程折中。供电采用独立正负电源，而非简单分压构造的虚拟中点。DC-DC 模块自身为隔离型，但整板共用地参考，不构成整机电气隔离。整机 USB 音频规格受 PCM2706C 限制。

## PCB 设计

![PCB 布局](images/PCB.png)

![3D 预览](images/PCB_3D.png)

| 层 | 用途 |
| --- | --- |
| [L1](images/layers/L1.png) | 器件及主信号 |
| [L2](images/layers/L2.png) | GND 参考平面 |
| [L3](images/layers/L3.png) | 辅助信号及地 |
| [L4](images/layers/L4.png) | 分割电源平面 |
| [L5](images/layers/L5.png) | GND 参考平面 |
| [L6](images/layers/L6.png) | 辅助走线及地 |

布局按照 USB 接收、DAC、音量调节、模拟放大的信号流向组织，重点关注信号回流、芯片去耦、反馈回路及数字与模拟链路之间的干扰。

## 开源文件

| 文件 | 用途 |
| --- | --- |
| [嘉立创 EDA 完整工程](hardware/Class_AB_Amplifier/) | 专业版目录式 `.eprj3` 工程，使用时保留整个目录 |
| [完整原理图](hardware/schematic.png) | 电路设计参考 |
| [Gerber 制板文件](hardware/Gerber.zip) | 六层 PCB 打样 |
| [BOM](hardware/BOM.xlsx) | 导出的设计物料清单 |
| [焊接及调试注意事项](docs/ASSEMBLY.md) | 复刻、首次上电及调试 |
| [公开版技术报告](docs/Technical_Report.pdf) | 详细设计及经验总结 |

注意：实物与设计 BOM 可能存在器件替换，例如实际使用 B50K 电位器而原设计为 B10K。复刻前请核对实际器件、DNP 位置及制板参数。当前未提供单独的 SMT 坐标文件。

## 实际验证与不足

![实际工作状态](images/application.jpg)

已成功播放音频。频率响应、信噪比、THD+N、声道分离度及最大无削顶输出功率等尚未进行客观测试；手机端兼容性待验证。

- 耳机带电插入会产生瞬态爆音，建议断电连接耳机，再从低音量开始使用。
- 尚不支持 4.4 mm 平衡输出，未来需采用真正的差分驱动设计。
- 产品体积仍有优化空间。

![与同类便携设备的尺寸对比](images/comparison.jpg)

欢迎交流、复刻并反馈实测数据。

## 开源协议

项目原创硬件设计及相关设计文档采用 **CERN-OHL-S-2.0** 强互惠开源协议，完整条款见 [LICENSE](LICENSE)，授权范围见 [NOTICE](NOTICE.md)。第三方器件模型、数据手册、EDA 文件格式及工具仍遵循其各自的授权。
