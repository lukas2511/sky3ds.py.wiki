# Card1 backups

| Offset | Length   | Description                                     |
| ------ | -------- | ----------------------------------------------- |
| 0x00   | 0x8      | CTR_SAVE                                        |
| 0x08   | 0xa      | Product Code                                    |
| 0x12   | 0x1      | Zero-Padding                                    |
| 0x13   | 0x1      | Save Type (0x00)                                |
| 0x14   | 0x4      | Max-Padding                                     |
| 0x18   | 0x40(?)  | "Unique" ID (Online Identifier) (+Max-Padding?) |
| 0x58   | 0x100000 | Savegame data (with Max-Padding at end)         |

# Card2 backups

| Offset | Length   | Description                                     |
| ------ | -------- | ----------------------------------------------- |
| 0x00   | 0x8      | CTR_SAVE                                        |
| 0x08   | 0xa      | Product Code                                    |
| 0x12   | 0x1      | Zero-Padding                                    |
| 0x13   | 0x1      | Save Type (0x01)                                |
| 0x14   | 0x4      | ???? (some kind of offset?)                     |
| 0x18   | 0x40(?)  | "Unique" ID (Online Identifier) (+Max-Padding?) |
| 0x58   | 0xa00000 | Savegame data (with Max-Padding at end)         |