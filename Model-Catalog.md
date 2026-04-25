llamdrop uses a two-layer model system. The verified catalog is the safe default. Live HuggingFace search gives access to everything else.

---

## Layer 1 — Verified Catalog

Every model in the verified catalog has been:
- Tested on real low-RAM hardware
- Confirmed downloadable from HuggingFace without login
- Assigned accurate RAM requirements
- Licensed for free use (Apache 2.0, MIT, or equivalent)
- Given a `prompt_format` field so the correct chat template is used automatically

llamdrop shows only models your device can currently run, based on available RAM at launch time.

---

## Tier 1 — Ultra Low RAM (under 2GB available)

| Model | Params | Min RAM | Best For |
|---|---|---|---|
| SmolLM2 135M | 135M | 0.5GB | Ultra-fast, basic Q&A |
| SmolLM2 360M | 360M | 0.8GB | Basic chat |
| Qwen2.5 0.5B | 500M | 1.0GB | General chat — best Tier 1 quality |
| TinyLlama 1.1B | 1.1B | 1.2GB | Lightweight chat, fast replies |
| SmolLM2 1.7B | 1.7B | 1.8GB | Chat, summarization — HuggingFace's best small model |

**Recommended for Tier 1:** Qwen2.5 0.5B or SmolLM2 1.7B

---

## Tier 2 — Standard (2–4GB available)

| Model | Params | Min RAM | Best For |
|---|---|---|---|
| Qwen2.5 1.5B | 1.5B | 2.0GB | General chat, coding — recommended default |
| Qwen2.5 Coder 1.5B | 1.5B | 2.0GB | Code generation, debugging |
| Llama 3.2 1B | 1B | 1.6GB | Fast general chat |
| DeepSeek R1 Distill 1.5B | 1.5B | 2.0GB | Step-by-step reasoning, math |
| Gemma 2 2B | 2B | 3.0GB | General chat, reasoning |
| Phi-3 Mini 3.8B | 3.8B | 3.5GB | Coding, reasoning, math |
| Aya Expanse 8B Q2 | 8B | 3.8GB | **Hindi, Marathi, Arabic**, 100+ languages |

**Recommended for Tier 2:** Qwen2.5 1.5B Q4_K_M for most phones. Aya Expanse for Indian/multilingual users.

---

## Tier 3 — Better Hardware (4GB+ available)

| Model | Params | Min RAM | Best For |
|---|---|---|---|
| Llama 3.2 3B | 3B | 4.0GB | General chat, reasoning |
| Qwen2.5 3B | 3B | 4.0GB | Multilingual, general chat |
| Qwen2.5 Coder 3B | 3B | 4.0GB | Code generation, review |
| Phi-3.5 Mini 3.8B | 3.8B | 4.5GB | Complex reasoning, coding |
| DeepSeek R1 7B Q2 | 7B | 5.0GB | Advanced reasoning, problem solving |
| Mistral 7B v0.3 | 7B | 5.5GB | Best overall quality in catalog |

**Recommended for Tier 3:** Qwen2.5 3B for multilingual; Mistral 7B for best quality if RAM allows.

---

## Prompt Formats

Each model uses a specific chat template. llamdrop auto-detects this from `models.json` — no manual setup needed.

| Format | Models |
|---|---|
| ChatML | Qwen, SmolLM2, TinyLlama, DeepSeek R1 1.5B, Aya |
| Llama3 | Llama 3.2 1B/3B, Mistral 7B, DeepSeek R1 7B |
| Gemma | Gemma 2 2B |
| Phi3 | Phi-3 Mini, Phi-3.5 Mini |

---

## Quantization

llamdrop picks the right level for your device automatically.

| Level | Quality | When used |
|---|---|---|
| Q5_K_M | Best | Plenty of RAM available |
| Q4_K_M | Very good | Standard — most devices |
| Q2_K | Acceptable | RAM is tight |

---

## Layer 2 — Live HuggingFace Search

Select **Search HuggingFace** from the menu to search any GGUF model. llamdrop estimates RAM from file size and quantization. Results are clearly marked **unverified** — use this for models not in the catalog.

---

## Adding a Model to the Catalog

Open a Pull Request editing `models.json`. Each entry needs:

```json
{
  "id": "model-id",
  "name": "Display Name",
  "tier": 2,
  "hf_repo": "org/repo-name-GGUF",
  "prompt_format": "chatml",
  "best_for": "what it's good at",
  "languages": ["english"],
  "license": "Apache 2.0",
  "verified": true,
  "variants": {
    "Q4_K_M": {"filename": "model-q4_k_m.gguf", "download_size_gb": 1.0, "min_ram_gb": 2.0}
  }
}
```

See [Contributing](Contributing) for full guidelines.
