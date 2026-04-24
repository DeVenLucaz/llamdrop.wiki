# Model Catalog

llamdrop uses a two-layer model system. The verified catalog (`models.json`) is the safe default. Live HuggingFace search gives you access to everything else.

---

## Layer 1 — Verified Catalog

Every model in the verified catalog has been:

- Personally tested on real low-RAM hardware
- Confirmed downloadable from HuggingFace without login or account
- Assigned accurate RAM requirements from real observation (not estimated from file size)
- Licensed for free use (Apache 2.0, MIT, or equivalent)

llamdrop shows only the models your device can currently run, based on available RAM at launch time.

---

## Tier 1 — Ultra Low RAM (1.5–3 GB available)

| Model | Params | Min RAM | Best For | Notes |
|---|---|---|---|---|
| SmolLM2 135M | 135M | 500 MB | Quick Q&A, basic tasks | Extremely fast. Very limited reasoning. |
| SmolLM2 360M | 360M | 800 MB | Basic chat | Small and fast. Good for very constrained devices. |
| Qwen2.5 0.5B | 500M | 800 MB | General chat, basic Q&A | Surprisingly capable for its size. Best Tier 1 quality. |

**Recommended for Tier 1:** Qwen2.5 0.5B — best quality-to-RAM ratio at this tier.

---

## Tier 2 — Standard (3–5 GB available)

| Model | Params | Min RAM | Best For | Notes |
|---|---|---|---|---|
| Qwen2.5 1.5B | 1.5B | 1.5 GB | General chat, coding help | Best balance of quality and RAM. Recommended default for most phones. |
| Qwen2.5 Coder 1.5B | 1.5B | 2.0 GB | Code generation, debugging | Fine-tuned specifically for coding tasks. |
| Llama 3.2 1B | 1B | 1.6 GB | General chat, fast responses | Meta's 1B. Lightweight and responsive. |
| DeepSeek R1 Distill 1.5B | 1.5B | 2.0 GB | Reasoning, step-by-step tasks | Distilled reasoning model. Noticeably better at multi-step problems. |
| Gemma 2 2B | 2B | 3.0 GB | General chat, coding | Google's 2B model. Good general-purpose performance. |

**Recommended for Tier 2:** Qwen2.5 1.5B Q4_K_M — the default suggestion for phones with 6–8GB total RAM.

---

## Tier 3 — Better Hardware (5–7 GB available)

| Model | Params | Min RAM | Best For | Notes |
|---|---|---|---|---|
| Llama 3.2 3B | 3B | 4.0 GB | General chat, reasoning | Significant quality jump from 1.5B models. |
| Qwen2.5 3B | 3B | 4.0 GB | Multilingual, general chat | Excellent for non-English users. Strong multilingual support. |
| Phi-3.5 Mini 3.8B | 3.8B | 4.5 GB | Coding, reasoning | Microsoft's updated Phi-3. Strong at structured reasoning and code. |
| Mistral 7B v0.3 | 7B | 5.0 GB | General, creative writing | Best overall quality in catalog. Needs 8GB+ total RAM. |

**Recommended for Tier 3:** Qwen2.5 3B if you need multilingual support; Mistral 7B if you have the RAM and want the best output quality.

---

## Quantization Explained (Simply)

Quantization is a technique that compresses a model to use less RAM, at a small cost to quality. llamdrop picks the right level for your device automatically — you don't need to choose.

| Level | RAM usage | Quality | When llamdrop uses it |
|---|---|---|---|
| Q4_K_M | Standard | Best | When you have enough free RAM |
| Q2_K | Lower | Acceptable | When RAM is tight but the model would otherwise be marginal |

If you want to understand more, see the [HuggingFace GGUF documentation](https://huggingface.co/docs/hub/gguf).

---

## Layer 2 — Live HuggingFace Search

Select **Search HuggingFace** from the main menu to search any GGUF model on HuggingFace directly. llamdrop will:

- Fetch search results live
- Estimate RAM requirements from file size and quantization
- Mark results clearly as **unverified**

Use this if you want to try a model not in the verified catalog. Be aware that unverified models may crash, behave unexpectedly, or require more RAM than estimated. This feature is for users who want to explore beyond the curated list.

---

## The `models.json` Format

The catalog is stored in `models.json` in the repo root. Community members can add new models via pull request. Each entry structure:

```json
{
  "name": "Qwen2.5 1.5B",
  "params": "1.5B",
  "hf_repo": "Qwen/Qwen2.5-1.5B-Instruct-GGUF",
  "tier": 2,
  "variants": {
    "Q4_K_M": { "size_gb": 1.0, "min_ram_gb": 1.5 },
    "Q2_K":   { "size_gb": 0.7, "min_ram_gb": 1.0 }
  },
  "best_for": ["general chat", "coding help"],
  "confirmed_devices": ["Dimensity 800U", "Snapdragon 680"],
  "verified": true,
  "license_allows_free_use": true,
  "notes": "Best balance of quality and RAM. Recommended default for most phones."
}
```

To add a model you've tested, see [Contributing](Contributing).
