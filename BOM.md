# Weather station — bill of materials

**All monetary columns and totals are in USD.** Updated 24 December 2026.

[Download the CSV](BOM.csv) · [Project overview](README.md)

## Budget summary

| Category | Line-item subtotal (USD) |
| :--- | ---: |
| Station hardware | $299.02 |
| ESP32 | $5.77 |
| BME280 | $9.48 |
| Wind direction AS5600 | $2.25 |
| Rain gauge | $0.5600 |
| Solar 21700 | $7.53 |
| Bare PCB fabrication | $20.40 |
| Minimum-order allowance | $0.0968 |
| **Item and bare-board subtotal** | **$345.10** |
| Previously cart-quoted shipping — three separate retailers | $28.61 |
| **Known items + those three shipping quotes** | **$373.71** |

> This is a reference budget, not the final checkout or assembled-PCB invoice. Remaining shipping, assembly, applicable taxes and other supplier minimums are not included. Blank shipping fields mean unquoted, not free. Alternatives below are not added to the main subtotal.

## Pricing basis

- EUR-labelled source prices were converted using **1 EUR = 1.0695 USD**, the [ECB reference rate for 24 December 2026](https://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/index.es.html). Card-provider exchange rates may differ.
- Existing priced components and retail items retain their source BOM/workbook prices, with their historical status stated in the CSV. This update does not claim that every existing price is a fresh retail quote.
- The four previously unpriced solar terminals use [KANGNEX WJ301V-5.0-02P-12-00A, LCSC C8475](https://www.lcsc.com/product-detail/C8475.html): **$0.0968 each at 5+**, verified in USD on 24 December. Four are required; the extra connector allowance brings the shared purchase to five pieces (**$0.4840** before shipping/tax). Verify the selected footprint before ordering.
- The malformed CN5 row contained **4.815**, matching the page’s stock count of **4,815**. It has been repaired and priced consistently with CN6–CN8.
- Five bare PCB batches contain five boards each. Only one populated unit of each design is represented by the component quantities. The other four boards per design remain unpopulated unless more parts and assembly are ordered.
- PCB fabrication prices are the 9–10 December reference quotes/estimates, excluding mounting. The BME280 estimate uses the older Gerber dimensions and needs updating for later outline/mounting-hole changes.
- The previously selected battery holder has been restored from the earlier project BOM. Its historical price is included; its current page could not be verified.

## Itemised bill of materials

### Station hardware

| Product / part | References | Qty | Unit USD | Total USD | Source |
| :--- | :--- | ---: | ---: | ---: | :--- |
| Neodymium magnet | — | 1 | $12.18 | $12.18 | [Amazon](https://www.amazon.es/dp/B06X977K8L) |
| Hall Effect Sensor | — | 1 | $9.76 | $9.76 | [Amazon](https://www.amazon.com/dp/B0CLD2WLBJ) |
| Small water resistent self-taping screws | — | 1 | $16.67 | $16.67 | [Amazon](https://www.amazon.com/dp/B092LP684Q) |
| Normal water resistant screws | — | 1 | $17.10 | $17.10 | [Amazon](https://www.amazon.es/dp/B0CJVBZKB4) |
| PETG Basic filament | — | 2 | $17.10 | $34.20 | [Bambu Lab](https://eu.store.bambulab.com/products/petg-basic) |
| Nitecore NL2150 21700 Lithium Battery, 5000 mAh | — | 1 | $23.52 | $23.52 | [Knives and tools](https://www.knivesandtools.es/es/pt/-nitecore-nl2150-21700-pila-de-iones-de-litio-5000-mah.htm) |
| Male to Female Jumper wires | — | 3 | $8.12 | $24.35 | [Amazon](https://www.amazon.es/dp/B01GI3X22K) |
| Male to Male Jumper wires | — | 3 | $8.43 | $25.28 | [Amazon](https://www.amazon.es/dp/B078RKZ745) |
| Female to Female Jumper wires | — | 3 | $21.38 | $64.14 | [Amazon](https://www.amazon.es/dp/B09GJQ1SBP) |
| Waveshare 16158 Solar panel (6V 5W) | — | 1 | $15.94 | $15.94 | [Welectron](https://www.welectron.com/Waveshare-16158-Solar-Panel-6V-5W) |
| DELOC adapter DC 1,35 * 3 mm Buchse -- Terminal Block 2 pin | — | 1 | $3.74 | $3.74 | [Delock](https://www.berrybase.de/delock-adapter-dc-1-35-x-3-5-mm-buchse-terminalblock-2-pin) |
| Washers | — | 1 | $9.88 | $9.88 | [Amazon](https://www.amazon.com/dp/B0FDJZXGL8) |
| Bearings | — | 1 | $9.88 | $9.88 | [Amazon](https://www.amazon.com/dp/B0815B5D5W) |
| Nuts | — | 1 | $7.48 | $7.48 | [Amazon](https://www.amazon.es/dp/B0F333GFD5) |
| Bearing | — | 1 | $3.19 | $3.19 | [Adajusa](https://adajusa.es/es/rodamientos-rigidos-a-bolas/5190-rodamiento-625-zz-fag-5x16x5mm-8435532851905.html) |
| Smaller neomydium magnets | — | 1 | $7.26 | $7.26 | [Amazon](https://www.amazon.es/dp/B0HCZ2X3XY) |
| Adjustable battery holder / test stand - separate power and measurement wires | Battery stand 4 wires | 1 | $14.44 | $14.44 | [Parts4Laptops](https://parts4laptops.eu/en/materials-and-consumables/3331-test-stand-for-rechargeable-batteries-with-separate-power-and-measurement-wires.html) |

### ESP32

| Product / part | References | Qty | Unit USD | Total USD | Source |
| :--- | :--- | ---: | ---: | ---: | :--- |
| 0805B104J500NT (100nF) | C1,C6,C7,C8 / C29926 | 4 | $0.0120 | $0.0480 | [JLCPCB assembly / LCSC reference](https://www.lcsc.com/product-detail/C29926.html) |
| CGA0805X5R106M160MT (10uF) | C2,C9 / C46614464 | 2 | $0.0370 | $0.0740 | [JLCPCB assembly / LCSC reference](https://www.lcsc.com/product-detail/C46614464.html) |
| 0805B105K250NT (1uF) | C3,C4,C5 / C89190 | 3 | $0.0170 | $0.0510 | [JLCPCB assembly / LCSC reference](https://www.lcsc.com/product-detail/C89190.html) |
| TF-01A (TF-01A) | CARD1 / C91145 | 1 | $0.1940 | $0.1940 | [JLCPCB assembly / LCSC reference](https://www.lcsc.com/product-detail/C91145.html) |
| SS14-E3/5AT (SS14-E3/5AT) | D1,D2 / C511349 | 2 | $0.1450 | $0.2900 | [JLCPCB assembly / LCSC reference](https://www.lcsc.com/product-detail/C511349.html) |
| B-2100S04P-A110 (BME 280) | H1 / C124378 | 1 | $0.0530 | $0.0530 | [JLCPCB assembly / LCSC reference](https://www.lcsc.com/product-detail/C124378.html) |
| B-2100S04P-A110 (wind direction) | H2 / C124378 | 1 | $0.0530 | $0.0530 | [JLCPCB assembly / LCSC reference](https://www.lcsc.com/product-detail/C124378.html) |
| B-2100S02P-A110 (rain) | H3 / C124375 | 1 | $0.0280 | $0.0280 | [JLCPCB assembly / LCSC reference](https://www.lcsc.com/product-detail/C124375.html) |
| B-2100S02P-A110 (wind speed) | H4 / C124375 | 1 | $0.0280 | $0.0280 | [JLCPCB assembly / LCSC reference](https://www.lcsc.com/product-detail/C124375.html) |
| B-2100S02P-A110 (Power_in) | H5 / C124375 | 1 | $0.0280 | $0.0280 | [JLCPCB assembly / LCSC reference](https://www.lcsc.com/product-detail/C124375.html) |
| RMC080510K1%N (10kΩ) | R1,R2,R7,R8,R11,R12,R13,R14,R15,R16 / C269742 | 10 | $0.0070 | $0.0700 | [JLCPCB assembly / LCSC reference](https://www.lcsc.com/product-detail/C269742.html) |
| RMC08055.1K1%N (5.1kΩ) | R3,R4 / C269748 | 2 | $0.0070 | $0.0140 | [JLCPCB assembly / LCSC reference](https://www.lcsc.com/product-detail/C269748.html) |
| AF0805FR-0722RL (22Ω) | R5,R6 / C2105132 | 2 | $0.0100 | $0.0200 | [JLCPCB assembly / LCSC reference](https://www.lcsc.com/product-detail/C2105132.html) |
| RC0805JR-7W1KL (1kΩ) | R9,R10 / C5445393 | 2 | $0.0070 | $0.0140 | [JLCPCB assembly / LCSC reference](https://www.lcsc.com/product-detail/C5445393.html) |
| TS-1088-AR02016 (reset) | SW1 / C720477 | 1 | $0.0520 | $0.0520 | [JLCPCB assembly / LCSC reference](https://www.lcsc.com/product-detail/C720477.html) |
| TS-1088-AR02016 (BOOT) | SW2 / C720477 | 1 | $0.0520 | $0.0520 | [JLCPCB assembly / LCSC reference](https://www.lcsc.com/product-detail/C720477.html) |
| ESP32-C6-WROOM-1-N8 (ESP32-C6-WROOM-1-N8) | U1 / C5366877 | 1 | $4.34 | $4.34 | [JLCPCB assembly / LCSC reference](https://www.lcsc.com/product-detail/C5366877.html) |
| AP2112K-3.3TRG1 (AP2112K-3.3TRG1) | U2 / C51118 | 1 | $0.1680 | $0.1680 | [JLCPCB assembly / LCSC reference](https://www.lcsc.com/product-detail/C51118.html) |
| TYPE-C-31-M-12 (TYPE-C-31-M-12) | USBC1 / C165948 | 1 | $0.1890 | $0.1890 | [JLCPCB assembly / LCSC reference](https://www.lcsc.com/product-detail/C165948.html) |

### BME280

| Product / part | References | Qty | Unit USD | Total USD | Source |
| :--- | :--- | ---: | ---: | ---: | :--- |
| 0805B104J500NT (100nF) | C1,C2 / C29926 | 2 | $0.0120 | $0.0240 | [JLCPCB assembly / LCSC reference](https://www.lcsc.com/product-detail/C29926.html) |
| B-2100S04P-A110 (Header-Male-2.54_1x4) | H1 / C124378 | 1 | $0.0530 | $0.0530 | [JLCPCB assembly / LCSC reference](https://www.lcsc.com/product-detail/C124378.html) |
| 0805W8F4701T5E (4.7kΩ) | R1,R2 / C17673 | 2 | $0.0040 | $0.0080 | [JLCPCB assembly / LCSC reference](https://www.lcsc.com/product-detail/C17673.html) |
| BME280 (BME280) | U1 / C92489 | 1 | $9.40 | $9.40 | [JLCPCB assembly / LCSC reference](https://www.lcsc.com/product-detail/C92489.html) |

### Wind direction AS5600

| Product / part | References | Qty | Unit USD | Total USD | Source |
| :--- | :--- | ---: | ---: | ---: | :--- |
| 0805B104J500NT (100nF) | C1 / C29926 | 1 | $0.0120 | $0.0120 | [JLCPCB assembly / LCSC reference](https://www.lcsc.com/product-detail/C29926.html) |
| B-2100S04P-A110 (Header-Male-2.54_1x4) | H1 / C124378 | 1 | $0.0510 | $0.0510 | [JLCPCB assembly / LCSC reference](https://www.lcsc.com/product-detail/C124378.html) |
| 0805W8F4701T5E (4.7kΩ) | R1,R2 / C17673 | 2 | $0.0020 | $0.0040 | [JLCPCB assembly / LCSC reference](https://www.lcsc.com/product-detail/C17673.html) |
| AS5600-ASOM (AS5600-ASOM) | U1 / C79815 | 1 | $2.18 | $2.18 | [JLCPCB assembly / LCSC reference](https://www.lcsc.com/product-detail/C79815.html) |

### Rain gauge

| Product / part | References | Qty | Unit USD | Total USD | Source |
| :--- | :--- | ---: | ---: | ---: | :--- |
| 0805B104J500NT (100nF) | C1 / C29926 | 1 | $0.0120 | $0.0120 | [JLCPCB assembly / LCSC reference](https://www.lcsc.com/product-detail/C29926.html) |
| XY-2.54-1*3PZ (XY-2.54-1*3PZ) | H1 / C54110157 | 1 | $0.0250 | $0.0250 | [JLCPCB assembly / LCSC reference](https://www.lcsc.com/product-detail/C54110157.html) |
| SR0805FR-0710KL (10kΩ) | R1 / C873742 | 1 | $0.0080 | $0.0080 | [JLCPCB assembly / LCSC reference](https://www.lcsc.com/product-detail/C873742.html) |
| drv5033AJQDBZR (DRV5033AJQDBZR) | U1 / C85151 | 1 | $0.5150 | $0.5150 | [JLCPCB assembly / LCSC reference](https://www.lcsc.com/product-detail/C85151.html) |

### Solar 21700

| Product / part | References | Qty | Unit USD | Total USD | Source |
| :--- | :--- | ---: | ---: | ---: | :--- |
| C1206C475K3RACTU (4.7uF) | C1,C2,C5,C6 / C2167428 | 4 | $0.1950 | $0.7800 | [JLCPCB assembly / LCSC reference](https://www.lcsc.com/product-detail/C2167428.html) |
| GRM32ER61C106KA12L (10uF) | C17,C18,C19 / C184907 | 3 | $0.1670 | $0.5010 | [JLCPCB assembly / LCSC reference](https://www.lcsc.com/product-detail/C184907.html) |
| WJ301V-5.0-02P-12-00A (Bat temp) | CN5 / C8475 | 1 | $0.0968 | $0.0968 | [LCSC](https://www.lcsc.com/product-detail/C8475.html) |
| WJ301V-5.0-02P-12-00A (Bat_1s) | CN6 / C8475 | 1 | $0.0968 | $0.0968 | [LCSC](https://www.lcsc.com/product-detail/C8475.html) |
| WJ301V-5.0-02P-12-00A (Solar in) | CN7 / C8475 | 1 | $0.0968 | $0.0968 | [LCSC](https://www.lcsc.com/product-detail/C8475.html) |
| WJ301V-5.0-02P-12-00A (5V_OUT) | CN8 / C8475 | 1 | $0.0968 | $0.0968 | [LCSC](https://www.lcsc.com/product-detail/C8475.html) |
| XAL4020-102MEC (1uH) | L3 / C4555951 | 1 | $3.94 | $3.94 | [JLCPCB assembly / LCSC reference](https://www.lcsc.com/product-detail/C4555951.html) |
| FCR0805F18K (18kΩ) | R9 / C5913186 | 1 | $0.0060 | $0.0060 | [JLCPCB assembly / LCSC reference](https://www.lcsc.com/product-detail/C5913186.html) |
| 0805 ±1% 1K (1kΩ) | R10 / C2889437 | 1 | $0.0020 | $0.0020 | [JLCPCB assembly / LCSC reference](https://www.lcsc.com/product-detail/C2889437.html) |
| AC0805FR-07732KL (732kΩ) | R11 / C228986 | 1 | $0.0040 | $0.0040 | [JLCPCB assembly / LCSC reference](https://www.lcsc.com/product-detail/C228986.html) |
| AC0805FR-07100KL (100kΩ) | R12 / C144587 | 1 | $0.0090 | $0.0090 | [JLCPCB assembly / LCSC reference](https://www.lcsc.com/product-detail/C144587.html) |
| BQ25185DLHR (BQ25185DLHR) | U3 / C19725033 | 1 | $1.66 | $1.66 | [JLCPCB assembly / LCSC reference](https://www.lcsc.com/product-detail/C19725033.html) |
| TPS61023DRLR (TPS61023DRLR) | U4 / C919459 | 1 | $0.2360 | $0.2360 | [JLCPCB assembly / LCSC reference](https://www.lcsc.com/product-detail/C919459.html) |

### Bare PCB fabrication

| Product / part | References | Qty | Unit USD | Total USD | Source |
| :--- | :--- | ---: | ---: | ---: | :--- |
| ESP32 PCB - bare fabrication batch (5 boards) | 5 boards; 80 x 60.07 mm | 1 | $4.00 | $4.00 | [JLCPCB](https://cart.jlcpcb.com/quote) |
| BME280 PCB - bare fabrication batch (5 boards) | 5 boards; 25.131 x 15.875 mm | 1 | $4.10 | $4.10 | [JLCPCB](https://cart.jlcpcb.com/quote) |
| Wind direction AS5600 PCB - bare fabrication batch (5 boards) | 5 boards; 18.999 x 16.764 mm | 1 | $4.10 | $4.10 | [JLCPCB](https://cart.jlcpcb.com/quote) |
| Rain gauge PCB - bare fabrication batch (5 boards) | 5 boards; 21.59 x 14.351 mm | 1 | $4.20 | $4.20 | [JLCPCB](https://cart.jlcpcb.com/quote) |
| Solar 21700 PCB - bare fabrication batch (5 boards) | 5 boards; 46.355 x 33.274 mm | 1 | $4.00 | $4.00 | [JLCPCB](https://cart.jlcpcb.com/quote) |

### Minimum-order allowance

| Product / part | References | Qty | Unit USD | Total USD | Source |
| :--- | :--- | ---: | ---: | ---: | :--- |
| Spare WJ301V connector to meet shared minimum order | C8475 / spare | 1 | $0.0968 | $0.0968 | [LCSC](https://www.lcsc.com/product-detail/C8475.html) |

## Shipping recorded so far

| Shipment | Cart-quoted shipping USD | Scope |
| :--- | ---: | :--- |
| NITECORE | $7.43 | Spain cart, one battery; full-address checkout pending; checked 9 December 2026 |
| SOLAR-PANEL | $10.59 | One panel, calculator destination 08860, UPS Standard; checked 9 December 2026 |
| ADAPTER | $10.59 | Spain cart, one adapter; postcode checkout pending; checked 9 December 2026 |

The earlier single-ESP32 DHL estimate was **$22.86**. It is not a verified combined-order or 08860 quote, so it is excluded from the subtotal. JLCPCB/LCSC shipping is shared across the order and must not be added again for every component.

## Spanish sourcing alternatives

| Original item | Candidate | Unit USD | Seller | Conditions |
| :--- | :--- | ---: | :--- | :--- |
| Hall Effect Sensor | [Rain gauge already includes DRV5033; avoid duplicate Hall module](https://electronperdido.com/shop/sensores/campo-magnetico/sensor-de-efecto-hall-campo-magnetico/) | $1.06 | Electronperdido (optional HY003/KY-003 only) | Listed in stock; shipping below $42.78 not confirmed. Price is an optional module, not an added cost. Not a verified drop-in replacement. Use the assembled rain PCB sensor; check actual module supply/output if needed elsewhere. |
| Small water resistent self-taping screws | [STANDERS stainless A4 screw assortment, 700 pcs](https://www.leroymerlin.es/productos/kit-de-700-tornillos-de-acero-inoxidable-82184644.html) | $21.70 | Leroy Merlin | Sold/shipped by Leroy Merlin; availability in most stores. 08860 delivery fee/date pending. Candidate, not exact replacement: 3–5 mm diameters, countersunk/Pozidriv. Confirm printed-hole diameter and required lengths before ordering. Original US kit is zinc-plated wood screws. |
| Washers | [304 stainless flat washers M3–M12, 225 pcs](https://www.leroymerlin.es/productos/225-arandelas-planas-surtidas-de-acero-inoxidable-304-arandelas-planas-m3-m12-para-sellado-de-tornillos-79026240.html) | $37.00 | Leroy Merlin marketplace — Jourachete | Listing advertises free shipping from 15 days; destination checkout not confirmed. Same material/size range as original 547-piece kit, different count. Longer than two weeks as advertised; do not treat as deadline-compliant. Required quantities/outer diameters still need checking. |
| Bearings | [625-2RS bearing, 5 x 16 x 5 mm](https://www.123rodamiento.es/rodamiento-cojinete/rodamiento-bola/una-hilera/625-2rs) | $2.04 | 123Rodamiento | Listing showed 50+ in stock; delivery charge calculated by cart. Exact nominal dimensions/seal type of original Amazon US 10-pack. $2.04 each for 1–4; $1.42 each for 10–24 (10 = $14.22), excluding shipping. Required count not confirmed. |

The separate Hall module is unnecessary for the rain gauge if its DRV5033 sensor PCB is assembled. It remains in the source list for traceability; omit that retail module at purchase if it duplicates the PCB sensor.

Every CSV data row has the same 21 columns. There are no blank item prices and no mixed-currency monetary columns.
