# ultramote

An open-hardware media centre remote: a thumb keyboard and air mouse on one
face, a learning IR remote on the other, Bluetooth HID to the host, 3D printed
case, USB-C for charging and configuration.

Built because the Rii mini i13 is the closest thing that exists and it is out
of production, has no F-keys, and cannot learn IR codes.

## Status

Nothing is built yet. The design is settled, the prototype is specified, and
the board layout has not been started.

| | |
|---|---|
| Design | settled, see `DESIGN.md` |
| Schematic specification | complete, see `hardware/SCHEMATIC.md` |
| KiCad files | **not started** |
| Firmware | scaffolding only, see `firmware/` |
| Case | rough draft, see `case/CASE.md` |
| Printer | guide written, machine untouched, see `case/PRINTING.md` |
| Prototype | specified and costed, see `PROTOTYPE.md` |

**Read `PROTOTYPE.md` first.** It is about sixty dollars of parts and it
answers the questions that would be most expensive to get wrong later. None of
the rest of this is worth starting until the prototype says Bluetooth and the
air mouse feel right on the actual target machine.

## What is in here

| File | What it is |
|---|---|
| `DESIGN.md` | every decision, why it was made, and what was rejected |
| `hardware/SCHEMATIC.md` | block-by-block schematic specification, every net and pin |
| `hardware/BOM.md` | parts, part numbers and where to buy them |
| `PROTOTYPE.md` | stage 1 build: what to order, what to test, what the answers mean |
| `firmware/` | ZMK configuration scaffolding and the IR driver outline |
| `case/CASE.md` | case shape, stack-up and the constraints CAD has to satisfy |
| `case/PRINTING.md` | the Ender-5 S1 from zero: firmware, calibration, TPU |
| `OPEN.md` | what is still unresolved, ranked by how expensive it is to defer |

## The short version of the design

```
nRF52840 (Raytac MDBT50Q, pre-certified module), ZMK on Zephyr
106 keys across two faces, split layout, metal dome switches
BLE HID keyboard + IMU air mouse to the host
IR transmit and learning, 8 modes, codes stored in a file on the USB volume
edge-lit translucent TPU keypads, 8 mode keys double as colour indicators
1800-2000 mAh LiPo, USB-C charge and config, 4 to 7 months per charge
60.3 x 165.1 x 15.9 mm maximum
```

## Licence

Open hardware with strong reciprocity. Build it, modify it, sell it; distribute
it and you publish what is needed to rebuild it.

| What | Licence |
|---|---|
| Hardware and case | CERN-OHL-S-2.0 |
| Firmware | MPL-2.0 |
| Documentation | CC-BY-SA-4.0 |

See [LICENSE.md](LICENSE.md), which covers what the reciprocity actually
obliges and why the firmware licence differs from the hardware one.
