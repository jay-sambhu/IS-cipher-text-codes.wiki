# Feistel Cipher

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0ea5e9&height=140&section=header&text=Feistel%20Cipher&fontSize=34&fontColor=ffffff" alt="Feistel Cipher Banner" />
</p>

<p align="center">
  <img width="26" src="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.5.2/svgs/solid/network-wired.svg" alt="Network Icon" />
  &nbsp;
  <img width="26" src="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.5.2/svgs/solid/key.svg" alt="Key Icon" />
  &nbsp;
  <img width="26" src="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.5.2/svgs/solid/rotate.svg" alt="Rounds Icon" />
</p>

![Type](https://img.shields.io/badge/Type-Block%20Cipher%20Structure-blue)
![Mode](https://img.shields.io/badge/Mode-Feistel%20Network-cyan)

## Try This Input/Output (Quick Lab)

| Mode | Input | Keys | Output |
|---|---|---|---|
| Encrypt | `10101100` | `1111,0001,1010,0101` | `01110110` |
| Decrypt | `01110110` | Same reversed internally | `10101100` |

## Overview

Feistel Cipher splits plaintext into left and right halves and applies multiple rounds using a round function and XOR.

## Inputs

- Binary plaintext (even length)
- Number of rounds
- Round keys (each key length must match half block size)

## Run

```bash
python3 FeistelCipher.py
```

## Features

- Interactive user-input mode
- Input validation for binary text and key size
- Round-wise encryption table
- Round-wise decryption table
- Final summary table (`Plaintext -> Ciphertext -> Decrypted`)

## Encrypt Process (Example)

Plaintext: `10101100`  
Initial split: `L0=1010`, `R0=1100`  
Keys: `1111`, `0001`, `1010`, `0101`

| Round | Key  | L(in) | R(in) | F(R,K) | L(out) | R(out) |
|---:|---|---|---|---|---|---|
| 1 | 1111 | 1010 | 1100 | 0011 | 1100 | 1001 |
| 2 | 0001 | 1100 | 1001 | 1000 | 1001 | 0100 |
| 3 | 1010 | 1001 | 0100 | 1110 | 0100 | 0111 |
| 4 | 0101 | 0100 | 0111 | 0010 | 0111 | 0110 |

**Ciphertext:** `01110110`

## Decrypt Process (Example)

Ciphertext: `01110110`  
Initial split: `L0=0111`, `R0=0110`  
Keys used in reverse order internally.

| Round | Key  | L(in) | R(in) | F(L,K) | L(out) | R(out) |
|---:|---|---|---|---|---|---|
| 1 | 0101 | 0111 | 0110 | 0010 | 0100 | 0111 |
| 2 | 1010 | 0100 | 0111 | 1110 | 1001 | 0100 |
| 3 | 0001 | 1001 | 0100 | 1000 | 1100 | 1001 |
| 4 | 1111 | 1100 | 1001 | 0011 | 1010 | 1100 |

**Decrypted Text:** `10101100`

## Summary Table (Program Output)

| Plaintext | Ciphertext | Decrypted |
|---|---|---|
| 10101100 | 01110110 | 10101100 |

## Follow on YouTube

🎥 [DeveloperXgmaer](https://www.youtube.com/@developerXgmaer)
