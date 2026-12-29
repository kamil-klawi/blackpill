# BlackPill

![KiCad](https://img.shields.io/badge/KiCad-10.0%2B-blue?style=flat-square&logo=kicad)
![MCU](https://img.shields.io/badge/MCU-STM32F411CEU6-03234B?style=flat-square&logo=stmicroelectronics)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)
![Status](https://img.shields.io/badge/Status-Gotowy-green?style=flat-square)

Projekt studencki polegający na odtworzeniu (inżynierii wstecznej i ponownym zaprojektowaniu w KiCad) płytki ewaluacyjnej **[KAmod BlackPill 411](https://kamami.pl/zestawy-uruchomieniowe-stm32/1195170-kamod-blackpill-411-plytka-ewaluacyjna-5906623495580.html)** opartej na mikrokontrolerze **STM32F411CEU6**.

---

## Podgląd

| Render 3D (Top) | Render 3D (Bottom) |
| :---: | :---: |
| ![PCB Top](images/pcb_top.png) | ![PCB Bottom](images/pcb_bottom.png) |

---

## Arkusze

| | |
| :---: | :---: |
| ![PCB Top](images/2.png) | ![PCB Top](images/3.png) |
| ![PCB Top](images/4.png) | ![PCB Top](images/5.png) |
| ![PCB Top](images/6.png) | ![PCB Top](images/7.png) |

---

## Architektura i specyfikacja sprzętowa

Projekt został podzielony na **6 arkuszy hierarchicznych**:

1. **`blackpill.kicad_sch` (arkusz główny)**
   - Mikrokontroler **STM32F411CEU6** (`U1`, obudowa UFQFPN-48)
   - Kondensatory odsprzęgające (`100 nF`) oraz filtracja zasilania analogowego `VDDA/VREF+` (`L1 = 1 µH`, `C11 = 100 nF`)
   - Złącze goldpin **Conn_01x40** (`J1` – 2×20 pin) oraz 4-pinowe złącze debugowania **SWD** (`J2`: `GND`, `SWDIO`, `SWCLK`, `+3V3`)
2. **`usb_interface.kicad_sch` (Interfejs USB-C)**
   - Złącze `USB_C` (`P1`) z rezystorami konfiguracji CC (`R3`, `R4 = 5.1 kΩ`)
   - Rezystory szeregowe `27 Ω` (`R1`, `R2`), kondensatory `47 pF` (`C2`, `C4`) oraz rezystor podciągający `R5 = 1.5 kΩ` na linii `D- i D+`
   - Zabezpieczenie ESD linii danych: układ **SRV05-4** (`U2`)
   - Dioda Schottky'ego **BAT60A** (`D1`) na linii zasilania `VUSB` / `VCC`
3. **`power_supply.kicad_sch` (Zasilanie)**
   - Stabilizator liniowy LDO **MIC5504-3.3YM5** (`U3`) z kondensatorami `10 µF` (`C3`, `C15`)
   - Podwójna dioda Schottky'ego **BAT54C** (`D2`) do obsługi linii zasilania bateryjnego `+BATT`
4. **`mcu_clock_speed.kicad_sch` (Taktowanie)**
   - Rezonator kwarcowy **25 MHz** (`Y2`, HSE) z kondensatorami obciążeniowymi `10 pF` (`C6`, `C7`) i rezystorem `1 MΩ` (`R6`)
   - Rezonator kwarcowy **32,768 kHz** (`Y1`, LSE/RTC) z kondensatorami obciążeniowymi `10 pF` (`C5`, `C8`)
5. **`additional_elements.kicad_sch` (Przyciski i diody)**
   - Przycisk resetu `SW1` (`RST`) z filtrem RC (`R7 = 10 kΩ`, `C9 = 100 nF`)
   - Przycisk `SW2` (`BOOT0`) z rezystorem podciągającym do masy (`R8 = 10 kΩ`) oraz rezystor `R9 = 10 kΩ` na linii `PB2/BOOT1`
   - Przycisk użytkownika `SW3` (`KEY`) na pinie `PA0` (`R10 = 1 kΩ`)
   - Dioda zasilania `D4` (`PWR`, `R12 = 1 kΩ`) oraz dioda użytkownika `D3` (`LED`) na pinie `PC13` (`R11 = 1 kΩ`)
6. **`external_memory.kicad_sch` (Pamięć zewnętrzna)**
   - Pamięć Flash SPI **W25Q128JVS** (`U4`) podłączona do pinów `PA4` (`CS`), `PA5` (`CLK`), `PA6` (`DO`), `PA7` (`DI`)

---

## Struktura repozytorium

```text
├── images/  
│   ├── pcb_top.png
│   ├── pcb_bottom.png
│   └── ...
├── blackpill/
│   ├── additional_elements.kicad_sch
│   ├── blackpill.kicad_pcb
│   ├── blackpill.kicad_prl
│   ├── blackpill.kicad_pro
│   ├── blackpill.kicad_sch
│   ├── external_memory.kicad_sch
│   ├── mcu_clock_speed.kicad_sch
│   ├── power_supply.kicad_sch
│   └── usb_interface.kicad_sch
└── README.md
```