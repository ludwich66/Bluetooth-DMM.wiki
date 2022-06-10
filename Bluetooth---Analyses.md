A: Modifications to analyze the BT-Send-Data Protocol

![modified pcb](https://github.com/ludwich66/Bluetooth-DMM/blob/main/Modified_PCB.jpg)
![modified case innerside](https://github.com/ludwich66/Bluetooth-DMM/blob/main/Modified_Backsid_innerpart.jpg)
![modified case innerside](https://github.com/ludwich66/Bluetooth-DMM/blob/main/Modified_Backside_outerpart.jpg)

B: Analize BT receive Data (GATT)

1. HCITOOL<br>
`sudo hcitool lescan<br>`
`FC:58:FA:XX:XX:XX Bluetooth DMM<br>`

2. GATTTOOL<br>
`sudo gatttool -b FC:58:FA:XX:XX:XX -I<br>`
`[FC:58:FA:XX:XX:XX][LE]> connect<br>`
`Attempting to connect to FC:58:FA:XX:XX:XX<br>`
`Connection successful<br>`
`Notification handle = 0x0009 value: 1b 84 70 b1 8c a2 17 76 66 aa 3b<br>`

3. GATTTOOL primary<br>
`[FC:58:FA:XX:XX:XX][LE]> primary<br>`
`attr handle: 0x0001, end grp handle: 0x0005 uuid: 00001800-0000-1000-8000-00805f9b34fb<br>`
`attr handle: 0x0006, end grp handle: 0x0006 uuid: 00001801-0000-1000-8000-00805f9b34fb<br>`
`attr handle: 0x0007, end grp handle: 0x000a uuid: 0000fff0-0000-1000-8000-00805f9b34fb<br>`
`attr handle: 0x000b, end grp handle: 0x001d uuid: 0000180a-0000-1000-8000-00805f9b34fb<br>`
`attr handle: 0x001e, end grp handle: 0x0026 uuid: f000ffc0-0451-4000-b000-000000000000<br>`
`Notification handle = 0x0009 value: 1b 84 70 b1 8c a2 17 76 66 aa 3b <br>`

4. GATTTOOL char-desc<br>
`Handles<br>`
`[FC:58:FA:XX:XX:XX][LE]> char-desc<br>`
`Notification handle = 0x0009 value: 1b 84 70 b1 8c a2 17 76 66 aa 3b <br>`
`handle: 0x0001, uuid: 00002800-0000-1000-8000-00805f9b34fb<br>`
`handle: 0x0002, uuid: 00002803-0000-1000-8000-00805f9b34fb<br>`
`handle: 0x0003, uuid: 00002a00-0000-1000-8000-00805f9b34fb<br>`
`handle: 0x0004, uuid: 00002803-0000-1000-8000-00805f9b34fb<br>`
`handle: 0x0005, uuid: 00002a01-0000-1000-8000-00805f9b34fb<br>`
`handle: 0x0006, uuid: 00002800-0000-1000-8000-00805f9b34fb<br>`
`handle: 0x0007, uuid: 00002800-0000-1000-8000-00805f9b34fb<br>`
`handle: 0x0008, uuid: 00002803-0000-1000-8000-00805f9b34fb<br>`
`handle: 0x0009, uuid: 0000fff4-0000-1000-8000-00805f9b34fb<br>`
`handle: 0x000a, uuid: 00002902-0000-1000-8000-00805f9b34fb<br>`
`handle: 0x000b, uuid: 00002800-0000-1000-8000-00805f9b34fb<br>`
`handle: 0x000c, uuid: 00002803-0000-1000-8000-00805f9b34fb<br>`
`handle: 0x000d, uuid: 00002a29-0000-1000-8000-00805f9b34fb<br>`
`handle: 0x000e, uuid: 00002803-0000-1000-8000-00805f9b34fb<br>`
`handle: 0x000f, uuid: 00002a24-0000-1000-8000-00805f9b34fb<br>`
`handle: 0x0010, uuid: 00002803-0000-1000-8000-00805f9b34fb<br>`
`handle: 0x0011, uuid: 00002a25-0000-1000-8000-00805f9b34fb<br>`
`handle: 0x0012, uuid: 00002803-0000-1000-8000-00805f9b34fb<br>`
`handle: 0x0013, uuid: 00002a27-0000-1000-8000-00805f9b34fb<br>`
`handle: 0x0014, uuid: 00002803-0000-1000-8000-00805f9b34fb<br>`
`handle: 0x0015, uuid: 00002a26-0000-1000-8000-00805f9b34fb<br>`
`handle: 0x0016, uuid: 00002803-0000-1000-8000-00805f9b34fb<br>`
`handle: 0x0017, uuid: 00002a28-0000-1000-8000-00805f9b34fb<br>`
`handle: 0x0018, uuid: 00002803-0000-1000-8000-00805f9b34fb<br>`
`handle: 0x0019, uuid: 00002a23-0000-1000-8000-00805f9b34fb<br>`
`handle: 0x001a, uuid: 00002803-0000-1000-8000-00805f9b34fb<br>`
`handle: 0x001b, uuid: 00002a2a-0000-1000-8000-00805f9b34fb<br>`
`handle: 0x001c, uuid: 00002803-0000-1000-8000-00805f9b34fb<br>`
`handle: 0x001d, uuid: 00002a50-0000-1000-8000-00805f9b34fb<br>`
`handle: 0x001e, uuid: 00002800-0000-1000-8000-00805f9b34fb<br>`
`handle: 0x001f, uuid: 00002803-0000-1000-8000-00805f9b34fb<br>`
`handle: 0x0020, uuid: f000ffc1-0451-4000-b000-000000000000<br>`
`handle: 0x0021, uuid: 00002902-0000-1000-8000-00805f9b34fb<br>`
`handle: 0x0022, uuid: 00002901-0000-1000-8000-00805f9b34fb<br>`
`handle: 0x0023, uuid: 00002803-0000-1000-8000-00805f9b34fb<br>`
`handle: 0x0024, uuid: f000ffc2-0451-4000-b000-000000000000<br>`
`handle: 0x0025, uuid: 00002902-0000-1000-8000-00805f9b34fb<br>`
`handle: 0x0026, uuid: 00002901-0000-1000-8000-00805f9b34fb<br>`

