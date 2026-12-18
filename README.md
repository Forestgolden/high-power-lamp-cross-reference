# High-Power Specialty Lamp Cross-Reference Datasets (1 kW – 32 kW)

Open, machine-readable CSV datasets compiling published electrical, dimensional and equipment-fit specifications for high-power industrial discharge lamps maintained by **[Kilowatt Lamps](https://kilowattlamps.com/)**.

Designed for cinema projection engineers, semiconductor lithography maintenance teams, PCB / screen-printing exposure operators, BOM automation scripts and procurement reference.

## Included Open CSV Datasets

| Dataset File | Lamp Division | Rows | Interactive Web Lookup |
|---|---|---:|---|
| [`datasets/xenon-lamp-cross-reference.csv`](datasets/xenon-lamp-cross-reference.csv) | **Xenon Short-Arc Lamps (1–32 kW)** — OSRAM XBO, USHIO DXL/UXL, Christie CDXL/CXL, ORC XM, LTI, Hanovia, Philips, SQP, Yumex | 33 | [Xenon Cross-Reference Chart](https://kilowattlamps.com/cross-reference) |
| [`datasets/mercury-short-arc-lamps.csv`](datasets/mercury-short-arc-lamps.csv) | **Super-High-Pressure Mercury Short-Arc (1–8 kW)** — OSRAM HBO, USHIO USH, ARC HSA for wafer steppers & mask aligners | 36 | [Mercury Lithography Catalog](https://kilowattlamps.com/mercury) |
| [`datasets/uv-exposure-lamp-cross-reference.csv`](datasets/uv-exposure-lamp-cross-reference.csv) | **Metal-Halide Tubular UV Exposure Lamps** — 128 physical lamp groups (1,177 OEM codes) across ORC, Olec, Ushio, Theimer, NuArc, Amergraph | 128 | [UV Exposure Cross-Reference](https://kilowattlamps.com/exposure-lamps) |

## Quick Preview: Popular Digital Cinema Xenon Families

| Wattage | OSRAM XBO | USHIO DXL | Christie CDXL | Typical Projectors |
|---:|---|---|---|---|
| 1.6 kW | `XBO 1600W/HS OFR` | `DXL-16BAF` | `CDXL-16M` | Barco DP2K-8S / DP2K-10S, Christie CP2208 |
| 2.0 kW | `XBO 2000W/DTP OFR` | `DXL-20SN` | `CDXL-20SD` | Barco DP2K-12C / DP2K-15C, Christie CP2210/2215 |
| 3.0 kW | `XBO 3000W/DHP L OFR` | `DXL-30BA` | `CDXL-30SD` | Barco DP2K-20C, Christie CP2220, NEC NC2000C |
| 4.5 kW | `XBO 4500W/DHP OFR` | `DXL-45BAF` | `CDXL-45` | Barco DP2K-23B / DP4K-23B, Christie CP4220 |
| 6.0 kW | `XBO 6000W/DHP L OFR` | `DXL-60BA` | `CDXL-60SD` | Barco DP2K-32B / DP4K-32B, Christie CP4230 |
| 7.0 kW | `XBO 7000W/HS OFR` | `UXL-70SC` | — | Searchlights, follow spots, large-format cinema |

> Interactive search by OEM part number, ordering code (e.g. `5002323`), wattage or machine model is available at **[kilowattlamps.com](https://kilowattlamps.com/)**.

## Engineering & Import Reference Guides

- [How to Read a Xenon Lamp Part Number (OSRAM XBO, USHIO DXL/UXL, Christie CDXL)](https://kilowattlamps.com/guides/how-to-read-a-xenon-lamp-part-number)
- [HS Code 8539.41 & International Customs Guide for High-Power Arc Lamps](https://kilowattlamps.com/guides/hs-code-and-customs-for-xenon-lamps)
- [PCB & Screen-Printing Metal-Halide UV Exposure Lamp Selection Guide (Fe / Ga / Hg Doping)](https://kilowattlamps.com/guides/pcb-screen-uv-exposure-lamp-guide)
- [Super-High-Pressure Mercury Short-Arc Lamps for Lithography & Mask Aligners](https://kilowattlamps.com/guides/mercury-short-arc-lithography-lamp-guide)
- [High-Power Discharge Lamp Safety & Handling Checklist](https://kilowattlamps.com/safety)

## Quick Python Example

```python
import csv

with open("datasets/xenon-lamp-cross-reference.csv", encoding="utf-8") as f:
    rows = list(csv.DictReader(f))

print(f"Loaded {len(rows)} xenon lamp families")
for r in rows[:5]:
    print(r)
```

## Disclaimer & Trademarks

- Specifications are compiled from published manufacturer datasheets and public cross-reference catalogs for engineering identification only.
- Always confirm overall length, light-centre length (LCL), base/cable configuration, polarity, and UV doping (Fe/Ga/Hg) against your equipment manual before ordering.
- OSRAM, XBO, HBO, USHIO, Christie, Barco, NEC, Sony, ORC, Olec, Theimer, NuArc and Amergraph are trademarks of their respective owners. Kilowatt Lamps is an independent B2B supplier not affiliated with those manufacturers.

## Maintainer & Technical Inquiries

- Website: https://kilowattlamps.com
- Technical RFQ / Cross-Reference Check: https://kilowattlamps.com/quote
- Direct Email: `sales@kilowattlamps.com`


## Latest Interactive Tools & Reference Guides (v1.1.0)

- **Live HTML Reference Portal**: https://forestgolden.github.io/high-power-lamp-cross-reference/
- **Open 313-Model Interactive OEM Lamp Matcher & Export Packing Estimator**: https://kilowattlamps.com/cross-reference
- [Interactive 313-Model OEM Cross-Reference & Air-Freight Packing Estimator](https://kilowattlamps.com/cross-reference) — Filter Xenon, Mercury HBO, and UV Exposure replacements live and estimate export gross weight.
- [Xenon, Mercury & UV Lamp HS Codes & Air-Freight Customs Guide](https://kilowattlamps.com/guides/xenon-mercury-uv-lamp-hs-code-air-freight-customs-guide) — HS 8539.49 / 8539.41 / 8539.39 customs clearance, COO/MTC/COC & pressurized shipping checklist.
- [ORC HHL & Theimer Violux UV Exposure Lamp Replacement Guide](https://kilowattlamps.com/guides/orc-hhl-theimer-violux-uv-exposure-lamp-replacement-guide) — Suffix decoding (B-FL-N vs C-FS), Fe/Ga/Hg doping spectra, and base-pin verification.
- [Solar Simulator Xenon Short-Arc Lamp Selection Guide](https://kilowattlamps.com/guides/solar-simulator-xenon-lamps) — AM1.5G spectral matching and arc stability for PV testing.
