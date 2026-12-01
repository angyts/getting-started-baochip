# Buses, electricity and PCB design

These expanded study notes use illustrative examples, not verified Baochip driver APIs. See the [course index](README.md) and official references.

## 13. Internal buses
AXI supports high-performance transactions, AHB is a general-purpose interconnect and APB is commonly used for simpler registers. Bridges translate protocols. SVD is machine-readable register documentation; UTRA is used in Xous for named register access. Some third-party interconnect IP is not published.

Clock domains operate at different rates. Dividers reduce clock frequency; gating reduces switching activity. Synchronizers and asynchronous FIFOs handle crossings. A register can be correctly addressed while its peripheral is disabled or held in reset.

## 14. Electrical signals
HIGH and LOW are voltage ranges relative to ground. A floating input has no defined level. A pull-up establishes HIGH weakly; a pull-down establishes LOW. Push-pull drives both states; open-drain pulls LOW or releases.

```text
3.3 V (example)
   |
  4.7k
   |
   +----- SDA ----- device A
   |
   +--------------- device B
```

I2C devices share SDA/SCL, using pull-ups and distinct addresses. DRV2605L uses 7-bit address 0x5A; the write address byte is 0xB4. Do not shift twice if the API expects seven bits. ACK means a byte was acknowledged, not that the motor works. SPI typically uses SCLK, MOSI, MISO and CS; CPOL and CPHA define clock idle and sampling edge.

Two 4.7k pull-ups in parallel yield 2.35k. Excessively weak pull-ups rise slowly; excessively strong ones demand more sink current. Check breakout boards before adding resistors.

## 15. Power
Voltage is potential difference, current is charge flow, resistance opposes current. V=IR; P=VI. A 5 V supply rated 3 A does not force 3 A into a normal load. Voltage compatibility and available current both matter.

An LDO dropping 5 V to 3.3 V at 300 mA dissipates about 0.51 W. A buck converter uses switching and an inductor to reduce losses. A decoupling capacitor buffers short current transients: ideal droop = I*t/C. For 100 mA over 1 ms, 100 uF alone would drop 1 V. Capacitors cannot replace an undersized regulator.

A hypothetical base load of 100 mA plus motor 120, display 30 and audio 200 peaks at 450 mA simultaneously or 300 mA sequentially. These are not measured BaoBAB values. Confirm regulator ratings, startup surges, thermal limits and USB current entitlement.

Safe measurement: disconnect power before rewiring or continuity testing. Use DC voltage mode across verified supply and ground. Never connect a meter in current mode across a rail. A multimeter may miss short brownouts.

## 16. PCB design
Schematic = connectivity; footprint = physical pads; net = connected points; trace = copper connection; via = plated connection between layers. Ground planes provide return paths. Two unrelated traces can cross on separate insulated layers.

```mermaid
flowchart LR
 Schematic --> ERC --> Footprints --> Layout --> DRC --> Gerbers --> Fabrication --> Bringup
```

KiCad ERC/DRC are like linters: they cannot prove electrical correctness. Verify exact part dimensions, pin numbering, voltage and orientation. A carrier PCB retaining removable Dabao and tested modules is a lower-risk first design than integrating bare silicon. Start with a joystick breakout; 0805 passives are generally easier to hand solder than 0402.

Gerbers describe artwork, drill files holes, BOM components, placement files assembly coordinates. Inspect the 3D view and manufacturing outputs. Test bare board continuity, power rails, boot, then one peripheral at a time.

### Review answers
- A disabled clock or wrong pin mux can make correct register access ineffective.
- A pull-up brings released SDA high.
- Current capacity is not forced current.
- Vias allow routing across layers without joining unrelated nets.
