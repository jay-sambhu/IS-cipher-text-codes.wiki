# Vigenère Cipher

<p align="center">
	<img src="https://capsule-render.vercel.app/api?type=waving&color=16a34a&height=140&section=header&text=Vigen%C3%A8re%20Cipher&fontSize=34&fontColor=ffffff" alt="Vigenere Cipher Banner" />
</p>

<p align="center">
	<img width="26" src="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.5.2/svgs/solid/font.svg" alt="Text Icon" />
	&nbsp;
	<img width="26" src="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.5.2/svgs/solid/key.svg" alt="Key Icon" />
	&nbsp;
	<img width="26" src="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.5.2/svgs/solid/repeat.svg" alt="Repeat Icon" />
</p>

<p align="center"><sub>Icon style from Font Awesome (<b>React Icons fa set compatible</b>)</sub></p>

![Type](https://img.shields.io/badge/Type-Polyalphabetic-blue)
![Key](https://img.shields.io/badge/Key-Word-green)

## Try This Input/Output (Quick Lab)

| Mode | Input | Key | Output |
|---|---|---|---|
| Encrypt | ATTACKATDAWN | LEMON | LXFOPVEFRNHR |
| Decrypt | LXFOPVEFRNHR | LEMON | ATTACKATDAWN |

## Overview

Vigenère applies Caesar-style shifts using a repeating alphabetic key.

## Inputs

- Text
- Alphabetic key

## Run

```bash
python3 VigenereCipher.py
```

## Features

- Expanded key generation per character
- Encryption and decryption modes
- Vigenère square (Tabula Recta) display
- Per-character output table

## Encrypt Process (Example)

Input text: `ATTACKATDAWN`  
Key: `LEMON`  
Expanded key: `LEMONLEMONLE`

| Pos | Plain | Key | Calculation | Cipher |
|---:|---|---|---|---|
| 1 | A | L | (0 + 11) mod 26 | L |
| 2 | T | E | (19 + 4) mod 26 | X |
| 3 | T | M | (19 + 12) mod 26 | F |
| 4 | A | O | (0 + 14) mod 26 | O |
| 5 | C | N | (2 + 13) mod 26 | P |
| 6 | K | L | (10 + 11) mod 26 | V |
| 7 | A | E | (0 + 4) mod 26 | E |
| 8 | T | M | (19 + 12) mod 26 | F |
| 9 | D | O | (3 + 14) mod 26 | R |
| 10 | A | N | (0 + 13) mod 26 | N |
| 11 | W | L | (22 + 11) mod 26 | H |
| 12 | N | E | (13 + 4) mod 26 | R |

**Encrypted output:** `LXFOPVEFRNHR`

## Decrypt Process (Example)

Cipher text: `LXFOPVEFRNHR`  
Key: `LEMON`  
Expanded key: `LEMONLEMONLE`

| Pos | Cipher | Key | Calculation | Plain |
|---:|---|---|---|---|
| 1 | L | L | (11 - 11 + 26) mod 26 | A |
| 2 | X | E | (23 - 4 + 26) mod 26 | T |
| 3 | F | M | (5 - 12 + 26) mod 26 | T |
| 4 | O | O | (14 - 14 + 26) mod 26 | A |
| 5 | P | N | (15 - 13 + 26) mod 26 | C |
| 6 | V | L | (21 - 11 + 26) mod 26 | K |
| 7 | E | E | (4 - 4 + 26) mod 26 | A |
| 8 | F | M | (5 - 12 + 26) mod 26 | T |
| 9 | R | O | (17 - 14 + 26) mod 26 | D |
| 10 | N | N | (13 - 13 + 26) mod 26 | A |
| 11 | H | L | (7 - 11 + 26) mod 26 | W |
| 12 | R | E | (17 - 4 + 26) mod 26 | N |

**Decrypted output:** `ATTACKATDAWN`

## Follow on YouTube

🎥 [DeveloperXgmaer](https://www.youtube.com/@developerXgmaer)
