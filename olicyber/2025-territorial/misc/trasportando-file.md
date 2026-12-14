# Trasportando file

| | |
|---|---|
| **Section** | OliCyber 2025 Selezione Territoriale |
| **Category** | misc |
| **Solves** | 98 |

## Overview

The attachment is a packet capture containing mostly FTP traffic. After logging in, the client performs a series of uploads (`STOR`), so the interesting data is carried by the FTP-DATA connections.

## Solve

The first step is to export the transferred files from the capture. In Wireshark this can be done with **File > Export Objects > FTP-DATA...**, or from the command line with:

```bash
tshark -r trasportando_file.pcap --export-objects "ftp-data,extracted"
```

Most extracted objects are named like `immagine0.png_00.enc`, `immagine0.png_01.enc`, and so on. There is also one plaintext file, `encrypt_files.py`, which explains how the images were encrypted:

```python
CHUNK_SIZE = 13337

file_to_encrypt = sys.argv[1]
content = open(file_to_encrypt, 'rb').read()

chunks = [content[CHUNK_SIZE*i:CHUNK_SIZE*(i+1)] for i in range(len(content) // CHUNK_SIZE + 1)]

for i, chunk in enumerate(chunks):
    iv = b'\x00' * 16
    cipher = AES.new(sha256(file_to_encrypt.encode()).digest(), mode=AES.MODE_CBC, iv=iv)
    enc = cipher.encrypt(pad(chunk, AES.block_size))
    writefile = open(f'encrypted_chunks/{file_to_encrypt}_{i:02}.enc', 'wb')
    writefile.write(enc)
```

The original files are split into chunks of 13337 bytes. Each chunk is encrypted separately with AES-CBC using a zero IV and a key derived from the original filename with `sha256`. The `.enc` filename also leaks both the original name and the chunk index.

That is enough to reverse the process: group the chunks by original filename, decrypt each one, remove the padding, and concatenate them in index order. For example:

```python
import os
import re
from hashlib import sha256

from Crypto.Cipher import AES
from Crypto.Util.Padding import unpad

chunks = {}

for name in os.listdir("extracted"):
    match = re.match(r"(.+)_(\d+)\.enc$", name)
    if not match:
        continue

    original, index = match.group(1), int(match.group(2))
    key = sha256(original.encode()).digest()
    data = open(os.path.join("extracted", name), "rb").read()

    plain = AES.new(key, AES.MODE_CBC, iv=b"\x00" * 16).decrypt(data)
    chunks.setdefault(original, {})[index] = unpad(plain, AES.block_size)

for original, parts in chunks.items():
    content = b"".join(parts[i] for i in sorted(parts))
    open(original, "wb").write(content)
```

This reconstructs five PNG images. Four are ordinary memes and logos, while `immagine3.png` is a screenshot of a monitor displaying the flag.
