# Position Headers

* Section: 0x00 - 0xF8 (in theory up to 0x100-1, but last slot is unused - for good reasons.)
* Slot Length: 0x8
* Slots: 31 (limited by start of disk identifier and end of savegame section / start of roms section)

Structure:

| Offset        | Length | Description |
| ------------- | ------ | ----------- |
| 0x00+slot*0x8 | 0x4    | Position    |
| 0x04+slot*0x8 | 0x4    | Length      |

Decoding in Python:

```struct.unpack("ii", diskfp.read(0x8))```

Values are in 512 byte sectors (so multiply by 512 to get byte values)

Slot headers are written sequentially. When deleting a rom the headers are moved to leave no gap.

# Disk identifier

* Section: 0x100 - 0x103

| Offset        | Length | Description |
| ------------- | ------ | ----------- |
| 0x00          | 0x4    | "ROMS"      |

Sky3DS probably won't recognize your sdcard if you erase this section

This identifier limits the game count to 32, length of samegames section limits this further down to 31.

# Fat Filesystem

* Section: 0x8000 - 0x88000

Contains ZIP-File with DiskWriter and template.txt. Not used by sky3ds itself, this is just software for your pc.

# Card1 savegames

* Section: 0x100000 - 0x2000000(-1)
* Slot Length: 0x100000 (1MB)
* Slots: 31 (limited by start of rom section and by inherited position-slot-limit)

Slot IDs are the same as for position headers. There probably isn't any interesting data in the savegames, everything should be encrypted.

See [Savegame-Backups](https://github.com/lukas2511/sky3ds.py/wiki/Savegame-Backups) for more details

# Card2 savegames

Card2 savegames are written inside the rom area. The start of the savegame is defined in the card info header. DiskWriter always dumps 10MB of savegame data, not sure if that is the actual length since most of it is max-padding.

Again there probably isn't any interesting data inside the savegame (well, unless you somehow obtained the keys to de- and reencrypt the savegames from your 3ds).

See [Savegame-Backups](https://github.com/lukas2511/sky3ds.py/wiki/Savegame-Backups) for more details

# Roms

* Section: 0x2000000 - End (or last multiple of 0x2000000 bytes in total disk size)

Structure (main parts):

| Offset           | Length | Description                   |
| ---------------- | ------ | ----------------------------- |
| 0x0000+rom_start | 0x0200 | NCSD Header                   |
| 0x0200+rom_start | 0x0F00 | Card Info Header              |
| 0x1100+rom_start | 0x0100 | NCCH Header without Signature |
| 0x1200+rom_start | 0x0200 | Padding                       |
| 0x1400+rom_start | 0x0200 | Data from template.txt        |
| 0x1600+rom_start | 0x2a00 | Padding                       |
| 0x4000+rom_start |        | Game Data                     |

# Bytes from template.txt

SHA1-Sum is from 0x200 bytes of the rom beginning at 0x1000 (includes some card information and NCCH header)

Structure:

| Offset | Length | Description                                     |
| ------ | ------ | ----------------------------------------------- |
| 0x0000 | 0x0004 | Cart Crypto                                     |
| 0x0004 | 0x0004 | Cart ID                                         |
| 0x0008 | 0x0004 | EEPROM ID                                       |
| 0x000c | 0x0002 | CRC16 (0x1000 - 0x1200 of rom)                  |
| 0x000e | 0x0002 | CRC16<<16|CRC16^0xffff (0x1000 - 0x1200 of rom) |
| 0x0010 | 0x0010 | "CTRIMAGE" + Zero-Padding                       |
| 0x0020 | 0x0010 | ???? (probably cryptographic hash...)           |
| 0x0030 | 0x0010 | Zero-Padding                                    |
| 0x0040 | 0x0040 | "Unique" ID (Online Identifier)                 |
| 0x0080 | 0x0100 | Product Code + Zero-Padding                     |
| 0x0180 | 0x007e | Zero-Padding                                    |
| 0x01fe | 0x0002 | CRC16 (0x000 - 0x1fe in template entry)         |

At 0x0020 there are 16 byte that are not identified by now. Since everything in template.txt can be calculated from a rom backup with header data, and the sky3ds team states that they only need the first 0x4000 bytes from the backup of a game to create the template.txt entry, I guess it is some kind of cryptographic hash that locks out clones, but there is no clear evidence for that.