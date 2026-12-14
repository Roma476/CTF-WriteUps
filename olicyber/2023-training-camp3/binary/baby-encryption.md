# baby-encryption

| | |
|---|---|
| **Section** | OliCyber 2023 Training Camp 3 |
| **Category** | binary |
| **Solves** | 124 |

## Overview

The program reads 16 characters and applies a small XOR loop before comparing the result with a hardcoded target:

```c
char s[24];

fgets(s, 17, stdin);

for (i = 0; i <= 15; ++i)
{
    for (j = 0; j <= 15; ++j)
        s[j] ^= *((_BYTE *)&key + j);
    rotate_key();
}

if (memcmp(s, &target, 0x10) == 0)
    puts("Correct!");
else
    puts("Wrong :(");
```

The key is two 64-bit values in `.data`:

```text
key    = 0x358B9CC383866FF8
qword2 = 0x532B412E9287C0F0
```

The target is 16 bytes:

```text
27 2D 20 26 3A 36 29 70 2D 72 70 1E 39 71 33 3C
```

## Solve

The important observation is that the inner loop XORs every byte of `s` with every byte of the key. The key is rotated after each outer iteration, so after 16 iterations each character of `s` has been XORed with all 16 bytes of the key exactly once.

XOR is commutative and associative, so the order does not matter. For every character:

```text
s[j] ^= key[0] ^ key[1] ^ ... ^ key[15]
```

That means the whole nested loop is equivalent to a single XOR with one constant:

```text
K = key[0] ^ key[1] ^ ... ^ key[15] = 0x41
```

`0x41` is the ASCII character `A`. Since XOR is its own inverse, the original input is just the target XORed with `0x41`.

```python
import struct

key = struct.pack("<Q", 0x358B9CC383866FF8) + struct.pack("<Q", 0x532B412E9287C0F0)
target = bytes([
    0x27, 0x2D, 0x20, 0x26, 0x3A, 0x36, 0x29, 0x70,
    0x2D, 0x72, 0x70, 0x1E, 0x39, 0x71, 0x33, 0x3C,
])

x = 0
for b in key:
    x ^= b

print(bytes(c ^ x for c in target).decode())
```

Output:

```text
flag{████…}
```

The challenge looks like a rotating-key cipher, but the rotation is irrelevant: the complete cycle XORs the same constant into every character.
