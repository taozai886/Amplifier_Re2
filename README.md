# Amplifier-Re²

[简体中文](README_CN.md) · [Hardware files](hardware/) · [Technical report (中文)](docs/Technical_Report.pdf)

**An open-source portable USB DAC and Class AB headphone amplifier.**

![Assembled Amplifier-Re² prototype](images/cover.jpg)

Amplifier-Re² combines USB audio reception, digital-to-analog conversion and analog headphone amplification on a six-layer PCB. It was designed for wired headphones when a computer has limited headphone-drive capability or an audio source lacks a 3.5 mm output. The prototype has been hand-assembled and tested with actual audio playback.

## Hardware

| Feature | Design |
| --- | --- |
| USB audio receiver | TI PCM2706C; up to 16-bit / 48 kHz USB audio |
| DAC | TI PCM5102A, I²S input |
| Headphone amplifier | TI TPA6120A2, Class AB current-feedback architecture |
| Input | USB-C, 5 V power and USB audio |
| Amplifier supply | A0509S-2WR3 isolated DC-DC module, nominal ±9 V rails |
| Volume | Dual-gang analog potentiometer |
| Nominal voltage gain | 2×; configurable through R23/R24 |
| Output | 3.5 mm single-ended stereo |
| PCB | Six layers, approximately 70 × 48 mm (bare PCB) |
| Power target | 200 mW into 32 Ω; **not independently measured** |

The DC-DC module is isolated, but the board shares a ground reference; the assembled product is not galvanically isolated end to end. The USB receiver limits the actual USB audio format even though the DAC supports higher rates.

## Architecture

```text
USB-C → PCM2706C → I²S → PCM5102A → Volume → TPA6120A2 → 3.5 mm
  │
  └── 5 V ──┬── 3.3 V LDO rails (USB receiver / DAC)
             └── DC-DC → ±9 V rails (headphone amplifier)
```

Class AB was selected as a compromise between quiescent power and crossover distortion. The analog stage uses bipolar supply rails rather than a simple virtual midpoint. Local decoupling, short feedback loops and deliberate return paths are central to the design.

## PCB layout

![PCB routing](images/PCB.png)

![3D assembly preview](images/PCB_3D.png)

| Layer | Intended function |
| --- | --- |
| [L1](images/layers/L1.png) | Components and primary signals |
| [L2](images/layers/L2.png) | Ground reference plane |
| [L3](images/layers/L3.png) | Auxiliary signals and ground |
| [L4](images/layers/L4.png) | Split power plane |
| [L5](images/layers/L5.png) | Ground reference plane |
| [L6](images/layers/L6.png) | Auxiliary routing and ground |

## Build files

| File | Purpose |
| --- | --- |
| [EasyEDA Pro project](hardware/Class_AB_Amplifier/) | Editable folder-based `.eprj3` source; keep the entire folder together |
| [Schematic](hardware/schematic.png) | Full schematic image |
| [Gerber ZIP](hardware/Gerber.zip) | Six-layer fabrication files |
| [BOM](hardware/BOM.xlsx) | Exported design bill of materials |
| [Assembly notes](docs/ASSEMBLY.md) | Assembly and first power-up notes |
| [Technical report](docs/Technical_Report.pdf) | Design rationale, layout, results and limitations (Chinese) |

The design BOM may differ from the hand-assembled prototype (for example, its B50K volume potentiometer rather than the originally designed B10K). Verify actual component choices, DNP positions, PCB fabrication settings and compatibility with the selected EasyEDA Pro version before ordering. A separate SMT centroid file is not included.

## Prototype and limitations

![Prototype connected for playback](images/application.jpg)

USB playback through the assembled board has been confirmed. Frequency response, THD+N, SNR, channel separation, maximum unclipped power and phone compatibility have not yet been measured or established. The 200 mW marking is a design target, not a measured specification.

- **Insertion pop:** plugging in headphones while the board is operating can produce an audible transient. Connect headphones with the board unpowered and start with low volume. Do not wear headphones during initial bring-up.
- **Single-ended output:** no 4.4 mm balanced output. A future implementation would require a properly designed differential output stage, not just a different jack.
- **Size:** further miniaturization is possible. The DC-DC module and analog potentiometer occupy significant area.

Contributions, reproducibility reports and measured performance data are welcome.

## License

Original hardware design files and their supporting design documentation are licensed under **CERN-OHL-S-2.0** (strongly reciprocal). See [LICENSE](LICENSE) and [NOTICE](NOTICE.md). Third-party component models, datasheets, EasyEDA formats and vendor tools retain their respective owners' rights; this license does not relicense those materials.
