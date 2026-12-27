TacOps map data format (.dat)
==============================

This document describes the binary terrain-data format used by TacOps map
files. It is based on reverse engineering of Map001c.dat and Map003c.dat and
on the earlier format notes for TacOps Map Tool v105AA.


1. General structure
--------------------

A .dat file contains only terrain and trafficability data. The map artwork is
stored separately in a BMP file with the same base name. The format has no
compression, encryption, or checksum.

The file consists of two parts:

  Offset  Size                    Contents
  ------  ----------------------  -------------------------------------------
  0x00    64 bytes                Header
  0x40    2 * ncols * nrows       Cell matrix

The file size is exactly:

  64 + 2 * ncols * nrows bytes

There is no trailing data after the cell matrix. Cells are stored row by row:
the first ncols cells form row 0, the next ncols cells form row 1, and so on.


2. Header
---------

All 16-bit header fields are stored in little-endian byte order.

  Offset  Size  Type     Field            Notes
  ------  ----  -------  ---------------  -----------------------------------
  0x00    2     uint16   Map number       Map001c = 1, Map003c = 3
  0x02    4     -        Reserved         Zero in the examined files
  0x06    2     uint16   ncols            Number of cell columns
  0x08    2     uint16   nrows            Number of cell rows
  0x0A    4     -        Reserved         Zero in the examined files
  0x0E    2     uint16   width            BMP width in pixels
  0x10    2     uint16   height           BMP height in pixels
  0x12    6     -        Reserved         Zero in the examined files
  0x18    2     uint16   width            Duplicate of width
  0x1A    2     uint16   height           Duplicate of height
  0x1C    20    -        Reserved         Zero in the examined files
  0x30    2     uint16   Constant         0x0001 in the examined files
  0x32    2     uint16   UTM easting      Bottom-left corner; zero in samples
  0x34    2     uint16   UTM northing     Bottom-left corner; zero in samples
  0x36    2     uint16   Version          300 (0x012C) in the examined files
  0x38    8     bytes    Map name         ASCII, NUL-padded ("Map001c\0")

The UTM fields are identified from the earlier format notes, but both examined
files contain zero in these fields.

The block from 0x12 through 0x31 is not entirely reserved: it contains the
duplicated width and height fields at 0x18 and 0x1A and the constant 0x0001 at
0x30. The value 0x0001 is not located at 0x12 as the earlier notes suggested.


3. Cell matrix
--------------

Each cell occupies two bytes:

  Offset within cell  Contents
  ------------------  ------------------------------------------------------
  +0                  Terrain byte (terrain and feature flags)
  +1                  Flags byte (trafficability, roughness, and water)

The terrain byte comes first and the flags byte second. The two bytes must not
be interpreted as a single little-endian 16-bit value.


3.1 Terrain byte
----------------

  Bit  Mask  Meaning
  ---  ----  ---------------------------------------------------------------
  0    0x01  Unused; zero in the examined files
  1    0x02  Additional line-of-sight obstruction; not present in the samples
  2    0x04  Unused; zero in the examined files
  3    0x08  High elevation (E1); absence means low elevation (E0)
  4    0x10  Unused; zero in the examined files
  5    0x20  Road
  6    0x40  Woods
  7    0x80  Town

The terrain bits are independent and are combined with bitwise OR. For example,
0x48 = 0x40 | 0x08 means woods at high elevation. Other combinations observed
in the samples include 0x28 (road + high elevation), 0x68 (woods + road + high
elevation), and 0xE8 (town + woods + road + high elevation).

There is no separate bit for low elevation; it is represented by the absence
of the 0x08 bit.


3.2 Flags byte
--------------

Bits 0-2 select no-go terrain. Bits 3-5 encode roughness or water. These are
encoded values, not independent one-bit flags: for example, 0x18 means Rough 3,
not the combination of Rough 1 and Rough 2.

  Byte  Bits 0-2  Bits 3-5  Meaning
  ----  --------  --------  -------------------------------------------------
  0x00  0         0         Clear
  0x01  1         0         No-go 1: wheeled vehicles
  0x02  2         0         No-go 2: wheeled and tracked vehicles
  0x04  4         0         No-go 3: vehicles and dismounted infantry
  0x08  0         1         Rough 1
  0x10  0         2         Rough 2
  0x18  0         3         Rough 3
  0x20  0         4         Rough 4
  0x28  0         5         Observed in Map003c; meaning not established
  0x30  0         6         Water
  0x38  0         7         Observed in Map003c; meaning not established

Bits 6-7 (mask 0xC0) are zero in both examined files.

In both examined files the low three bits are always zero, so no no-go cells
occur in them. The values 0x28 and 0x38 are absent from the original table but
do occur in Map003c.dat:

  0x28: row 53, column 17 (one cell)
  0x38: row 53, columns 49 and 73 (two cells)


4. Scale and dimensions
-----------------------

One terrain cell corresponds to a 10 x 10 pixel square in the BMP file. At the
assumed scale of 10 metres per pixel, one cell covers 100 x 100 metres
(10,000 square metres). The header contains no explicit scale field.

In the examined files the matrix dimensions are rounded up from the BMP
dimensions:

  File         ncols x nrows  BMP width x height
  -----------  -------------  ------------------
  Map001c.dat  156 x 67       1556 x 664
  Map003c.dat   74 x 54        731 x 531

Thus:

  ncols = ceil(width / 10)
  nrows = ceil(height / 10)

Simple integer division with the remainder discarded would give the wrong
result for Map003c.


5. Corrections to the earlier format notes
------------------------------------------

The original description had several inaccuracies:

  - Cell bytes are ordered terrain first, flags second, not flags then terrain.
  - The 0x0001 constant is at offset 0x30, not at offset 0x12.
  - The 0x12-0x31 block contains duplicated width/height fields and is not
    entirely unknown.
  - Matrix dimensions are rounded up from pixel dimensions; they are not
    obtained by truncating division.
  - At 10 metres per pixel one cell covers 100 x 100 metres (10,000 square
    metres), not 100 square metres.
  - The flags-byte table was missing the values 0x28 and 0x38, both of which
    occur in Map003c.dat.
  - The UTM fields at 0x32 and 0x34 are zero in both examined files, so their
    meaning could not be independently verified from these samples.
