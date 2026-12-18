# Dupix AI levels: download page

For computers with slow or no internet. Dupix normally downloads its AI level by itself, from **Settings → AI second look**. Use this page only if that is slow: download one level here, on any computer, then add it in Dupix.

1. Pick the level Dupix suggested in Settings (it checks your computer). If unsure, choose **AI Smart**.
2. Download **all** the files of that level. Big files come in parts (`.part1`, `.part2` …): download every part.
3. In Dupix: **Settings → AI second look → Add from files** on that level, and choose all the files together. Dupix joins the parts and checks every file's fingerprint, so a broken download is never used.

Your photos never leave your computer: these files let Dupix's AI run on it.

## AI Smart (1.6 GB)

Clears false blinks on things that are not faces: henna designs, patterns, hands. **Suits:** Most computers with 8 GB of memory or more.

| File | Size |
| --- | --- |
| [Qwen3VL-2B-Instruct-Q4_K_M.gguf](https://github.com/dupixpro-sys/dupix-models/releases/download/v1/Qwen3VL-2B-Instruct-Q4_K_M.gguf) | 1.1 GB |
| [mmproj-Qwen3VL-2B-Instruct-Q8_0.gguf](https://github.com/dupixpro-sys/dupix-models/releases/download/v1/mmproj-Qwen3VL-2B-Instruct-Q8_0.gguf) | 0.4 GB |

## AI Pro (3.0 GB)

Also tells a real blink from someone looking down. **Suits:** Macs with 16 GB or more; PCs with a 6 GB graphics card, or 32 GB of memory.

| File | Size |
| --- | --- |
| [Qwen3VL-4B-Instruct-Q4_K_M.gguf.part1](https://github.com/dupixpro-sys/dupix-models/releases/download/v1/Qwen3VL-4B-Instruct-Q4_K_M.gguf.part1) | 2.0 GB |
| [Qwen3VL-4B-Instruct-Q4_K_M.gguf.part2](https://github.com/dupixpro-sys/dupix-models/releases/download/v1/Qwen3VL-4B-Instruct-Q4_K_M.gguf.part2) | 0.5 GB |
| [mmproj-Qwen3VL-4B-Instruct-Q8_0.gguf](https://github.com/dupixpro-sys/dupix-models/releases/download/v1/mmproj-Qwen3VL-4B-Instruct-Q8_0.gguf) | 0.5 GB |

## AI Max (5.8 GB)

The most accurate. Also compares the top two frames of close bursts. **Suits:** Macs with 24 GB or more; PCs with an 8 GB graphics card and 16 GB of memory, or a 12 GB graphics card.

| File | Size |
| --- | --- |
| [Qwen3VL-8B-Instruct-Q4_K_M.gguf.part1](https://github.com/dupixpro-sys/dupix-models/releases/download/v1/Qwen3VL-8B-Instruct-Q4_K_M.gguf.part1) | 2.0 GB |
| [Qwen3VL-8B-Instruct-Q4_K_M.gguf.part2](https://github.com/dupixpro-sys/dupix-models/releases/download/v1/Qwen3VL-8B-Instruct-Q4_K_M.gguf.part2) | 2.0 GB |
| [Qwen3VL-8B-Instruct-Q4_K_M.gguf.part3](https://github.com/dupixpro-sys/dupix-models/releases/download/v1/Qwen3VL-8B-Instruct-Q4_K_M.gguf.part3) | 1.0 GB |
| [mmproj-Qwen3VL-8B-Instruct-Q8_0.gguf](https://github.com/dupixpro-sys/dupix-models/releases/download/v1/mmproj-Qwen3VL-8B-Instruct-Q8_0.gguf) | 0.8 GB |

## About these files

These are the Qwen3-VL models by the Qwen team at Alibaba Cloud, in GGUF form, published unchanged from [Hugging Face](https://huggingface.co/Qwen) under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0) (a copy, `LICENSE-Apache-2.0.txt`, is in the release with the files). Big files are split into parts only because GitHub takes files under 2 GiB; joined, each part set is byte-for-byte the original. Fingerprints (SHA-256) are in [files.json](files.json).

This repository holds only these model files, the download page and Dupix's signed list of AI levels ([levels.json](levels.json)). Dupix itself: [dupix.in](https://dupix.in).
