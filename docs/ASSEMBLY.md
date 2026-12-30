# Assembly and first power-up / 焊接及调试

## Before ordering / 下单前

- Keep the complete EasyEDA Pro project folder intact. Open the `.eprj3` project with a compatible EasyEDA Pro release and check schematic-to-PCB consistency, ERC/DRC, fabrication settings and footprint orientation.
- Confirm the six-layer Gerbers, drill files, board outline, layer mapping and fabrication stackup with the board manufacturer. The Gerber archive alone does not document all board ordering options.
- The exported BOM is a design BOM, not a measured as-built inventory. Verify DNP parts, resistor values and potentiometer choice. The tested board has a B50K potentiometer; the design was originally B10K. R19/R20 are 2.2 kΩ in the exported BOM; verify the values actually fitted during tuning before claiming a particular volume law.

## Assembly / 焊接

1. Start with low-profile SMD components, then ICs; check pin 1, USB-C connector alignment, diode polarity and regulator orientation.
2. Check the TPA6120A2 exposed thermal pad and grounding; six-layer copper can draw heat away during hand soldering.
3. Install the DC-DC module, polarized capacitors, potentiometer and headphone socket. Pay special attention to electrolytic capacitor polarity on the negative rail.
4. Inspect for bridges, incomplete joints and unintended DNP population. Check resistance from supply rails to ground with power disconnected.

## First power-up / 首次上电

- Start without headphones, with current-limited 5 V power where possible. Monitor abnormal current, heating and the supply rails.
- Check the two 3.3 V rails and nominal positive/negative 9 V rails before connecting a load. Measure DC offset at both output channels.
- Verify audio with a suitable dummy load and an oscilloscope before connecting headphones. Stop if there is abnormal heating, unexpected DC or oscillation.
- An insertion pop has been observed. Disconnect power before connecting or removing headphones, start with low volume and keep headphones off your ears during initial tests.

## Gain configuration / 增益配置

The design uses a nominal 1 kΩ Rg (R21/R22). R23/R24 are the feedback resistors. The silkscreen lists nominal ratios of 1.5× (499 Ω), 2× (1 kΩ), and 2.5× (1.5 kΩ). The TPA6120A2 is a current-feedback amplifier; changing feedback resistance can affect stability. These options are not all instrument-verified. Confirm the datasheet's stability guidance and check the output on an oscilloscope before using a modified gain configuration.

Do not interpret the 200 mW @ 32 Ω silkscreen as a measured rating. Objective performance and phone compatibility remain unverified.
