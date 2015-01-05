# Card1 backups

| Offset | Length | Description                           |
| ------ | ------ | ------------------------------------- |
| 0x00   | 0x8    | CTR_SAVE                              |
| 0x08   | 0xa    | Product Code                          |
| 0x12   | 0x1    | Zero-Padding                          |
| 0x13   | 0x1    | Card Type (0x00)                      |
| 0x14   | 0x44   | Max-Padding                           |
| 0x58   |        | Savegame data                         |

# Card2 backups

| Offset | Length | Description                           |
| ------ | ------ | ------------------------------------- |
| 0x00   | 0x8    | CTR_SAVE                              |
| 0x08   | 0xa    | Product Code                          |
| 0x12   | 0x1    | Zero-Padding                          |
| 0x13   | 0x1    | Card Type (0x01)                      |
| 0x14   | 0x4    | ????                                  |
| 0x18   | 0x10   | "Unique" ID (Online Identifier)       |
| 0x28   | 0x30   | Max-Padding                           |
| 0x58   |        | Savegame data                         |