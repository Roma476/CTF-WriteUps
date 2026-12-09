# L'ultima Parola

| | |
|---|---|
| **Section** | OliCyber 2026 Competizione Nazionale |
| **Category** | binary |
| **Solves** | 15 |

## Overview

`L'ultima Parola` is a small ELF binary that asks for a password. The check is not performed while `main` runs: the binary registers four `atexit` handlers and only compares the input during process shutdown. The input must be exactly 40 characters, and the buffer stored in `expected` is not the password but the result of two transformations applied to it.

## Solve

Running the binary prints a single prompt:

```text
Inserisci la password:
```

Opening it in IDA shows a very small `main`:

```c
int __fastcall main(int argc, const char **argv, const char **envp)
{
  printf("Inserisci la password: ");
  fgets(input_buf, 256, stdin);
  input_buf[strcspn(input_buf, "\n")] = 0;
  if ( strlen(input_buf) == 40 )
  {
    atexit(epilogo);
    atexit(compare);
    atexit(twist);
    atexit(scramble);
    puts("Elaborazione completata.");
    return 0;
  }
  else
  {
    puts("Lunghezza errata.");
    return 1;
  }
}
```

The only check on the input is the length: 40 bytes. Everything else happens in the exit handlers. The four handlers are:

```c
int epilogo()
{
  if ( status != 0 )
    return puts("Non e' questa la parola segreta...");
  else
    return puts("Complimenti! Hai trovato la parola segreta!");
}

--------------------------------

int compare()
{
  int result;
  result = memcmp(input_buf, &expected, 0x28u);
  if ( result != 0 )
    status = 1;
  return result;
}

--------------------------------

__int64 twist()
{
  __int64 result;
  int i;

  for ( i = 0; i <= 39; ++i )
  {
    result = i;
    input_buf[i] += i;
  }
  return result;
}

--------------------------------

unsigned __int64 scramble()
{
  int i;
  _QWORD v2[5];
  unsigned __int64 v3;

  v3 = __readfsqword(0x28u);
  for ( i = 0; i <= 39; ++i )
    *((_BYTE *)v2 + perm[i]) = input_buf[i];
  qmemcpy(input_buf, v2, 40);
  return v3 - __readfsqword(0x28u);
}
```

`atexit` handlers run in reverse order of registration (LIFO), so on exit the sequence is:

1. `scramble()`
2. `twist()`
3. `compare()`
4. `epilogo()`

The input is therefore transformed before being compared. `scramble` permutes the bytes:

```text
after_scramble[perm[i]] = input[i]
```

`twist` then adds the index to every byte:

```text
after_twist[i] = after_scramble[i] + i
```

Finally `compare` checks `after_twist` against `expected`.

Double-clicking `&expected` in `compare` shows the target buffer, but it looks like garbage and does not contain the readable `flag{` prefix. That is the hint: `expected` is the transformed buffer, not the password. To recover the input I have to invert `twist` and `scramble`, in that order.

For `twist`, the inverse is a subtraction:

```python
after_scramble[i] = (expected[i] - i) & 0xFF
```

For `scramble`, the forward mapping is `after_scramble[perm[i]] = input[i]`, so the inverse is:

```python
input[i] = after_scramble[perm[i]]
```

The `expected` and `perm` arrays were extracted directly from IDA, and the inversion script is:

```python
expected = [
    0x6C, 0x68, 0x35, 0x77, 0x38, 0x64, 0x67, 0x73,
    0x7B, 0x7E, 0x7C, 0x3C, 0x80, 0x46, 0x7B, 0x8A,
    0x44, 0x70, 0x8F, 0x47, 0x48, 0x49, 0x4F, 0x7D,
    0x4C, 0x4D, 0x8A, 0x87, 0x81, 0x4D, 0x54, 0x8B,
    0x53, 0x52, 0x81, 0x82, 0x83, 0x95, 0x87, 0x9B
]

perm = [
    0x17, 0x07, 0x26, 0x01, 0x0F, 0x1F, 0x13, 0x24, 0x09, 0x1B, 0x03, 0x21,
    0x0E, 0x19, 0x05, 0x25, 0x14, 0x0A, 0x1D, 0x00, 0x10, 0x22, 0x08, 0x1A,
    0x02, 0x27, 0x0C, 0x15, 0x23, 0x06, 0x11, 0x1E, 0x0B, 0x16, 0x04, 0x1C,
    0x0D, 0x18, 0x20, 0x12
]

# twist
post_scramble = [0] * 40
for i in range(40):
    valore_originale = expected[i] - i
    post_scramble[i] = valore_originale & 0xFF

# scrumble
flag_in_byte = [0] * 40
for i in range(40):
    indice_nascosto = perm[i]
    flag_in_byte[i] = post_scramble[indice_nascosto]

flag_finale = ""
for numero_ascii in flag_in_byte:
    lettera = chr(numero_ascii)
    flag_finale = flag_finale + lettera

print(flag_finale)
```

Running the script prints the 40-character flag.