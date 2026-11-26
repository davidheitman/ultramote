# CASE

Early rough draft. No CAD exists yet; this is the shape and the constraints
that CAD has to satisfy.

```
  60.3 x 165.1 x 15.9 mm maximum
  two shells, meeting at a seam around the perimeter
  six M2 heat-set inserts
  two TPU keypads, one per face
  two light guides, one per face
```

---

## Why there is no back panel

Both faces are keypads, so there is nowhere to put a battery door that is not
under keys. Replacing the cell means six screws and lifting the media-face
shell off.

That is still user-replaceable in the sense that matters: no soldering, no
glue, no prying, a standard JST-PH 2.0 connector and a cell you can buy
anywhere. It just is not a coin-cell hatch, and it was never going to be.

---

## Stack, face to face

```
  keypad, translucent TPU        2.0 mm
  light guide                    1.0 mm      edge-lit from 6 amber LEDs
  dome array on adhesive         0.5 mm
  PCB                            1.6 mm
  dome array on adhesive         0.5 mm
  light guide                    1.0 mm
  keypad, translucent TPU        2.0 mm
  two shell walls                3.0 mm
                                11.6 mm of 15.9
```

4.3 mm spare in the PCB zone. The battery end has no PCB above it, so the full
12.9 mm internal height is available there for a 10 mm cell.

---

## Features the CAD has to carry

**A raised bezel around each face.** Whichever way it is set down, half the
keys are against a cushion. The bezel has to stand proud of the keypad so the
device rests on the case rather than on its own buttons, or the TPU takes a
set over time. The i13 does this and it is the reason it still works.

**The antenna keep-out, in plastic as well as copper.** No screw boss, no
insert, no battery, no light guide aluminisation anywhere near the module's
keep-out volume. This constraint owns the centre of the device.

**An IR window at the top end, with a partition.** The emitter and the
learning receiver sit behind the same window and the emitter will blind the
receiver if nothing separates them. An opaque wall moulded between the two,
full height.

**A reset pinhole in the side wall**, aligned to SW2. Without it, a bad flash
means opening the case.

**A slide switch cutout** for SW1, and a USB-C cutout, both at the bottom end.

**Battery retention.** A pocket with a lip, or a strap boss. A 50 mm pouch
cell rattling inside a remote that gets dropped is a puncture risk, and a
punctured LiPo is a fire.

---

## Printing it

Each shell prints face-down, flat on the bed, so the keypad opening is upward
and the outer surface is against the glass. That gives the best finish where
it shows and avoids supports on the visible face.

Design so nothing overhangs past 45 degrees. Screw bosses taper into the wall
rather than sprouting from it. Any horizontal hole gets a teardrop profile or
gets reoriented.

**Wall thickness 1.5 mm minimum**, which is four perimeters at a 0.4 mm
nozzle. Thinner than that is not a wall, it is a membrane with a pattern.

**Heat-set inserts, not self-tapping screws into plastic.** M2 brass inserts
melt in with a soldering iron and survive being opened repeatedly; a screw cut
directly into PETG survives about three cycles. The boss hole wants to be the
insert's minor diameter, which the insert datasheet gives, and it is worth
printing a test coupon with four holes at 0.1 mm increments before committing
to a whole shell.

---

## Materials

```
  shells      PETG      tougher than PLA, survives a hot car, less brittle
                        when dropped. Harder to print than PLA, easier than ABS
  keypads     TPU 95A   translucent, natural. 95A is the forgiving one;
                        85A is noticeably harder to print
  light guide clear PETG or cast acrylic cut to shape
```

PLA is fine for fit prototypes and wrong for the finished article: a remote
lives on a sunny side table and PLA starts creeping around 60 C.

---

## Order of work

```
1  tolerance coupon      insert holes, snap fit clearances, keypad pocket
2  one shell, PLA        check the PCB outline, cutouts and boss positions
3  keypad test tile      nine keys, prove TPU and the dome feel through it
4  light guide test      prove uniformity before committing to a full face
5  both shells, PETG
6  legends               the unknown, see OPEN.md
```

**Do step 3 early.** How a dome feels through 2 mm of TPU is the single
subjective judgement the whole device rests on, and it needs about four hours
of printing to answer rather than a finished case.
