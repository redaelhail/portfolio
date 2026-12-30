---
title: "What If Language Is Just a Signal?"
description: "Exploring what happens when you treat tokenized text as a 1D signal and apply an FFT low-pass filter."
date: 2026-12-23T23:09:35+01:00
draft: false
tags: [Signal Processing, Machine Learning, NLP, FFT]
cover:
  image: "cover.png"
  alt: "Editorial visualization of a 133-word topic signal transitioning from cooking (-1) to space (+1), smoothed by an FFT low-pass filter (k ≤ 3) that preserves context across periodic 'pulse' interruptions."
  caption: "Low-pass FFT filtering (k ≤ 3) smooths out periodic interruptions while preserving the underlying topic transition."
  relative: true
---

![What If Language Is Just a Signal? — Low-pass FFT filtering visualization](cover.png)

Every now and then you have a random idea that turns out to be real math.

Mine was simple: **once text is tokenized into a sequence, it looks like a signal.** A song is a list of numbers over time. Text is a list of words over position. What happens if you run frequency analysis (FFT) on language—and let frequencies act like attention?

Think of it like music:
- **Broad topics** change slowly → **low frequency** (the bassline).
- **Specific details and interruptions** change quickly → **high frequency** (the hi-hat).

## How It Works (Step by Step)

**Step 1: Start with text**  
I joined a cooking paragraph and a space paragraph (133 words total), and dropped the word `"pulse"` every 16 words:

```text
0: pulse, 1: fresh, 2: garlic, ... 62: peel, 63: bake, 64: pulse, 65: dough, ...
69: crust, 70: launch, 71: giant, ...
```

**Step 2: Turn each word into a number (a signal)**  
An FFT can only read numbers, not words. So I mapped each word to:
- `-1.0` if it's a cooking word
- `+1.0` if it's a space word
- ` 0.0` if it's neutral (like `"pulse"`)

Note that **raw token IDs don't work**: when I tested shuffled, arbitrary word IDs, the FFT just saw static noise (`16.3%` low / `33.0%` mid / `50.7%` high).

**Step 3: Run the FFT (split into waves)**  
The FFT breaks that list of 133 numbers into simple sine waves from slowest to fastest:
- **Slow waves** (`k = 1, 2, 3`) curve gently across the whole text.
- **Fast waves** (`k = 10+`) wiggle quickly between neighboring words.

On the topic signal, **89.9%** of the energy sat in the slow waves.

**Step 4: Delete the fast waves (low-pass filter)**  
I set all fast waves (`k > 3`) to `0`, keeping only the 3 slowest waves.

**Step 5: Convert back to numbers (inverse FFT)**  
Turning those 3 slow waves back into numbers produces a smooth curve:

| Pos | Word | Raw `topic` | After low-pass filter | Meaning |
| ---: | :--- | ---: | ---: | :--- |
| 62 | `peel` | `-1.0` | **`-0.73`** | clearly cooking |
| 63 | `bake` | `-1.0` | **`-0.64`** | clearly cooking |
| 64 | `pulse` | `0.0` | **`-0.54`** | **blip ignored — still cooking!** |
| 65 | `dough` | `-1.0` | **`-0.44`** | clearly cooking |
| 69 | `crust` | `-1.0` | **` 0.00`** | exact topic boundary |
| 70 | `launch` | `+1.0` | **`+0.11`** | crosses into space |
| 71 | `giant` | `+1.0` | **`+0.22`** | clearly space |

Token-level topic accuracy jumped from **92.5% to 97.7%**. At word `64` (`pulse`), the raw signal forgot the topic for a moment—while the low-frequency wave **remembered the surrounding context**.

## Turns Out, This Is Real Research

I wasn't the first person to think of this:
- **FNet (Google Research, 2021)** replaced self-attention in BERT with a plain 2D Fourier transform and kept ~92–97% of the accuracy while running much faster.
- **RoPE (Rotary Position Embedding)**—used in most modern LLMs—encodes word positions as sine waves across different frequency bands.
- **Transformer studies** found that self-attention often behaves like a **low-pass filter**, smoothing meaning across tokens.

The one big limitation: sine waves blur things smoothly, so frequency mixing struggles with **exact recall** (like jumping straight to one variable name 10,000 tokens back), where attention still wins.

Still, it's a clean takeaway: **broad topics live in the low frequencies, and specifics live in the high ones.**
