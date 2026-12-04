# Unmapped Protocols

| Report ID | Payload |                   Description |
|----------:|--------:|------------------------------:|
|    `0x04` |    `0x33` |                           DPI |
|    `0x05` |    `0xc` |              User Preferences |
|    `0x06` |     `0x08` |                  Polling Rate |
|    `0x07` |     `0x07` |                   Wakeup Mode |
|    `0x08` |    `0x3a` |                Button Mapping |
|    `0x09` |    `0x3f` |                         Macro |
|    `0x0A` |     `0x07` |                  Read Profile |
|    `0x0B` |     `0x07` |            Get Version Number |
|    `0x10` |     `0x07` | Bootloader / recovery control |
|    `0xA0` |     `0x07` |            Reading Report IDs |
|    `0x22` |   `0x83` |                       Unknown |
|    `0x24` |     `0x07` |                       Unknown |
|    `0x25` |    `0x0c` |                       Unknown |
|    `0x26` |     `0x08` |                       Unknown |
|    `0x27` |     `0x07` |                       Unknown |
|    `0x28` |   `0x83` |                       Unknown |
|    `0x29` |   `0x80` |                       Unknown |
|    `0x2A` |   `0x82` |                       Unknown |
|    `0x2B` |     `0x07` |                       Unknown |
|    `0x2C` |     `0x03` |                       Unknown |
|    `0x2D` |   `0x66` |                       Unknown |
|    `0x2E` |     `0x04` |                       Unknown |

## Report Id `0x2c`

### Response

```shell
2c 64 01
```

## Report Id `0x10` - Bootloader / recovery control

Observed behavior:
Using this report caused the firmware to store the bootloader persistence
flag 0x1234 at flash address 0x7D000 and restart into the Beken USB
bootloader (A745:0033).

The normal application firmware remained intact.
