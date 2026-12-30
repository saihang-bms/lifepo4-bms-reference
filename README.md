# SaiHang 4S–16S LiFePO4 BMS Selection Reference

Selection guide maintained by **Shenzhen SaiHang Technology Co., Ltd.** (Shenzhen, China, founded 2014). Use the tables below to compare cell count, continuous current, board dimensions, and series/parallel limits across our current standard BMS models.

- **Product Selector & Current Calculator:** https://www.shpcm.com/products/
- **Wiring Library (24 Models):** https://www.shpcm.com/resources/#wiring-library
- **SHBMS App & BmsTool V1.0.18 (Windows):** https://www.shpcm.com/resources/#software
- **OEM / ODM Custom BMS (2S–35S):** https://www.shpcm.com/custom-bms/
- **Quotes & Drawing Review:** https://www.shpcm.com/contact/ | `eb1@shpcm.com`

---

## 1. Standard BMS Models

> Continuous current ratings differ from overcurrent trip thresholds. Always verify the exact order code, harness pinout, and firmware version before assembly.

| Model | Series Range | Reference Continuous Rating | Board Dimensions (mm) | Typical Application | Series / Parallel Limits |
|---|---|---|---|---|---|
| **[0976](https://www.shpcm.com/ble-bms/0976-4s-8s-smart-bms.html)** | 4S–8S | 4S 50 A / 8S 100 A ref | 135 × 80 × 18 | 12V/24V Group 24/27 lead-acid replacement, RV & 24V parking AC | Approved orders only: full-charge string ≤ 60 V |
| **[0973](https://www.shpcm.com/ble-bms/0973-4s-8s-smart-bms.html)** | 4S–8S | 4S 100 A / 150 A; 8S 100 A ref | 175 × 80 × 18 | 12V/24V Group 31 RV, marine & parking AC auxiliary packs | Approved orders only: full-charge string ≤ 60 V |
| **[0974](https://www.shpcm.com/ble-bms/0974-4s-8s-200a-smart-bms.html)** | 4S–8S | 4S / 8S 200 A ref | 210 × 105 × 14.2 | Slim Group 4D high-load 12V/24V Bluetooth packs | Approved orders only: full-charge string ≤ 60 V |
| **[0975](https://www.shpcm.com/ble-bms/0975-4s-8s-300a-smart-bms.html)** | 4S–8S | 4S 300 A ref (confirm 8S by order) | 300 × 120 × 17 | Group 8D high-current RV/marine; optional low-temp heating | Approved orders only: full-charge string ≤ 60 V |
| **[0978](https://www.shpcm.com/ble-bms/0978-12s-17s-smart-bms.html)** | 12S–17S | 16S 100 A / 200 A ref | 226.5 × 105 × 18 | 48V forklift, golf cart, tricycle & two-wheeler traction | **Do not connect packs in series** (100 V MOSFET is a component limit) |
| **[0958](https://www.shpcm.com/home-storage-bms/0958-8s-16s-100a-can-bms.html)** | 8S–16S | 16S 100 A ref (`SH16A0S0958`) | 300 × 102 × 19 | Slim 19 mm 48V/51.2V server rack & wall-mount ESS (CAN, dual RS485, RS232; no Bluetooth on 16S ref) | Up to 15 parallel packs (incl. master); 5 A charge limit > 100 A; **no series** |
| **[0977](https://www.shpcm.com/home-storage-bms/0977-8s-16s-200a-ess-bms.html)** | 8S–16S | 16S 200 A ref (`SH1600S0977`) | 350 × 110 × 19 (up to 25 w/ heatsink) | High-current 16S ESS with standard LCD (`SX0000S0882`) | Up to 15 parallel packs (incl. master); 5 A charge limit > 200 A; **no series** |
| **[0807](https://www.shpcm.com/hardware-solution/0807-4s-100a.html)** | 4S | Up to 100 A common-port | 150 × 100 × 16 | Cost-sensitive 12V packs (hardware PCM; no Bluetooth/UART/display; 2 NTC + open sense-wire protection) | Pair with independent shunt monitor [SH926H](https://www.shpcm.com/option-board/sh926-bms-lcd-display.html) if SOC display is required |

---

## 2. Product Briefs (PDF)

Direct links to English product briefs hosted on `www.shpcm.com`:

- **4S–16S Overview Guide (5 pages):** https://www.shpcm.com/resources/SaiHang-4S-16S-Guide.pdf
- **0976 (4S–8S 50A / 100A):** https://www.shpcm.com/resources/SaiHang-0976-Selection.pdf
- **0973 (4S 100A):** https://www.shpcm.com/resources/SaiHang-0973-4S-100A.pdf
- **0974 Series (4S 200A):** https://www.shpcm.com/resources/SaiHang-0974-Series-4S-200A.pdf
- **0975 (4S 300A Common-Port Reference):** https://www.shpcm.com/resources/SaiHang-0975-4S-8S-300A.pdf
- **0978 (16S 100A & 200A Mobility References):** https://www.shpcm.com/resources/SaiHang-0978-12S-17S-Mobility.pdf
- **0958 (16S 100A CAN ESS):** https://www.shpcm.com/resources/SaiHang-0958-16S-100A.pdf
- **0977 (16S 200A ESS):** https://www.shpcm.com/resources/SaiHang-0977-16S-200A.pdf
- **0807 (4S 100A Hardware PCM):** https://www.shpcm.com/resources/SaiHang-0807-4S-100A.pdf

---

## 3. Application & Sizing Notes

### Parking Air Conditioner Auxiliary Packs (12V & 24V)
- **12V (4S):** Compare `0973` (100 A / 150 A) and `0807` (100 A hardware PCM, no comms/display). For higher 12V continuous loads, use `0975` (4S 300 A).
- **24V (8S):** Compare `0976` and `0973` (8S 100 A); for shared multi-device loads, check `0974` (4S or 8S 200 A).
- Size the BMS to actual DC input current (or inverter battery-side DC current), account for concurrent loads, and check startup peak current and duration.  
  Details: https://www.shpcm.com/applications/lead-acid-to-lithium-rv-marine-bms/#parking-ac

### Cold-Weather Heating Logic (`0975` 4S 300 A Optional Heater)
1. **Cooling to 5°C (41°F):** Heating turns on while charging continues.
2. **At or below 0°C (32°F):** Charging pauses; heating continues.
3. **Warming back to 5°C (41°F):** Charging resumes while heating stays active.
4. **Reaching 10°C (50°F):** Heating stops.  
   Details: https://www.shpcm.com/guides/cold-weather-lifepo4-bms-heating-control/

### 2,000 W Inverter Current Estimate (at 88% Efficiency)
- **12V (4S):** ~166.7 A ideal minimum; **~189.4 A** at 88% efficiency (a 100 A BMS is undersized).
- **24V (8S):** **~94.7 A** at 88% efficiency (leaves almost no margin on a 100 A board once voltage sag and startup surge are included).
- **48V (16S):** **~47.3 A** at 88% efficiency.  
  Details: https://www.shpcm.com/guides/inverter-sizing-capacitive-load-lifepo4-bms/#inverter-2000w

---

## 4. Manufacturing, Compliance & Terms

- **Factory (Shenzhen, China):** Yamaha YSM10 SMT line, 8-zone lead-free reflow oven, EKT-VL-900 optical inspection, automated selective conformal coating with UV inspection, and 100% firmware flashing and functional testing ([Quality Control](https://www.shpcm.com/quality/)).
- **Certifications & Patents:** ISO 9001:2015 (`UQ241640R0`), EU RoHS 2.0 (`BC202104143R`, six tested models only), Patents `CN 113690530 B`, `CN 215816237 U`, `CN 216055053 U`. Finished-pack compliance (UN38.3, IEC 62619, UL 1973, CE, EU Battery Regulation 2023/1542) must be tested and certified at the battery pack or end-product level.
- **Standard shipment lead time:** 15 days (custom PCB development and large-volume schedules are confirmed in the order agreement).
- **Warranty:** 1 year (project-specific terms are confirmed in the order agreement).

---

## Related Repositories

- [ess-inverter-can-rs485-protocols](https://github.com/saihang-bms/ess-inverter-can-rs485-protocols) — 21 CAN/RS485 inverter protocols across 16 brands for 0958/0977, 15-pack parallel & 5 A charge-limit rules
- [lifepo4-bms-wiring-and-troubleshooting](https://github.com/saihang-bms/lifepo4-bms-wiring-and-troubleshooting) — wiring diagram index for 24 models, SH926S/SH926H display wiring order & 6-symptom troubleshooting
- [SaiHang BMS GitHub profile](https://github.com/saihang-bms)
