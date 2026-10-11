# PAW3395 Sensor Board

A compact breakout board for the PixArt PAW3395 optical sensor, one of the best tracking sensors available, for trackballs and pointing devices in custom keyboards.

It's built on the same board design as the [Skree PMW3389 board](https://github.com/WainingForests/PMW3389), so it fits the same mounts. The sensor's electrical layout comes from [badjeff's open-source PAW3395 board](https://github.com/badjeff/paw3395-pcb), rebuilt for Skree connectors and the Skree board outline.

Designed to work on the **Skree Pawpaw** and **Cosmos wireless Lemon** builds, or your own design.

![PAW3395 Sensor Board](3395-JST-SH.png)

## Features

- **Same footprint as the Skree PMW3389**: swap sensors without changing your mount
- **Two connector versions**: JST-SH (dual-sided cable) or flexible ribbon cable for VIK
- **Onboard 1.8V regulator**: run it from your controller's 3.3V
- **Complete filtering**: onboard capacitors for stable sensor operation

## Specifications

- **Sensor**: PixArt PAW3395DM-T6QU
- **Resolution**: Up to 26,000 CPI/DPI
- **Tracking Speed**: Up to 650 IPS (inches per second)
- **Acceleration**: Up to 50g
- **Lens**: LM19-LSI or LOAE-LSI1
- **Power Supply**: 3.3V in (onboard 1.8V LDO for the sensor)
- **Interface**: SPI

## Firmware

| Firmware | Status |
|-|-|
| **ZMK** | Works now with [badjeff/zmk-paw3395-driver](https://github.com/badjeff/zmk-paw3395-driver) (built for nRF52840, e.g. XIAO BLE). See that repo for the `west.yml` and overlay setup. |
| **QMK** | A compiled driver is in progress and will be added here. |

**About the NDA:** PixArt keeps the PAW3395's register tables under NDA, so they can't be published here, and that's what you'd need to write your own driver. PixArt isn't difficult to contact if you want to go that route.

## Pin Assignments

### JST-SH Connector (Left side)
1. VCC (3.3V)
2. GND
3. MOSI
4. MISO
5. SCK
6. CS

### SPI Header (Right side)
- **CS** - Chip Select
- **GND** - Ground
- **3v3** - 3.3V Power Supply
- **MISO** - Master In Slave Out
- **MOSI** - Master Out Slave In
- **SCK** - Serial Clock

## Assembly Instructions

### Required Components
- PAW3395 sensor (pre-installed on breakout board)
- Optical lens (LM19-LSI or LOAE-LSI1)

### Steps

1. **Remove Polyimide Dust Cover**
   - The sensor comes with a thin amber/brown protective film
   - **IMPORTANT:** Hold the board vertically during removal so dust can't fall into the sensor holes
   - Carefully peel off using tweezers or a fingernail

2. **Install Optical Lens**
   - DO NOT FORCE ANYTHING. When properly aligned the lens almost falls into place. Forcing can damage the PixArt sensor!
   - Line up the lens's bump with the matching flat section on the sensor
   - Ensure it sits flat and centered
   - The lens is held by friction - no adhesive needed
   - Keep the lens clean and free of fingerprints

3. **Connect to Controller**
   - Use either the JST-SH connector or the SPI header pins
   - Use 3.3V power (NOT 5V)
   - Connect SPI lines according to your microcontroller pinout

## Electrical Specifications

- **Supply Voltage**: 3.3V input (regulated to 1.8V on the board)
- **Logic Levels**: 3.3V

## Design Files

| File | What it is |
|-|-|
| `3395 JST-SH Easyeda-STD.json` | EasyEDA (Standard) project, JST-SH version |
| `3395 VIK Easyeda-STD.json` | EasyEDA (Standard) project, VIK version |
| `3395 skree vik.step` | 3D model (STEP) |
| `3395-JST-SH.png`, `3395-VIK.png` | Board renders |
| `PAW3395_Assembly_Guide.docx` | Printable assembly guide |
| `PAW3395_Quick_Start_Card.docx` | Quick start card |

## Manufacturing

The board is designed for easy fabrication with most PCB manufacturers:
- **Layers**: 2
- **PCB Thickness**: 1.6mm
- **Copper Weight**: 1oz
- **Surface Finish**: ENIG or HASL

Recommended manufacturers: JLCPCB, PCBWay, OSH Park

## Important Notes

⚠️ **Warnings:**
- The board takes 3.3V - DO NOT connect to 5V
- Always remove the polyimide film with the board held vertically to keep dust out of the sensor
- Avoid touching the sensor surface or lens with bare hands
- ESD sensitive - handle with appropriate precautions

💡 **Tips:**
- Keep the lens clean for optimal tracking performance
- Use shielded cables for the JST-SH connection to minimize EMI
- Add a small amount of kapton tape around the lens if needed to prevent light leaks

## Troubleshooting

**Sensor not responding:**
- Verify 3.3V power supply
- Check SPI connections
- Ensure the polyimide film has been removed
- Verify the lens is properly seated

## License

This hardware design is licensed under the CERN Open Hardware Licence Version 2 - Strongly Reciprocal (CERN-OHL-S v2). See [LICENSE](LICENSE.md) for full details.

**In short:**
- Credit the original designers (Skree LLC and badjeff)
- If you share or sell boards made from a modified version, share your modified design files under the same licence

The sensor circuit is derived from [badjeff/paw3395-pcb](https://github.com/badjeff/paw3395-pcb), licensed under CERN-OHL-P v2. See [NOTICE](NOTICE.md).

## Support & Contact

For assistance, questions, or licensing inquiries:
- **Email:** thebigskree@gmail.com
- **Discord:** [Skree Discord](https://discord.gg/cvjx4dNKsA) (#Alakuu)
- **YouTube:** [@skreellc](https://youtube.com/@skreellc)
- **Store:** [skree.us](https://skree.us)

## Contributing

Contributions are welcome! Please feel free to submit:
- Bug reports
- Feature requests
- Pull requests for improvements
- Documentation updates

## Credits

- Board design: Skree LLC (WainingForests)
- Sensor circuit: [badjeff](https://github.com/badjeff/paw3395-pcb)
- ZMK driver: [badjeff](https://github.com/badjeff/zmk-paw3395-driver)
- PAW3395 sensor: PixArt Imaging

## Related Projects

- [badjeff/zmk-paw3395-driver](https://github.com/badjeff/zmk-paw3395-driver) - ZMK driver
- [Skree PMW3389 board](https://github.com/WainingForests/PMW3389) - same board design, PMW3389 sensor
- [ZMK Firmware](https://zmk.dev/) - Wireless keyboard firmware
- [QMK Firmware](https://qmk.fm/) - Keyboard firmware with pointing device support
- [Cosmos Keyboard Generator](https://ryanis.cool/cosmos) - Modern keyboard design tool

## Changelog

### v1.0 (Current)
- Initial release
- JST-SH and VIK versions
