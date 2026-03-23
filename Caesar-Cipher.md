# Caesar Cipher

<p align="center">
	<img src="https://capsule-render.vercel.app/api?type=waving&color=1f6feb&height=140&section=header&text=Caesar%20Cipher&fontSize=34&fontColor=ffffff" alt="Caesar Cipher Banner" />
</p>

<p align="center">
	<img width="26" src="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.5.2/svgs/solid/font.svg" alt="Font Icon" />
	&nbsp;
	<img width="26" src="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.5.2/svgs/solid/key.svg" alt="Key Icon" />
	&nbsp;
	<img width="26" src="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.5.2/svgs/solid/lock.svg" alt="Lock Icon" />
</p>

<p align="center"><sub>Icon style from Font Awesome (<b>React Icons fa set compatible</b>)</sub></p>

![Type](https://img.shields.io/badge/Type-Substitution-blue)
![Key](https://img.shields.io/badge/Key-Integer-orange)

## Try This Input/Output (Quick Lab)

| Mode | Input | Key | Output |
|---|---|---:|---|
| Encrypt | HELLO | 3 | KHOOR |
| Decrypt | KHOOR | 3 | HELLO |

## Overview

Caesar Cipher shifts each letter by a fixed number of positions in the alphabet.

## Inputs

- Plain text
- Shift value (integer)

## Run

```bash
python3 CeaserCipher.py
```

## Example

| Input | Shift | Output |
|---|---:|---|
| HELLO | 3 | KHOOR |

## Features

- Encryption and decryption mode
- Character-wise output table
- Non-alphabet characters preserved

## Encrypt Process (Example)

Input text: `HELLO`  
Shift key: `3`

| Position | Plain | Shift | Cipher |
|---:|---|---:|---|
| 1 | H | +3 | K |
| 2 | E | +3 | H |
| 3 | L | +3 | O |
| 4 | L | +3 | O |
| 5 | O | +3 | R |

**Encrypted output:** `KHOOR`

## Decrypt Process (Example)

Cipher text: `KHOOR`  
Shift key: `3`

| Position | Cipher | Shift | Plain |
|---:|---|---:|---|
| 1 | K | -3 | H |
| 2 | H | -3 | E |
| 3 | O | -3 | L |
| 4 | O | -3 | L |
| 5 | R | -3 | O |

**Decrypted output:** `HELLO`

## Follow on YouTube

🎥 [DeveloperXgmaer](https://www.youtube.com/@developerXgmaer)
