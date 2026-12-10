llamdrop uses a two-layer model system. The **26-model curated catalog** (`models.json`) is the safe default filtered to your hardware tier and live RAM. **Live HuggingFace search** gives access to any public GGUF repository or direct URL.

---

## Layer 1 — Curated Catalog (`models.json`)

Every model in `models.json` includes:
- Direct HuggingFace GGUF repository info (no login or API key required)
- Observed `min_ram_gb` per quantization variant
- Tier bounds (`tier`, `min_tier`, `max_tier`), `provider`, and `categories` (`chat`, `coding`, `reasoning`, `multilingual`, `fast`, `math`)
- `prompt_format` (`chatml`, `llama3`, `gemma`, or `phi3`) for automatic template matching

llamdrop automatically hides models outside your hardware tier and available RAM at launch. Use `[C]` (Category), `[P]` (Provider), or `[U]` (Unhide Unsupported) in the browser to filter or expand the list.

---

## Device Tiers (`modules/specs.py`)

| Tier | Device RAM | Typical Devices |
|---|---|---|
| Micro | `< 2 GB` | Entry-level phones, minimal Linux VMs |
| Low | `2 – 4 GB` | Budget Android phones, Raspberry Pi 4 (4GB) |
| Low-Mid | `4 – 6 GB` | Mid-range phones, older laptops |
| Mid | `6 – 12 GB` | 8GB+ Android phones, Raspberry Pi 5 (8GB), mainstream laptops |
| High | `12 GB+` | Flagship phones, 12–24GB Linux laptops & desktops |

---

## Tier 1 / Micro (`< 2 GB` RAM) — 6 Models

| Model | Provider | Min RAM | Prompt Format | Best For |
|---|---|---|---|---|
| SmolLM2 135M | HuggingFace | 0.5 GB | `chatml` | Ultra-fast replies, simple Q&A |
| SmolLM2 360M | HuggingFace | 0.8 GB | `chatml` | Basic lightweight chat |
| Gemma 3 1B | Google | 0.9 GB | `gemma` | Fast chat, lightweight tasks |
| Qwen3 0.6B | Alibaba | 1.0 GB | — (`/think` mode) | Basic tasks and lightweight reasoning on budget devices |
| Qwen3 1.7B | Alibaba | 1.2 GB | `chatml` | Smart fast chat — stronger than 2.5 at similar size |
| SmolLM2 1.7B | HuggingFace | 1.3 GB | `chatml` | Chat, summarization, instruction following |

**Recommended for Micro:** `Qwen3 0.6B` (`< 2 GB` devices) or `Qwen3 1.7B` / `SmolLM2 1.7B` when RAM allows.

---

## Tier 2 / Low (`2–4 GB` RAM) — 8 Models

| Model | Provider | Min RAM | Prompt Format | Best For |
|---|---|---|---|---|
| Llama 3.2 1B | Meta | 1.0 GB | `llama3` | General chat, instruction following |
| Qwen2.5 1.5B | Alibaba | 1.5 GB | `chatml` | General chat, coding help, reasoning |
| Qwen2.5 Coder 1.5B | Alibaba | 2.0 GB | `chatml` | Writing and explaining code |
| DeepSeek R1 Distill 1.5B | Alibaba | 2.0 GB | `chatml` | Step-by-step reasoning, math, logic |
| Phi-4 Mini 3.8B | Microsoft | 2.0 GB | `phi3` | Compact reasoning, coding, and math |
| Qwen3 4B | Alibaba | 2.0 GB | `chatml` | Strong reasoning, coding, and chat under 3–4 GB |
| Gemma 3 4B | Google | 2.1 GB | `gemma` | High-quality chat, reasoning, multilingual |
| Aya Expanse 8B | Cohere | 3.8 GB | `chatml` | Multilingual chat — Hindi, Marathi, Arabic, 100+ languages (`Q2_K`) |

**Recommended for Low:** `Qwen2.5 1.5B` or `Qwen3 1.7B` / `Phi-4 Mini 3.8B`.

---

## Tier 3 / Low-Mid (`4–6 GB` RAM) — 6 Models

| Model | Provider | Min RAM | Prompt Format | Best For |
|---|---|---|---|---|
| SmolLM3 3B | HuggingFace | 1.6 GB | `chatml` | Multilingual chat, reasoning, long context |
| Llama 3.2 3B | Meta | 1.6 GB | `llama3` | General purpose, writing, analysis |
| Qwen2.5 3B | Alibaba | 1.6 GB | `chatml` | Advanced chat, coding, multilingual |
| Mistral 7B v0.3 | Mistral | 3.8 GB | `llama3` | High-quality responses, writing, analysis |
| Qwen2.5 Coder 3B | Alibaba | 4.0 GB | `chatml` | Code generation, debugging, review |
| DeepSeek R1 Distill 7B | DeepSeek | 4.0 GB | `llama3` | Advanced reasoning, math, problem solving |

**Recommended for Low-Mid:** `Phi-4 Mini 3.8B`, `Qwen2.5 3B`, or `Mistral 7B v0.3` depending on live free RAM.

---

## Tier 4 / Mid & High (`6–12 GB` and `12 GB+` RAM) — 6 Models

| Model | Provider | Min RAM | Prompt Format | Best For |
|---|---|---|---|---|
| Llama 3.1 8B | Meta | 6.5 GB | `llama3` | General purpose, writing, analysis |
| Qwen2.5 7B | Alibaba | 6.5 GB | `chatml` | Multilingual, coding, strong reasoning |
| Qwen2.5 Coder 7B | Alibaba | 6.5 GB | `chatml` | Code generation, debugging, code review |
| Qwen3 8B | Alibaba | 7.0 GB | `chatml` | Strong mid-range reasoning, coding, multilingual |
| Mistral NeMo 12B | Mistral | 7.5 GB | `llama3` | Long context, writing, analysis |
| Gemma 3 12B | Google | 9.5 GB | `gemma` | High-quality chat, reasoning, multilingual |

Devices in the **High (`12 GB+`)** tier also see all `low_mid–high` and `mid–high` catalog models at higher quantizations (`Q6_K` / `Q8_0`), and can pull larger GGUFs via **Search HuggingFace**.

---

## Multilingual Models & UI Languages

- **Multilingual models in catalog:** `Aya Expanse 8B` (100+ languages incl. Hindi, Marathi, Arabic), `Qwen3` series, `Qwen2.5` series, `SmolLM3 3B`, `Gemma 3` series
- **Built-in UI languages (`modules/i18n.py`):** English, Hindi, Spanish, Portuguese, Arabic

---

## Prompt Formats

llamdrop matches `prompt_format` from `models.json` automatically (falling back cleanly to `chatml`):

| Format | Representative Models |
|---|---|
| `chatml` | Qwen3 / Qwen2.5 series, SmolLM2 / SmolLM3, DeepSeek R1 Distill 1.5B, Aya Expanse 8B |
| `llama3` | Llama 3.1 / 3.2, Mistral 7B v0.3, Mistral NeMo 12B, DeepSeek R1 Distill 7B |
| `gemma` | Gemma 3 (1B / 4B / 12B) |
| `phi3` | Phi-4 Mini 3.8B |

---

## Quantization Selection

`smart_pick_variant()` in `modules/downloader.py` re-checks live free RAM (`avail_ram - 0.4 GB`) at download time and selects the highest-quality fitting variant in order:

`Q8_0` → `Q6_K` → `Q5_K_M` → `Q5_K_S` → `Q5_K` → `Q4_K_M` → `Q4_K_S` → `Q4_K` → `Q3_K_M` → `Q3_K` → `IQ3_M` → `IQ2_M` → `Q2_K`

> **Note:** `IQ` quants (`IQ2_M`, `IQ3_M`, etc.) automatically force `--n-gpu-layers 0` (CPU only) in `modules/launcher.py` because they are incompatible with Vulkan compute paths.

---

## Layer 2 — Live HuggingFace Search & Direct URLs

Select **Search HuggingFace** from the main menu to search trending GGUF repos or paste a direct HuggingFace URL (`https://huggingface.co/<owner>/<repo>/resolve/main/<file>.gguf`). URLs and repository IDs are validated by `modules/validation.py`, and results are clearly labeled **unverified** with RAM estimated from quantization size.

---

## Adding a Model to `models.json`

Open a Pull Request editing `models.json` in the main repository:

```json
{
  "id": "model-id",
  "name": "Display Name",
  "tier": 2,
  "min_tier": "low",
  "max_tier": "high",
  "provider": "Alibaba",
  "categories": ["chat", "reasoning"],
  "hf_repo": "org/repo-name-GGUF",
  "prompt_format": "chatml",
  "best_for": "What this model excels at",
  "languages": ["english"],
  "license": "Apache 2.0",
  "verified": true,
  "note": "Optional test notes",
  "variants": {
    "Q4_K_M": {
      "filename": "model-q4_k_m.gguf",
      "download_size_gb": 1.0,
      "min_ram_gb": 2.0
    }
  }
}
```

See [Contributing](Contributing) for testing checklists and PR guidelines.
