# Savegame backups

| Offset | Length                               | Description                                     |
| ------ | ------------------------------------ | ----------------------------------------------- |
| 0x00   | 0x8                                  | CTR_SAVE                                        |
| 0x08   | 0xa                                  | Product Code                                    |
| 0x12   | 0x1                                  | Zero-Padding                                    |
| 0x13   | 0x1                                  | Save Type (0x00 = Card1, 0x01 = Card2)          |
| 0x14   | 0x4                                  | NAND save offset (Max-Padding for Card1)        |
| 0x18   | 0x40                                 | "Unique" ID (Online Identifier) + Max-Padding   |
| 0x58   | 0x100000(Card1) <br> 0xa00000(Card2) | Savegame data (with Max-Padding at end)         |
