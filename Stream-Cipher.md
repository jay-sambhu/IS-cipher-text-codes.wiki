# Stream Cipher (XOR)

<p align="center">
	<img src="https://capsule-render.vercel.app/api?type=waving&color=dc2626&height=140&section=header&text=Stream%20Cipher%20(XOR)&fontSize=34&fontColor=ffffff" alt="Stream Cipher Banner" />
</p>

<p align="center">
	<img width="26" src="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.5.2/svgs/solid/wave-square.svg" alt="Wave Icon" />
	&nbsp;
	<img width="26" src="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.5.2/svgs/solid/code.svg" alt="Code Icon" />
	&nbsp;
	<img width="26" src="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.5.2/svgs/solid/lock.svg" alt="Lock Icon" />
</p>

<p align="center"><sub>Icon style from Font Awesome (<b>React Icons fa set compatible</b>)</sub></p>

![Type](https://img.shields.io/badge/Type-Stream%20Cipher-blue)
![Operation](https://img.shields.io/badge/Operation-XOR-red)

## Try This Input/Output (Quick Lab)

| Mode | Input | Key | Output |
|---|---|---|---|
| Encrypt | HELLO | KEY | bytes: `b'\\x03\\x00\\x15\\x07\\n'`, hex: `030015070a` |
| Decrypt | hex `030015070a` (same key stream) | KEY | HELLO |

## Overview

This implementation encrypts plaintext bytes using XOR with a repeated key stream.

## Inputs

- Text
- Non-empty key

## Run

```bash
python3 StreamCipher.py
```

## Features

- Byte-level XOR processing
- Encrypted output in bytes and hex
- Reversible decryption using the same key

## Encrypt Process (Example)

Input text: `HELLO`  
Key: `KEY`  
Repeated key stream: `KEYKE`

| Pos | Plain Char | Plain Byte | Key Char | Key Byte | XOR Result (Cipher Byte) |
|---:|---|---:|---|---:|---:|
| 1 | H | 72 | K | 75 | 3 |
| 2 | E | 69 | E | 69 | 0 |
| 3 | L | 76 | Y | 89 | 21 |
| 4 | L | 76 | K | 75 | 7 |
| 5 | O | 79 | E | 69 | 10 |

**Encrypted bytes:** `b'\\x03\\x00\\x15\\x07\\n'`  
**Encrypted hex:** `030015070a`

## Decrypt Process (Example)

Cipher bytes: `03 00 15 07 0A`  
Key stream: `KEYKE`

| Pos | Cipher Byte | Key Byte | XOR Result (Plain Byte) | Plain Char |
|---:|---:|---:|---:|---|
| 1 | 3 | 75 | 72 | H |
| 2 | 0 | 69 | 69 | E |
| 3 | 21 | 89 | 76 | L |
| 4 | 7 | 75 | 76 | L |
| 5 | 10 | 69 | 79 | O |

**Decrypted output:** `HELLO`

> [!IMPORTANT]
> This is educational and not suitable for modern production security.

## Follow on YouTube

🎥 [DeveloperXgmaer](https://www.youtube.com/@developerXgmaer)
