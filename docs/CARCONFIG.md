# CEM CarConfig block structure (SPA)

Verified on a 2016 Volvo XC90 T6 (petrol) over DoIP. This documents the single
configuration block the CEM exposes, its checksum, and how config items map to
byte offsets — enough to decode/plan changes structurally instead of guessing DIDs.

## Location

- Module: **CEM**, logical address **`0x1A01`**.
- The whole CarConfig is **one block** read with ReadDataByIdentifier:
  `22 F1 06` → `62 F1 06 <block>`.
- On the test car the block is **1746 bytes**. It is self-describing (see below),
  so other software versions / cars can differ in length.

## Block layout

```
offset 0..1   config length, big-endian   (e.g. 0x06CF = 1743)
offset 2      checksum byte
offset 3..    the config bytes             (length = the value at 0..1)
```

So `total_bytes == length + 3`.

## Checksum

```
checksum (byte 2) = sum(block[3:]) mod 256
```

Confirmed by reading the live block and by a before/after of a real edit:
changing one config byte by +2 moved the checksum by +2. To write a valid block,
recompute byte 2 after any change.

## Item → offset mapping

Config items are laid out sequentially, **1 byte each**, so:

```
item N  ->  offset N + 2
```

Anchored on known values from a VIDA Vehicle Configuration readout:

| Item | Name                     | Offset | Observed value        |
|------|--------------------------|--------|-----------------------|
| 106  | Headlights Type          | 108    | `0x05` (LED w/ bending, type A) |
| 107  | Exterior Light Logic     | 109    | DRL in Auto           |
| 108  | DDRL Type                | 110    | DRL off during turn signal |
| 109  | Active High Beam         | 111    | `0x03` AHB1 / `0x05` AHB2 (adaptive) |
| 113  | Front Foglight Restriction | 115  | not-with-high-beam    |
| 114  | Emergency Brake Light    | 116    | extended light area   |
| 182  | Parking Climate          | 184    | `0x01` off / `0x02` after-run |
| 256  | Bending Light            | 258    | `0x02`                |

Item numbers match the OrBit "item" indexing. The +2 offset was disambiguated by
checking an item whose value range is unique (e.g. Headlights Type is invalid at
the N+1 offset), ruling out off-by-one.

## Writing (important caveat)

CarConfig is **not** writable with a simple WriteDataByIdentifier. On a 2016 CEM,
`2E F1 06 <block>` is **silently dropped** in the extended session. The real write
path is the bootloader/programming flow:

1. Extended session + Level 3 SecurityAccess (`27 03/04`).
2. CEM routine `31 01 02 06`, then functional programming session `10 82` to `0x1FFF`.
3. **Level 1** SecurityAccess (`27 01/02`) — a *separate* PIN from Level 3.
4. RequestDownload of the config sectors (C000 / 8000), TransferData, TransferExit
   with CRC verify, then a reset.

Level 1 and the loader payloads are vehicle-specific. In practice the actual write
is done with OrBit (or a capture-derived, per-car replay), not a portable tool. The
structure above is for **reading, decoding, planning, and verifying** a change
read-only; the checksum rule lets you confirm a writer produced a valid block.
