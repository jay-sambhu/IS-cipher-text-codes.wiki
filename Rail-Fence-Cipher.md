# Rail Fence Cipher

<p align="center">
	<img src="https://capsule-render.vercel.app/api?type=waving&color=f59e0b&height=140&section=header&text=Rail%20Fence%20Cipher&fontSize=34&fontColor=ffffff" alt="Rail Fence Cipher Banner" />
</p>

<p align="center">
	<img width="26" src="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.5.2/svgs/solid/route.svg" alt="Route Icon" />
	&nbsp;
	<img width="26" src="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.5.2/svgs/solid/arrows-up-down-left-right.svg" alt="Path Icon" />
	&nbsp;
	<img width="26" src="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.5.2/svgs/solid/shuffle.svg" alt="Shuffle Icon" />
</p>

<p align="center"><sub>Icon style from Font Awesome (<b>React Icons fa set compatible</b>)</sub></p>

![Type](https://img.shields.io/badge/Type-Transposition-blue)
![Parameter](https://img.shields.io/badge/Parameter-Rails-orange)

## Try This Input/Output (Quick Lab)

| Mode | Input | Rails | Output |
|---|---|---:|---|
| Encrypt | WEAREDISCOVEREDFLEEATONCE | 3 | WECRLTEERDSOEEFEAOCAIVDEN |
| Decrypt | WECRLTEERDSOEEFEAOCAIVDEN | 3 | WEAREDISCOVEREDFLEEATONCE |

## Overview

Rail Fence writes text in a zig-zag pattern across rails, then reads row-wise.

## Inputs

- Text
- Rails count (`>= 2`)

## Run

```bash
python3 RailfnceCipher.py
```

## Features

- Zig-zag path generation
- Matrix-based encryption/decryption
- Rail index shown in output table

## Encrypt Process (Example)

Input text: `WEAREDISCOVEREDFLEEATONCE`  
Rails: `3`

Zig-zag rail placement (indices shown conceptually):

| Rail 1 | Rail 2 | Rail 3 |
|---|---|---|
| W . . . E . . . C . . . R . . . L . . . T . . . E | . E . R . D . S . O . E . E . F . E . A . O . C . | . . A . . . I . . . V . . . D . . . E . . . N . . |

Read row by row to get cipher:

**Encrypted output:** `WECRLTEERDSOEEFEAOCAIVDEN`

## Decrypt Process (Example)

Cipher text: `WECRLTEERDSOEEFEAOCAIVDEN`  
Rails: `3`

| Step | Action |
|---:|---|
| 1 | Mark zig-zag path positions using `*` |
| 2 | Fill cipher letters row-wise into marked positions |
| 3 | Traverse zig-zag path to rebuild original text |

**Decrypted output:** `WEAREDISCOVEREDFLEEATONCE`

## Follow on YouTube

🎥 [DeveloperXgmaer](https://www.youtube.com/@developerXgmaer)
