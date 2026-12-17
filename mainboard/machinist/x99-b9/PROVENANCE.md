# Firmware input provenance

Source: original Machinist X99 B9 firmware inputs, renamed from
`angxun/x99-xd4` after the board owner identified the board and firmware as
Machinist X99 B9. These are not X99 D4M4 inputs; the D4M4 files that briefly
replaced them are removed.

- descriptor.bin: 4096 bytes; sha256 eb656911ee73a1c2fe947517b178e687bee60430f97cc08b66f7947fd3b83477
- me.bin: 8384512 bytes; sha256 bb7bf87470a0d2810875732684730930fce34580c628350b5e111dc33be03069
- uncore.bin: 766272 bytes; sha256 1bdcdbbc5ed2d38b80f89e677502ebe73dd358907c435a5a3967be433fe07673
- intelsetup.bin: 6090 bytes; sha256 3b56c84926ec75df36ac936224dd251add5aee08b9e2c000bf526e0d9c65a495
  (bifurcation IOU0/1/2 = FF/03/00 -> X16/X8X8/X4X4, matching the B9
  devicetree)
