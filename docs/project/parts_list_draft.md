# Draft parts list (step A3)

Drafted 2026-12-03 from `docs/design/electrical_recommendations.md`, section 9 of `docs/planning/navigation/navigation-brainstorm-2026-11-04.md`, and `CAD/Drill System V2/BOM.txt`. **Nothing here is verified.** Links are search results on Canadian sites (Amazon.ca, Digi-Key.ca, RobotShop.ca), not specific listings, so compare options and check specs, stock and shipping before buying. McMaster-Carr and Ruland ship to Canada, but confirm duties and shipping at checkout. Part numbers are examples from memory, so check stock, ratings and datasheets before ordering.

Parts are grouped by type. The **Buy** column says when:

- **Now:** needed to start bench testing and crest sensing.
- **Later:** needed once the bench works (drive, power, E-stop, drill, operator controls).
- **After decision:** blocked on an open choice (battery, drive motor, plate and screw mechanisms, sensor types).

## Computing and controllers

| Buy | Qty | Item | Purpose and notes | Link |
|---|---|---|---|---|
| Now | 1 | Raspberry Pi 5 (8 GB) + official 27 W 5 V / 5 A supply | Supervisor, camera, operator page. Skip if you already own one | [Amazon.ca](https://www.amazon.ca/s?k=Raspberry+Pi+5+8GB) / [Digi-Key.ca](https://www.digikey.ca/en/products/result?keywords=Raspberry+Pi+5+8GB) / [RobotShop.ca](https://ca.robotshop.com/search?q=Raspberry+Pi+5+8GB) |
| Now | 1 | Active cooler for Pi 5, microSD or NVMe SSD + HAT | Cooling, boot media | [Amazon.ca](https://www.amazon.ca/s?k=Raspberry+Pi+5+active+cooler) / [Digi-Key.ca](https://www.digikey.ca/en/products/result?keywords=Raspberry+Pi+5+active+cooler) / [RobotShop.ca](https://ca.robotshop.com/search?q=Raspberry+Pi+5+active+cooler) |
| Now | 3 (+1 spare) | ESP32-S3 dev board (with native USB) | Three nodes: Locomotion, Plate and Screw, Fastening. Node split chosen 2026-12-03. Bench work runs on one board at first. Link between nodes (CAN likely) still undecided. The firmware targets plain ESP32 (`esp32dev`), so the S3 needs a new PlatformIO env. Buy a plain ESP32 DevKit too if you want to run the current firmware unchanged | [Amazon.ca](https://www.amazon.ca/s?k=ESP32-S3-DevKitC-1) / [Digi-Key.ca](https://www.digikey.ca/en/products/result?keywords=ESP32-S3-DevKitC-1) / [RobotShop.ca](https://ca.robotshop.com/search?q=ESP32-S3-DevKitC-1) |
| Now | 1 | USB isolator (ADuM3160 type) | Keeps drill and motor noise off the Pi. About $15. One is enough if a gateway ESP32 carries the other two over CAN. Direct USB to all three nodes would need three, plus a powered hub | [Amazon.ca](https://www.amazon.ca/s?k=ADUM3160+USB+isolator) / [Digi-Key.ca](https://www.digikey.ca/en/products/result?keywords=ADUM3160+USB+isolator) / [RobotShop.ca](https://ca.robotshop.com/search?q=ADUM3160+USB+isolator) |

## Camera and vision

| Buy | Qty | Item | Purpose and notes | Link |
|---|---|---|---|---|
| Now | 1 | Raspberry Pi Camera Module 3 (standard, 12 MP Sony IMX708, 75 degrees) | Vision. Chosen camera. Lock focus manually at the fixed mounting distance. Rolling shutter, so capture while stopped. Check for blur with the drill running | [Amazon.ca](https://www.amazon.ca/s?k=Raspberry+Pi+Camera+Module+3) / [Digi-Key.ca](https://www.digikey.ca/en/products/result?keywords=Raspberry+Pi+Camera+Module+3) / [RobotShop.ca](https://ca.robotshop.com/search?q=Raspberry+Pi+Camera+Module+3) |
| Now | 1 | Pi 5 camera cable (22-pin to 15-pin) | Connects the camera to the Pi 5. The Pi 5 has smaller camera connectors. Check the listing, as the cable in the camera box may not fit | [Amazon.ca](https://www.amazon.ca/s?k=Raspberry+Pi+5+camera+cable+22-pin+to+15-pin) / [RobotShop.ca](https://ca.robotshop.com/search?q=Raspberry+Pi+5+camera+cable+22-pin+to+15-pin) |
| Now | 1 | LED ring light | Lighting inside the camera enclosure. Keeps the lighting steady in sun and shade | [Amazon.ca](https://www.amazon.ca/s?k=LED+ring+light+5V) |

## Sensors

| Buy | Qty | Item | Purpose and notes | Link |
|---|---|---|---|---|
| Now | 1 | LDC1612 breakout with coil (e.g. Seeed Grove) | Crest sensing, top pick. Try a second coil size if the board allows | [Amazon.ca](https://www.amazon.ca/s?k=Seeed+Grove+LDC1612+inductive+sensor) / [Digi-Key.ca](https://www.digikey.ca/en/products/result?keywords=Seeed+Grove+LDC1612+inductive+sensor) / [RobotShop.ca](https://ca.robotshop.com/search?q=Seeed+Grove+LDC1612+inductive+sensor) |
| Now | 1 | Magnetometer breakout (MMC5983MA or LIS3MDL) | Crest sensing, cheapest. Also a small magnet for bias tests | [Amazon.ca](https://www.amazon.ca/s?k=MMC5983MA+magnetometer+breakout) / [Digi-Key.ca](https://www.digikey.ca/en/products/result?keywords=MMC5983MA+magnetometer+breakout) / [RobotShop.ca](https://ca.robotshop.com/search?q=MMC5983MA+magnetometer+breakout) |
| Now | 1 | Analog inductive proximity sensor, M12 or M18, 0 to 10 V or 4 to 20 mA | Crest sensing, long-range baseline. Must be the analog type. Needs 12 to 24 V | [Amazon.ca](https://www.amazon.ca/s?k=M18+inductive+proximity+sensor+analog+0-10V) / [Digi-Key.ca](https://www.digikey.ca/en/products/result?keywords=M18+inductive+proximity+sensor+analog+0-10V) / [RobotShop.ca](https://ca.robotshop.com/search?q=M18+inductive+proximity+sensor+analog+0-10V) |
| Now | 1 | ADS1115 ADC board, or a voltage divider and 4 to 20 mA shunt resistor | Reads the analog proximity sensor at 3.3 V | [Amazon.ca](https://www.amazon.ca/s?k=ADS1115+ADC+breakout) / [Digi-Key.ca](https://www.digikey.ca/en/products/result?keywords=ADS1115+ADC+breakout) |
| After decision | 1 | Front sensor (obstacle or edge) | Front-of-robot detection. **DECIDE**: type undecided | [Amazon.ca](https://www.amazon.ca/s?k=ultrasonic+distance+sensor) / [Digi-Key.ca](https://www.digikey.ca/en/products/result?keywords=ultrasonic+distance+sensor) / [RobotShop.ca](https://ca.robotshop.com/search?q=ultrasonic+distance+sensor) |
| After decision | 2 | Supply sensors (plate, screw) | Detect an empty magazine. **DECIDE**: type | [Amazon.ca](https://www.amazon.ca/s?k=IR+break+beam+sensor) / [Digi-Key.ca](https://www.digikey.ca/en/products/result?keywords=IR+break+beam+sensor) / [RobotShop.ca](https://ca.robotshop.com/search?q=IR+break+beam+sensor) |
| After decision | 1 | Tripwire sensor | Plate tripwire. **DECIDE**: type | [Amazon.ca](https://www.amazon.ca/s?k=limit+switch+roller+lever) / [Digi-Key.ca](https://www.digikey.ca/en/products/result?keywords=limit+switch+roller+lever) |
| Later | 1 | Retract limit switch | Fastening never replies until it closes | [Amazon.ca](https://www.amazon.ca/s?k=limit+switch+micro) / [Digi-Key.ca](https://www.digikey.ca/en/products/result?keywords=limit+switch+micro) |
| Later | 1 | INA226 or ACS current sensor, **or** inline torque sensor with HX711 | Torque reading. The 10 s torque limit needs a real torque signal | [Amazon.ca](https://www.amazon.ca/s?k=INA226+current+sensor) / [Digi-Key.ca](https://www.digikey.ca/en/products/result?keywords=INA226+current+sensor) / [RobotShop.ca](https://ca.robotshop.com/search?q=INA226+current+sensor) |

## Motors, drivers and actuators

| Buy | Qty | Item | Purpose and notes | Link |
|---|---|---|---|---|
| After decision | 2 | Brushed DC gear motor with quadrature encoder | Drive wheels. **DECIDE**: size and voltage depend on robot mass and roof slope | [Amazon.ca](https://www.amazon.ca/s?k=24V+DC+gear+motor+with+encoder) / [Digi-Key.ca](https://www.digikey.ca/en/products/result?keywords=24V+DC+gear+motor+with+encoder) / [RobotShop.ca](https://ca.robotshop.com/search?q=24V+DC+gear+motor+with+encoder) |
| Later | 2 | H-bridge motor driver (BTS7960 or Cytron MD-class) | Motor control. Enable pins gated by the E-stop | [Amazon.ca](https://www.amazon.ca/s?k=BTS7960+motor+driver) / [Digi-Key.ca](https://www.digikey.ca/en/products/result?keywords=BTS7960+motor+driver) / [RobotShop.ca](https://ca.robotshop.com/search?q=BTS7960+motor+driver) |
| After decision | 3+ | Solenoids or small linear actuators (plate feed, push, release) | Plate handling. **DECIDE**: depends on the mechanism | [Amazon.ca](https://www.amazon.ca/s?k=24V+push+pull+solenoid) / [Digi-Key.ca](https://www.digikey.ca/en/products/result?keywords=24V+push+pull+solenoid) / [RobotShop.ca](https://ca.robotshop.com/search?q=24V+push+pull+solenoid) |
| After decision | 1+ | Solenoid or actuator (screw load) | Screw handling. **DECIDE** | [Amazon.ca](https://www.amazon.ca/s?k=24V+solenoid) / [Digi-Key.ca](https://www.digikey.ca/en/products/result?keywords=24V+solenoid) / [RobotShop.ca](https://ca.robotshop.com/search?q=24V+solenoid) |
| Later | 4+ | MOSFET or relay driver channels | Switch the above. Flyback diode on every coil | [Amazon.ca](https://www.amazon.ca/s?k=MOSFET+driver+module) / [Digi-Key.ca](https://www.digikey.ca/en/products/result?keywords=MOSFET+driver+module) |
| Later | 1 | Commercial drill/driver | Fastening | [Amazon.ca](https://www.amazon.ca/s?k=cordless+drill+driver) |
| Later | 1 | Motor driver or relay for the drill | Drill control | [Amazon.ca](https://www.amazon.ca/s?k=drill+motor+speed+controller+relay) |
| Later | 1 | Ruland MCLX-8-6-F rigid coupling, 8 mm x 6 mm bore, OD 24 mm, L 35 mm | Drill shaft coupling. From `CAD/Drill System V2/BOM.txt`. This is the only item in that BOM | [Ruland page](https://www.ruland.com/MCLX-8-6-F.html) |

## Power and E-stop

| Buy | Qty | Item | Purpose and notes | Link |
|---|---|---|---|---|
| After decision | 1 | 24 V battery | Power source. **DECIDE**: voltage and capacity | [Amazon.ca](https://www.amazon.ca/s?k=24V+LiFePO4+battery) / [RobotShop.ca](https://ca.robotshop.com/search?q=24V+LiFePO4+battery) |
| Later | 2 | Fuses or breakers with holders (main, logic) | Protection. Size to the motor stall current | [Amazon.ca](https://www.amazon.ca/s?k=fuse+holder+breaker+24V+DC) / [Digi-Key.ca](https://www.digikey.ca/en/products/result?keywords=fuse+holder+breaker+24V+DC) |
| Later | 1 | NC mushroom E-stop button with a second contact | Hardware E-stop plus ESP32 status input | [Amazon.ca](https://www.amazon.ca/s?k=emergency+stop+button+NC+22mm) / [Digi-Key.ca](https://www.digikey.ca/en/products/result?keywords=emergency+stop+button+NC+22mm) |
| Later | 1 | Contactor or safety relay with 24 V coil | Cuts the motor rail. Contactor is fine for the capstone prototype. Confirm with your supervisor (decision 6) | [Amazon.ca](https://www.amazon.ca/s?k=24V+DC+contactor) / [Digi-Key.ca](https://www.digikey.ca/en/products/result?keywords=24V+DC+contactor) |
| Later | 1 | DC-DC 24 V to 5 V / 5 A | Powers the Pi. A weak buck is the usual cause of Pi 5 brownouts | [Amazon.ca](https://www.amazon.ca/s?k=24V+to+5V+5A+buck+converter) / [Digi-Key.ca](https://www.digikey.ca/en/products/result?keywords=24V+to+5V+5A+buck+converter) |
| Later | 1 | DC-DC 24 V to 5 V (or 3.3 V) | Powers the ESP32 and sensors | [Amazon.ca](https://www.amazon.ca/s?k=24V+to+5V+buck+converter) / [Digi-Key.ca](https://www.digikey.ca/en/products/result?keywords=24V+to+5V+buck+converter) |
| Later | 1 | Small UPS HAT or supercapacitor on the logic rail | Clean shutdown after power loss. Optional, see question 7 in `next_steps.md` | [Amazon.ca](https://www.amazon.ca/s?k=Raspberry+Pi+5+UPS+HAT) / [Digi-Key.ca](https://www.digikey.ca/en/products/result?keywords=Raspberry+Pi+5+UPS+HAT) / [RobotShop.ca](https://ca.robotshop.com/search?q=Raspberry+Pi+5+UPS+HAT) |
| Later | several | Flyback diodes or TVS diodes | Every inductive load | [Amazon.ca](https://www.amazon.ca/s?k=1N4007+diode+TVS+diode+assortment) / [Digi-Key.ca](https://www.digikey.ca/en/products/result?keywords=1N4007+diode+TVS+diode+assortment) |

## Operator interface and indicators

| Buy | Qty | Item | Purpose and notes | Link |
|---|---|---|---|---|
| Later | 1 | 24 V stack light (red, amber, green) | Operator status | [Amazon.ca](https://www.amazon.ca/s?k=24V+LED+stack+light+3+color) / [Digi-Key.ca](https://www.digikey.ca/en/products/result?keywords=24V+LED+stack+light+3+color) |
| Later | 3 | Opto-isolated relay or MOSFET channels | Drive the stack light. Pins `PIN_LIGHT_*` in `config.h` | [Amazon.ca](https://www.amazon.ca/s?k=opto+isolated+relay+module) / [Digi-Key.ca](https://www.digikey.ca/en/products/result?keywords=opto+isolated+relay+module) |
| Later | 2 | Momentary buttons (START, RESOLVED) | Backup operator controls. Needs a small firmware addition | [Amazon.ca](https://www.amazon.ca/s?k=momentary+push+button+22mm) / [Digi-Key.ca](https://www.digikey.ca/en/products/result?keywords=momentary+push+button+22mm) |
| Later | 1 | Tablet | Operator screen | [Amazon.ca](https://www.amazon.ca/s?k=Android+tablet) |

## Wiring and bench supplies

| Buy | Qty | Item | Purpose and notes | Link |
|---|---|---|---|---|
| Now | 1 | Breadboard, jumper wires, USB cables | Bench wiring | [Amazon.ca](https://www.amazon.ca/s?k=breadboard+jumper+wire+kit) / [Digi-Key.ca](https://www.digikey.ca/en/products/result?keywords=breadboard+jumper+wire+kit) |
| Later | 1 | Star ground bus bar, terminal blocks, wire, ferrites | Wiring | [Amazon.ca](https://www.amazon.ca/s?k=bus+bar+terminal+block+ferrite+bead) / [Digi-Key.ca](https://www.digikey.ca/en/products/result?keywords=bus+bar+terminal+block+ferrite+bead) |
| Later | 2 | Shielded twisted-pair cable | Encoders. Shield grounded at one end | [Amazon.ca](https://www.amazon.ca/s?k=shielded+twisted+pair+cable+4+conductor) / [Digi-Key.ca](https://www.digikey.ca/en/products/result?keywords=shielded+twisted+pair+cable+4+conductor) |

## Test rig for crest sensing

| Buy | Qty | Item | Purpose and notes | Link |
|---|---|---|---|---|
| Now | 1 set | M3 shims or spacers, several thicknesses | Sets sensor standoff | [Amazon.ca](https://www.amazon.ca/s?k=M3+shim+washer+assortment) |
| Now | 1 | Dial indicator or ruler with 0.5 mm marks, plus a linear rail or guide | Sensor position during the sweep. Rig must be accurate to better than 0.5 mm | [Amazon.ca](https://www.amazon.ca/s?k=dial+indicator+0.01mm) |
| Now | 1 | Piece of real corrugated deck with densdeck on top, 3 or more flutes wide, about 300 mm long | Test target. Measure pitch, crest width, depth first | [Amazon.ca](https://www.amazon.ca/s?k=Piece+of+real+corrugated+deck+with+densdeck+on+top) |
| Now | 1 | Bench power supply or 24 V source | Powers the proximity sensor | [Amazon.ca](https://www.amazon.ca/s?k=bench+power+supply+24V) |

## Mechanical parts not yet listed

`CAD/Screw Cartridge V2/` contains many purchased parts (steel ball bearing, flexible shaft coupling, spider, set-screw hub, two-piece shaft collar, stepper motor, a Destaco 323-R rivet tool). Their McMaster-Carr numbers are in the SolidWorks file names: [5972K82](https://www.mcmaster.com/5972K82/), [6133N115](https://www.mcmaster.com/6133N115/), [6408K84](https://www.mcmaster.com/6408K84/), [6413K115](https://www.mcmaster.com/6413K115/), [9731N36](https://www.mcmaster.com/9731N36/). I haven't extracted quantities. Open `ROBOTRAC_Complete_Assembly.SLDASM` and export a BOM from SolidWorks for the real list.

## Gaps and risks

- No battery, drive motor, plate/screw mechanism or sensor choices exist yet. Every row marked After decision is blocked on them.
- The pin map in `config.h` is still open, and about 30 I/O are needed across three ESP32 nodes (`docs/design/pin_map.md`). Add an MCP23017 expander if a board runs short.
- The Drill System V2 BOM holds one part only, so the drill electrical side is entirely unspecified.
- Bring-up order when the time comes: drive first, then the E-stop (test it before any motor runs on the real rail), then plate and screw, and the drill last.
