#Information about patching AppleHDA

**Codec:** Realtek ALC233

**Codec ID:** 0x10EC0233**Layout ID:** 3**PathMap:**Device | Pin Complex Node | Audio Mixer Node |Input/Output Node
--- | --- | --- | ---Internal Speaker | 0x14 | 0x0C | 0x02Headphone | 0x21 | 0x0D | 0x03Internal Microphone | 0x1B | 0x23 | 0x08External Microphone (Line In) | 0x19 | 0x22 | 0x09**Pin Configuration:**	01471C10	01471D01	01471E10	01471F90	01971C40	01971D10	01971E81	01971F00	01B71C30	01B71D01	01B71EA0	01B71F90	02171C20	02171D10	02171E21	02171F00	01470C02	01B70C02	**How to set MuteGPIO?**Look at VREF caps of Node 0x19 and Node 0x1B in codec dump:	Vref caps: HIZ 50 GRD 80 100The correct MuteGPIO value for Node XX is: 0x500100XX (replace XX with the Pin Complex Node ID)- IntMic: MuteGPIO = 0x5001001B = 1342242843- LineIn: MuteGPIO = 0x50010019 = 1342242841MuteGPIO for IntSpeaker should always be set to 0.