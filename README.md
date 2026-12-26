# ARC-Controller-Mini

<p align="center">
  <strong>ARC SERIES</strong><br>
  <em>A modular robotics controller built around the ESP32-S3.</em>
</p>

<img width="1000" height="700" alt="Screenshot 2026-12-25 182647" src="https://github.com/user-attachments/assets/ed92c00b-9474-47fd-95e2-cbb66a793902" />


**ARC-Controller-Mini is a compact, four-layer robotics controller PCB designed for small mobile robots and experimental mechatronics projects. It is based on an ESP32-S3 module and brings motor control, servo outputs, encoder inputs, battery monitoring, and expansion connections onto one board.**

## Features

- ESP32-S3-WROOM-1-N8R8 controller module
- Four brushed DC motor outputs, implemented using two DRV8833 dual H-bridge drivers
- Two servo signal/power connectors
- Four quadrature encoder interfaces
- USB-C connection for development and USB communication
- Wi-Fi and Bluetooth through the ESP32-S3
- Separate external motor-power input
- 2-cell (2S) battery monitoring and protection circuitry based on the TI BQ76907
- Four-layer PCB; 2 oz copper


## Power architecture

The design separates the battery/protection domain, the system logic domain, the servo supply, and the external motor supply.

- **Battery:** Designed around a 2S pack. The board does not charge the battery.
- **Battery charging:** Use a suitable external 2S balance charger with cell-level monitoring and protection.
- **External motor supply:** Separate regulated DC input for the DRV8833 motor drivers. The current design target is 2.7–10.8 V.
- **Servos:** Dedicated regulated servo rail is planned for the two servo connectors.
- **Logic:** ESP32-S3 and supporting logic use regulated low-voltage rails.

Do not connect supplies outside their documented voltage and polarity limits. See [Safety](Documentation/Safety.md).

## PCB Preview

<img width="1000" height="700" alt="Screenshot 2026-12-25 182647" src="https://github.com/user-attachments/assets/ed92c00b-9474-47fd-95e2-cbb66a793902" />

<img width="1000" height="700" alt="Screenshot 2026-12-25 184256" src="https://github.com/user-attachments/assets/6fe93f24-4854-4faa-98ad-fb1e7ec1d840" />

## Schematic

<img width="2502" height="1802" alt="Schematic_ARC-Controller_2026-12-25" src="https://github.com/user-attachments/assets/a575f036-05cd-4391-83c2-f063a395eac9" />

## PCB Layout

<img width="1000" height="700" alt="Screenshot 2026-12-26 091944" src="https://github.com/user-attachments/assets/f20b4e53-1252-40cc-b39a-31f374b84774" />

### Top Layer

<img width="1000" height="700" alt="Screenshot 2026-12-26 092026" src="https://github.com/user-attachments/assets/2157a917-3a43-4d2f-a1e5-2abe8783a5fe" />

### Inner 1 (GND Plane)

<img width="1000" height="700" alt="Screenshot 2026-12-26 092141" src="https://github.com/user-attachments/assets/a93e114e-7d55-4779-b815-4447ab54f482" />

### Inner 2

<img width="1000" height="700" alt="Screenshot 2026-12-26 092125" src="https://github.com/user-attachments/assets/e42d7860-2a8e-4b40-9b40-13e207f264e8" />

### Bottom Layer

<img width="1000" height="700" alt="Screenshot 2026-12-26 092100" src="https://github.com/user-attachments/assets/4a96c73b-7c6a-4b27-8cbe-257679760afe" />

## BOM

| ID | Name | Designator | Footprint | Quantity | Supplier | Supplier Part | Price | link |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 100nF | C1,C4,C23,C26,C38,C41 | C0603 | 6 | LCSC | C14663 | 0.004 | https://item.szlcsc.com/362304.html |
| 2 | 22uF | C3 | C0603 | 1 | LCSC | C109448 | 0.104 | https://item.szlcsc.com/362304.html |
| 3 | 75pF | C5 | C0603 | 1 | LCSC | C282074 | 0.004 | https://item.szlcsc.com/362304.html |
| 4 | 100nF | C6,C17,C33,C34,C35,C36 | C0603 | 6 | LCSC | C77050 | 0.014 | https://item.szlcsc.com/362304.html |
| 5 | 100nF | C8,C12 | C0603 | 2 | LCSC | C45000 | 0.016 | https://item.szlcsc.com/362304.html |
| 6 | 10uF | C24,C27,C42 | C0603 | 3 | LCSC | C380314 | 0.031 | https://item.szlcsc.com/362304.html |
| 7 | 3.3nF | C30 | C0603 | 1 | LCSC | C519423 | 0.005 | https://item.szlcsc.com/362304.html |
| 8 | 1uF | C2,C10,C14,C15,C16 | C0402 | 5 | LCSC | C29266 | 0.003 | https://item.szlcsc.com/15869.html |
| 9 | 220nF | C9,C11,C13 | C0402 | 3 | LCSC | C525229 | 0.005 | https://item.szlcsc.com/15869.html |
| 10 | 10nF | C25,C28 | C0402 | 2 | LCSC | C15195 | 0.003 | https://item.szlcsc.com/15869.html |
| 11 | 2.2uF | U11,U13 | C0402 | 2 | LCSC | C2897300 | 0.022 | https://item.szlcsc.com/15869.html |
| 12 | 22uF | C7,C31,C32,C37 | C1210 | 4 | LCSC | C21397 | 0.273 | https://item.szlcsc.com/364452.html |
| 13 | 22uF | C29,C40 | C1210 | 2 | LCSC | C913632 | 0.859 | https://item.szlcsc.com/364452.html |
| 14 | 10uF | C39 | C1210 | 1 | LCSC | C319189 | 0.247 | https://item.szlcsc.com/364452.html |
| 15 | XT60PW-M | CN1 | CONN-TH_XT60PW-M | 1 | LCSC | C98732 | 0.592 | https://atta.szlcsc.com/upload/public/pdf/source/20180125/C98732_15168617837851301983.pdf |
| 16 | S3B-XH-A (LF)(SN) | CN2 | CONN-TH_S3B-XH-A-LF-SN | 1 | LCSC | C157928 | 0.082 | https://item.szlcsc.com/169276.html |
| 17 | TPD4E02B04DQAR | D1,D2 | USON-10_L2.5-W1.0-P0.50-BL | 2 | LCSC | C106794 | 0.289 | https://www.ti.com/cn/lit/ds/symlink/tpd4e05u06.pdf?ts=1625042674763 |
| 18 | 0297025.WXNV | F1 | FUSE-TH_L10.9-W3.8-P8.10 | 1 | LCSC | C151097 | 0.118 | https://atta.szlcsc.com/upload/public/pdf/source/20180530/C207027_95461BAAB78A74DD02EA118A9C813720.pdf |
| 19 | Header-Male-2.54_1x4 | H1,H5 | HDR-TH_4P-P2.54-V-M | 2 | LCSC | C124378 | 0.051 | https://item.szlcsc.com/502959.html |
| 20 | Header-Male-2.54_1x3 | H2,H3 | HDR-TH_3P-P2.54-V-M-1 | 2 | LCSC | C49257 | 0.029 | https://item.szlcsc.com/50265.html |
| 21 | Header-Male-2.54_1x6 | H4,H8 | HDR-TH_6P-P2.54-V-M-1 | 2 | LCSC | C37208 | 0.042 | https://item.szlcsc.com/38187.html |
| 22 | Header-Male-2.54_1x2 | H6 | HDR-TH_2P-P2.54-V-M-1 | 1 | LCSC | C86471 | 0.395 | https://item.szlcsc.com/366904.html |
| 23 | 2.2uH | L1,L3 | IND-SMD_L4.0-W4.0_XAL4030-332MEC | 2 | LCSC | C5361188 | 4.831 | https://cn.bing.com/search?q=datasheet: XAL4030-332MEC |
| 24 | 10uH | L2 | IND-SMD_L10.0-W10.0-2 | 1 | LCSC | C5328921 |  | https://atta.szlcsc.com/upload/public/pdf/source/20210424/FF6B45A7C138660F73873B91682E5EAF.pdf |
| 25 | FC-2012HRK-620D | LED1,LED4 | LED0805-RD | 2 | LCSC | C84256 | 0.014 | https://item.szlcsc.com/255094.html |
| 26 | 0805G (Green) | LED2,LED3,LED5,LED6,LED7,LED8 | LED0805-R-RD | 6 | LCSC | C2297 | 0.017 | https://item.szlcsc.com/88042.html |
| 27 | WJ126V-5.0-2P | P1,P2,P3,P4,P5 | CONN-TH_WJ126V-5.0-2P | 5 | LCSC | C8404 | 0.094 | https://so.szlcsc.com/global.html?c=&k=C8404 |
| 28 | CSD17306Q5A | Q1,Q2,Q3,Q4 | DFN-8_L5.8-W4.9-P1.27-LS6.0-BL-1 | 4 | LCSC | C181582 | 1.214 | https://atta.szlcsc.com/upload/public/pdf/source/20180207/C182469_15179899806101356594.pdf |
| 29 | CSD18535KTT | Q5 | TO-263-2_L10.2-W8.5-P2.54-LS15.2-TL | 1 | LCSC | C2877333 | 2.301 | https://atta.szlcsc.com/upload/public/pdf/source/20200414/C432735_2EB73EFDD3ED8AEB7B027D8E9982258F.pdf |
| 30 | 10kΩ | R1,R3,R6,R40 | R0603 | 4 | LCSC | C25804 | 0.001 | https://www.mouser.in/datasheet/2/447/PYu_RT_1_to_0_01_RoHS_L_11-1669912.pdf |
| 31 | 5.1kΩ | R2,R4,R43,R53,R54,R57 | R0603 | 6 | LCSC | C23186 | 0.002 | https://www.mouser.in/datasheet/2/447/PYu_RT_1_to_0_01_RoHS_L_11-1669912.pdf |
| 32 | 0Ω | R5,R7 | R0603 | 2 | LCSC | C21189 | 0.001 | https://www.mouser.in/datasheet/2/447/PYu_RT_1_to_0_01_RoHS_L_11-1669912.pdf |
| 33 | 100kΩ | R8,R12,R23,R27,R35,R41 | R0603 | 6 | LCSC | C25803 | 0.002 | https://www.mouser.in/datasheet/2/447/PYu_RT_1_to_0_01_RoHS_L_11-1669912.pdf |
| 34 | 4.7kΩ | R9,R10,R38,R39,R44,R45,R46,R47,R48,R49,R50,R51 | R0603 | 12 | LCSC | C23162 | 0.001 | https://www.mouser.in/datasheet/2/447/PYu_RT_1_to_0_01_RoHS_L_11-1669912.pdf |
| 35 | 100Ω | R11,R14,R17,R22 | R0603 | 4 | LCSC | C22775 | 0.001 | https://www.mouser.in/datasheet/2/447/PYu_RT_1_to_0_01_RoHS_L_11-1669912.pdf |
| 36 | 13.3kΩ | R13 | R0603 | 1 | LCSC | C25952 | 0.002 | https://www.mouser.in/datasheet/2/447/PYu_RT_1_to_0_01_RoHS_L_11-1669912.pdf |
| 37 | 10Ω | R15,R19,R20,R21,R28,R29,R30,R31 | R0603 | 8 | LCSC | C22859 | 0.001 | https://www.mouser.in/datasheet/2/447/PYu_RT_1_to_0_01_RoHS_L_11-1669912.pdf |
| 38 | 1.3kΩ | R16 | R0603 | 1 | LCSC | C22767 | 0.002 | https://www.mouser.in/datasheet/2/447/PYu_RT_1_to_0_01_RoHS_L_11-1669912.pdf |
| 39 | 47kΩ | R24,R26 | R0603 | 2 | LCSC | C25819 | 0.003 | https://www.mouser.in/datasheet/2/447/PYu_RT_1_to_0_01_RoHS_L_11-1669912.pdf |
| 40 | 1kΩ | R32,R33,R58,R59,R60,R61,R62 | R0603 | 7 | LCSC | C21190 | 0.002 | https://www.mouser.in/datasheet/2/447/PYu_RT_1_to_0_01_RoHS_L_11-1669912.pdf |
| 41 | 2.2kΩ | R34 | R0603 | 1 | LCSC | C4190 | 0.002 | https://www.mouser.in/datasheet/2/447/PYu_RT_1_to_0_01_RoHS_L_11-1669912.pdf |
| 42 | 100kΩ | R36 | R0603 | 1 | LCSC | C14675 | 0.002 | https://www.mouser.in/datasheet/2/447/PYu_RT_1_to_0_01_RoHS_L_11-1669912.pdf |
| 43 | 316kΩ | R37 | R0603 | 1 | LCSC | C185340 | 0.001 | https://www.mouser.in/datasheet/2/447/PYu_RT_1_to_0_01_RoHS_L_11-1669912.pdf |
| 44 | 7.87kΩ | R42 | R0603 | 1 | LCSC | C23236 | 0.003 | https://www.mouser.in/datasheet/2/447/PYu_RT_1_to_0_01_RoHS_L_11-1669912.pdf |
| 45 | 13.7kΩ | R52,R55 | R0603 | 2 | LCSC | C22793 | 0.002 | https://www.mouser.in/datasheet/2/447/PYu_RT_1_to_0_01_RoHS_L_11-1669912.pdf |
| 46 | 6.8kΩ | R56 | R0603 | 1 | LCSC | C23212 | 0.002 | https://www.mouser.in/datasheet/2/447/PYu_RT_1_to_0_01_RoHS_L_11-1669912.pdf |
| 47 | 1mΩ | R18,R25 | RES-SMD_L6.3-W3.2_R2512 | 2 | LCSC | C4944118 | 0.137 | https://img.jlc.com/image//data/smt-stock-produce/componentSizePhoto/2021-12-22/89d279d64d794dfc8c71ee9947190e4f/BG2112210952_D21122000322_font.png |
| 48 | B3U-1000P | SW1,SW2 | KEY-SMD_B3U-1000PM | 2 | LCSC | C231329 | 0.163 | https://item.szlcsc.com/260788.html |
| 49 | LM74700QDBVTQ1 | U1 | SOT-23-6_L2.9-W1.6-P0.95-LS2.8-TL | 1 | LCSC | C2653623 | 2.716 | https://item.szlcsc.com/169042.html |
| 50 | ESP32-S3-WROOM-1(N8R8) | U2 | WIRELM-SMD_ESP32-S3-WROOM-1 | 1 | LCSC | C2913201 | 5.18 | https://www.mouser.cn/datasheet/2/891/Espressif_ESP32_S3_WROOM_1_1U_Preliminary-2530171.pdf |
| 51 | S4B-PH-SM4-TB(LF)(SN) | U3,U14,U15,U16 | CONN-SMD_S4B-PH-SM4-TB-LF-SN | 4 | LCSC | C265102 | 0.963 | https://atta.szlcsc.com/upload/public/pdf/source/20180829/C265102_2B408D0BD23562980F524E0F16A6C1B8.pdf |
| 52 | TPS54302DDCR_C311983 | U4 | SOT-23-6_L2.9-W1.6-P0.95-LS2.8-BL | 1 | LCSC | C311983 | 0.251 | https://item.szlcsc.com/169042.html |
| 53 | BQ76907RGRR | U5 | VQFN-20_L3.5-W3.5-P0.50-TL-EP2.1 | 1 | LCSC | C22458649 | 1.736 | https://www.ti.com/cn/lit/ds/symlink/tps7a8300.pdf?ts=1644476229615 |
| 54 | INA226AIDGSR | U6 | MSOP-10_L3.0-W3.0-P0.50-LS5.0-BL | 1 | LCSC | C49851 | 0.67 | https://item.szlcsc.com/221388.html |
| 55 | TPS62130RGTR | U7 | QFN-16_L3.0-W3.0-P0.50-TL-EP1.7 | 1 | LCSC | C43590 | 1.062 | https://item.szlcsc.com/44583.html |
| 56 | ADUM1250ARZ_C579378 | U8 | SOIC-8_L5.0-W4.0-P1.27-LS6.0-BL | 1 | LCSC | C579378 | 5.497 | https://item.szlcsc.com/417287.html |
| 57 | TPS2121RUXR | U9 | VQFN-HR-12_L2.5-W2.0-P0.50-BL | 1 | LCSC | C485916 | 0.858 | https://item.szlcsc.com/494503.html?ref=editor&logined=true |
| 58 | DRV8833RTYR | U10,U12 | QFN-16_L4.0-W4.0-P0.65-TL-EP2.6 | 2 | LCSC | C154936 | 2.773 | https://item.szlcsc.com/217651.html |
| 59 | TPS62162DSGT | U17 | WSON-8_L2.0-W2.0-P0.65-BL-EP | 1 | LCSC | C2863597 | 1.333 | https://item.szlcsc.com/310016.html |
| 60 | TYPE-C-31-M-12 | USBC1 | USB-C_SMD-TYPE-C-31-M-12_1 | 1 | LCSC | C165948 | 0.189 | https://item.szlcsc.com/datasheet/TYPE-C-31-M-12/177331.html?spm=sc.gbn.xds.a___sc.gbn.hd.ss&lcsc_vid=RgMNUVYEQARbV1xTElVcVwIAFFBXVwBfEQdfX1UCRAcxVlNTQFBcUlFXT1hYVTsOAxUeFF5JWA0NAgAHWQIASA%3D%3D |

## JLCPCB Cart Screenshot

<img width="959" height="508" alt="image" src="https://github.com/user-attachments/assets/719c05b7-7df0-48fe-8c68-dc72ad943ff1" />
