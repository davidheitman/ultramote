# Licence

ultramote is open hardware. Anyone may build it, modify it, and sell it. The
condition is reciprocity: if you distribute it, you publish what is needed to
rebuild it.

Three licences, because hardware, software and prose are different kinds of
thing and one licence cannot govern all three well.

| What | Licence | Full text |
|---|---|---|
| Hardware: schematics, PCB, BOM | CERN-OHL-S-2.0 | `LICENSES/CERN-OHL-S-2.0.txt` |
| Case: CAD source and exported meshes | CERN-OHL-S-2.0 | `LICENSES/CERN-OHL-S-2.0.txt` |
| Firmware | MPL-2.0 | `LICENSES/MPL-2.0.txt` |
| Documentation | CC-BY-SA-4.0 | `LICENSES/CC-BY-SA-4.0.txt` |

Copyright (C) 2026 David Heitman.

## What this means if you sell one

CERN-OHL-S is strongly reciprocal. Distribute a Product based on this design
and you make the Complete Source available under the same licence: enough to
make the thing, including sufficient information to source the components.

The trigger is distribution, not profit. Build one for yourself and modify it
however you like and you owe nobody anything. Hand one to another person and
the source goes with it.

## The case is source, not mesh

Complete Source means the form a person would actually edit. For the case that
is the parametric CAD, and an STL is its compiled output. Publish the model
alongside any exported mesh.

## Why the firmware licence differs

ZMK is MIT and Zephyr is Apache-2.0, and on the nRF52840 a ZMK build links
against Nordic's SoftDevice Controller, which is proprietary. Under GPL that
combination is one a commercial vendor may be unable to ship at all, which
would block reciprocity rather than compel it.

MPL-2.0 is reciprocal per file. Change ultramote's own firmware sources and
those changes are published under MPL-2.0, whatever else the vendor links them
against. The firmware comes back; the radio blob stays somebody else's problem.

## Contributing

Contributions are taken under the licence covering the directory they land in.
