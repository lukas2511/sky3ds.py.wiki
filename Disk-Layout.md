# Position Headers

* Section: 0x00 - 0xF8
* Slot Length: 0x8
* Slots: 31

Structure:

| Offset        | Length | Description |
| ------------- | ------ | ----------- |
| 0x00+slot*0x8 | 0x4    | Position    |
| 0x04+slot*0x8 | 0x4    | Length      |

Decoding in Python:

```struct.unpack("ii", diskfp.read(0x8))```

Values are in 512 byte sectors (so multiply by 512 to get byte values)

# Roms

* Section: 0x2000000 - End (or last multiple of 0x2000000 bytes in total disk size)

Structure (only interesting stuff):

| Offset           | Length | Description                   |
| ---------------- | ------ | ----------------------------- |
| 0x0000+rom_start | 0x200  | NCSD Header                   |
| 0x0200+rom_start | 0x100  | NCCH Header without Signature |
| 0x1400+rom_start | 0x200  | Data from template.txt        |