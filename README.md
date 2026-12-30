# Protocentral tinyECG Stamp — Hardware

<img src="assets/protocentral-tinyecg-stamp-max30001-angle.jpg" alt="Protocentral tinyECG Stamp module, angled view" width="600">

Open-source hardware design files for the **Protocentral tinyECG Stamp**, a 10.2 × 14.1 mm solder-down module that adds single-lead ECG and respiration to your own board. It carries the [Analog Devices MAX30001](https://www.analog.com/en/products/max30001.html), its 1.8 V regulator, a 32.768 kHz clock and the electrode input network. It needs a host microcontroller.

## Links

| | |
|---|---|
| Datasheet (preliminary) | [datasheet/protocentral-tinyecg-stamp-datasheet.pdf](datasheet/protocentral-tinyecg-stamp-datasheet.pdf) |
| Schematic | [hardware/protocentral-tinyecg-stamp-schematic.pdf](hardware/protocentral-tinyecg-stamp-schematic.pdf) |
| Product page | https://protocentral.com/product/tinyecg-stamp-max30001-ecg-respiration-module/ |
| Arduino library | https://github.com/Protocentral/protocentral_max30001_arduino_library |

## Specifications

- **Front end:** MAX30001, 18-bit ECG at 128, 256 or 512 samples per second, with respiration by bio-impedance on the same two electrodes
- **Module supply (VDD):** 2.0–5.5 V
- **Logic supply (VIO):** 1.65–3.6 V. 5 V logic needs a level shifter
- **Interface:** SPI mode 0, two open-drain interrupts
- **Board:** 10.2 × 14.1 mm, 0.8 mm thick, 6 layers, 20 castellated pads at 1.27 mm pitch

## Pinout

![tinyECG Stamp pinout](assets/protocentral-tinyecg-stamp-max30001-pinout.svg)

## Using the module on your board

`carrier/` holds a KiCad symbol and land pattern for the module. Add `tinyECG_Stamp.kicad_sym` as a symbol library and `tinyECG_Stamp.pretty` as a footprint library, both with the nickname `tinyECG_Stamp`. Read the datasheet's land pattern and design checklist first: turned by 180°, the module shorts your supply to ground, and RL needs a 200k series resistor on your board. The electrode input network is already on the module; extra ESD diodes are optional.

## Repository layout

| Folder | Contents |
|---|---|
| [`hardware/`](hardware/) | KiCad 10 project (`tinyecg_max30001_v3`), schematic PDF, and a STEP model of the bare board without parts |
| [`hardware/production/`](hardware/production/) | Gerbers and drill files, parts list, placement file |
| [`carrier/`](carrier/) | KiCad symbol and land pattern for boards that use the module |
| [`datasheet/`](datasheet/) | Datasheet |

To build the module yourself, order the board with castellated holes, ENIG finish, and filled and capped vias in the pads.

## Revisions

| Revision | Date | Notes |
|---|---|---|
| v3 | 2026-12 | First release as tinyECG Stamp. The back of the board is marked "tinyECG v3" |

The larger tinyECG board for QT Py and XIAO is a different design: see [protocentral_tinyecg_max30001](https://github.com/Protocentral/protocentral_tinyecg_max30001).

## Safety and use in medical products

tinyECG Stamp is a component for building into other products. It is not a finished medical device, and it has not been evaluated or certified to any medical standard. It has no FDA, CE or FCC approval.

If you use it in a medical device, you are responsible for the safety, performance, testing and regulatory approval of that device.

**The module provides no electrical isolation.** Connect electrodes to a person only when the whole system runs from a battery or is properly isolated from mains.

## License

The hardware design files in this repository are licensed under the **CERN Open Hardware Licence Version 2 – Permissive (CERN-OHL-P v2)**. See [LICENSE](LICENSE). The Arduino library is in a separate repository under the MIT License.
