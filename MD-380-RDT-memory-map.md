

| Function       | Offset (hex) | (dec)  | Bytes per entry | Number of entries | Last offset (hex) | (dec)  |
|----------------|--------------|--------|-----------------|-------------------|-------------------|--------|
| Contacts       | 0x061A5      | 24997  | 36              | 1000              | 0x0EE44           | 60996  |
| Receive groups | 0x0EE45      | 60997  | 96              | 250               | 0x14C04           | 84996  |
| Zones          | 0x14C05      | 84997  | 64              | 250               | 0x18A84           | 100996 |
| Scan lists     | 0x18A85      | 100997 | 104             | 250               | 0x1F015           | 126997 |
| UNKNOWN        | 0x1F015      | 126997 | 16              | 1                 | 0x1F024           | 127012 |
| Channels       | 0x1F025      | 127013 | 64              | 1000              | 0x2EA24           | 191012 |


### Contacts

| Byte | Function                                                |
|------|---------------------------------------------------------|
| 0    | ID low byte (FF if blank)                               |
| 1    | ID mid byte (FF if blank)                               |
| 2    | ID high byte (FF if blank)                              |
| 3    | Type C0=blank C1=Group C2=Private C3=All (Ex=Call Tone) |
| 4    | Name, Low byte of first character                       |
| 5    | Name, High byte of first character                      |
| 6-35 | Name, remaining 15 characters.                          |


### Rx Groups

| Byte  | Function                                                                |
|-------|-------------------------------------------------------------------------|
| 0     | Name Low Byte of first character                                        |
| 1     | Name High Byte of first character                                       |
| 2-31  | Name, Remaining 15 characters                                           |
| 32    | Index number of Contact Low Byte                                        |
| 33    | Index number of Contact High Byte                                       |
| 34-95 | Index numbers of remaining Contacts (up to 32entries 2 bytes per entry) |


### Zones (64 Bytes per Entry)

| Byte  | Function                                                                 |
|-------|--------------------------------------------------------------------------|
| 0     | Name Low Byte of first character                                         |
| 1     | Name High Byte of first character                                        |
| 2-31  | Name, Remaining 15 characters                                            |
| 32    | Index Number of Channel Low Byte                                         |
| 33    | Index Number of Channel High Byte                                        |
| 34-63 | Index Numbers of remaining channels (up to 16 entries 2 bytes per entry) |


### Scan Lists (104 Bytes per Entry)

| Byte   | Function                                                                   |
|--------|----------------------------------------------------------------------------|
| 0      | Name Low Byte of first character                                           |
| 1      | Name High Byte of first character                                          |
| 2-31   | Name, Remaining 15 characters                                              |
| 32-39  | Unknown (probably Priority Chans and hold times)                           |
| 40     | Index number of Channel Low Byte                                           |
| 41     | Index number of Channel High Byte                                          |
| 42-103 | Index numbers of remaining channels (up to 32 Entries 2 bytes per channel) |


### Channels (64 Bytes per Entry)

| Byte  | Function                          |
|-------|-----------------------------------|
| 00    | 0x61=Analogue 0x62=Digital  ??    |
| 01    |                                   |
| 02    |                                   |
| 03    |                                   |
| 04    | Power level H=0x24 L=0x04   ??    |
| 05    |                                   |
| 06    | Contact index low byte            |
| 07    | Contact index high byte           |
| 08    | TOT                               |
| 09    | TOT re-key delay                  |
| 10    | Emergency index                   |
| 11    | Scan list index                   |
| 12    | RX group index                    |
| 13    |                                   |
| 14    |                                   |
| 15    |                                   |
| 16    | Rx Freq Low 100hz, 10 hz BCD      |
| 17    | Rx Freq 10 khz, 1khz BCD          |
| 18    | Rx Freq 1 mhz, 100khz BCD         |
| 19    | Rx Freq 100 mhz, 10 mhz BCD       |
| 20    | Tx Freq Low 100hz, 10 hz BCD      |
| 21    | Tx Freq 10 khz, 1khz BCD          |
| 22    | Tx Freq 1 mhz, 100khz BCD         |
| 23    | Tx Freq 100 mhz, 10 mhz BCD       |
| 24    | Dec low BCD                       |
| 25    | Dec high BCD                      |
| 26    | Enc low BCD                       |
| 27    | Enc high BCD                      |
| 28    | Receive DTMF #                    |
| 29    | Transmit DTMF #                   |
| 30    |                                   |
| 31    |                                   |
| 32    | Name Low Byte of first character  |
| 33    | Name High Byte of first character |
| 34-63 | Name, Remaining 15 characters     |
