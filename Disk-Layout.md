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