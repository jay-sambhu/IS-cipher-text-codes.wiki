# Playfair Cipher

<p align="center">
	<img src="https://capsule-render.vercel.app/api?type=waving&color=7c3aed&height=140&section=header&text=Playfair%20Cipher&fontSize=34&fontColor=ffffff" alt="Playfair Cipher Banner" />
</p>

<p align="center">
	<img width="26" src="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.5.2/svgs/solid/table-cells.svg" alt="Matrix Icon" />
	&nbsp;
	<img width="26" src="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.5.2/svgs/solid/key.svg" alt="Key Icon" />
	&nbsp;
	<img width="26" src="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.5.2/svgs/solid/object-group.svg" alt="Pair Icon" />
</p>

<p align="center"><sub>Icon style from Font Awesome (<b>React Icons fa set compatible</b>)</sub></p>

![Type](https://img.shields.io/badge/Type-Digraph%20Substitution-blue)
![Matrix](https://img.shields.io/badge/Matrix-5x5-purple)

## Try This Input/Output (Quick Lab)

| Mode | Input | Key | Output |
|---|---|---|---|
| Encrypt | HIDETHEGOLD | PLAYFAIREXAMPLE | BMODZBXDNABE... |
| Decrypt | BMODZBXDNABE... | PLAYFAIREXAMPLE | HIDETHEGOLD (Playfair formatting rules apply) |

## Overview

Playfair encrypts text as letter pairs using a key-based 5x5 matrix.

## Run

```bash
python3 PlayfairCipher.py
```

## Core Rules

| Rule | Behavior |
|---|---|
| I/J merge | `J` is treated as `I` |
| Repeated pair letters | Insert `X` between duplicates |
| Odd text length | Pad with `X` |

## Features

- Key matrix generation
- Pair-by-pair transformation output
- Encryption and decryption tables

## Encrypt Process (Example)

Run with:

```bash
python3 PlayfairCipher.py
```

Use:
- Key: `PLAYFAIREXAMPLE`
- Mode: `e`
- Plain text: `HIDETHEGOLD`

Prepared digraphs (as per code rules): `HI DE TH EG OL DX`

| Pair | Rule Used | Output Pair |
|---|---|---|
| HI | Rectangle/Same row/column rule (based on matrix) | BM |
| DE | Rectangle/Same row/column rule (based on matrix) | OD |
| TH | Rectangle/Same row/column rule (based on matrix) | ZB |
| EG | Rectangle/Same row/column rule (based on matrix) | XD |
| OL | Rectangle/Same row/column rule (based on matrix) | NA |
| DX | Rectangle/Same row/column rule (based on matrix) | BE |

**Encrypted output:** `BMODZBXDNABE...` (continues based on full input)

## Decrypt Process (Example)

Use:
- Key: `PLAYFAIREXAMPLE`
- Mode: `d`
- Cipher text: output from encryption

| Pair | Reverse Rule | Plain Pair |
|---|---|---|
| BM | Same matrix rule in decrypt direction | HI |
| OD | Same matrix rule in decrypt direction | DE |
| ZB | Same matrix rule in decrypt direction | TH |
| XD | Same matrix rule in decrypt direction | EG |
| NA | Same matrix rule in decrypt direction | OL |
| BE | Same matrix rule in decrypt direction | DX |

**Decrypted output:** original text (with Playfair padding/format rules applied).

## Follow on YouTube

🎥 [DeveloperXgmaer](https://www.youtube.com/@developerXgmaer)
