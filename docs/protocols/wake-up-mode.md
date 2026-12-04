# Wake Up Mode

> [!TIP]
> To better understand this document, read the `README.md` located in the root of this directory first.

This protocol allows configuring the wake-up behavior and vibration settings associated with device ID `0x90`, which
appears to have a built-in vibration motor.

This document is incomplete due to insufficient information about certain aspects of the protocol. The X11 does not
appear to fully support these features, making it difficult to verify their behavior.

## Structure

The packet consists of **8 bytes**, including the Report ID.

| Offset | Description      | Default Example |
|--------|------------------|-----------------|
| 0      | Report ID        | `0x07`          |
| 1      | Packet Length    | `0x08`          |
| 2      | Wake Up?         | `0x01`          |
| 3      | Checksum         | `0xFF`          |
| 4      | Vibration Value? | `0x02`          |
| 5      | Checksum         | `0xFD`          |
| 6      | Padding          | `0x00`          |
| 7      | Padding          | `0x00`          |

### Offset 2 - Wake Up?

Based on reverse engineering, this byte appears to control the wake-up behavior. However, its exact purpose remains
uncertain.

In several cases, this byte is always set to `0x01`, regardless of the selected setting.

The read response also presents some inconsistencies: the wake-up value appears to be relocated to offset 5, but the
returned value is consistently `0x00`, suggesting that the setting may be ignored or handled differently by the
firmware.

The following values have been identified:

| Name     | Value  |
|----------|--------|
| Button   | `0x01` |
| Movement | `0x02` |

### Offset 3 - Checksum

This byte contains a simple bitwise complement of the wake-up value:

`~wakeup & 0xFF`

Even though the wake-up setting may be ignored by the device, the checksum must still be calculated correctly.

### Offset 4 - Vibration Value?

This byte appears to control the vibration intensity for device ID `0x90`, which reportedly has a built-in vibration
motor.

Since I don't own this particular model, I haven't been able to verify the behavior directly. However, I found the
following possible values:

| Name      | Value  |
|-----------|--------|
| Off       | `0x00` |
| Standard  | `0x01` |
| Enhanced  | `0x02` |
| Explosive | `0x03` |

## Reading Profile Settings

The read response uses a slightly different packet layout:

| Offset | Description      | Default Example |
|--------|------------------|-----------------|
| 0      | Report ID        | `0x07`          |
| 1      | Packet Length    | `0x08`          |
| 2      | Profile ID       | `0x01`          |
| 3      | Vibration Value? | `0x02`          |
| 4      | Checksum         | `0xFD`          |
| 5      | Wake Up?         | `0x01`          |
| 6      | Checksum         | `0xFF`          |
| 7      | Padding          | `0x00`          |

The difference in field positions has been confirmed.

Unlike the write packet, the read response includes an additional **Profile ID** field at offset 2, while the vibration
and wake-up fields appear at offsets 3 and 5, respectively.

However, as mentioned earlier, the wake-up field consistently returns `0x00` in observed responses, regardless of the
configured value.

This suggests that the device may not support reading this setting correctly, or that the field serves a different
purpose than initially assumed.

Further testing with compatible devices is required to confirm the exact behavior.
