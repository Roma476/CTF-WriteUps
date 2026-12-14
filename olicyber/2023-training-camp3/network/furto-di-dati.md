# Furto di dati

| | |
|---|---|
| **Section** | OliCyber 2023 Training Camp 3 |
| **Category** | network |
| **Solves** | 110 |

## Overview

The challenge provides `furto.pcapng`. TCP and UDP carry only normal traffic; the exfiltrated data is hidden in ARP.

The capture contains 21,804 ARP requests from `1.3.3.7` to `7.3.3.1`, two addresses outside the capture's `192.168.96.0/24` subnet. Each request encodes 6 ASCII bytes in its source MAC address. Concatenating those bytes in capture order gives a Base64 string whose decoded content is a PNG.

## Solve

Filter on the ARP requests:

```text
arp.opcode == 1 && arp.src.proto_ipv4 == 1.3.3.7 && arp.dst.proto_ipv4 == 7.3.3.1
```

Extract arp.src.hw_mac, convert each MAC from hex to its 6 raw bytes, concatenate the chunks, and Base64-decode the result:
```python
from scapy.all import ARP, PcapReader
import base64

raw = bytearray()

for pkt in PcapReader("furto.pcapng"):
    if pkt.haslayer(ARP):
        arp = pkt[ARP]
        if arp.op == 1 and arp.psrc == "1.3.3.7" and arp.pdst == "7.3.3.1":
            raw += bytes.fromhex(arp.hwsrc.replace(":", ""))

open("flag.png", "wb").write(base64.b64decode(raw))
```
The decoded image is a png containing the flag.