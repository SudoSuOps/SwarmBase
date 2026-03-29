# SwarmBase — Base Model Vault

**Uncompromised. Auditable. Reproducible.**

SwarmBase holds the base models that power the SwarmOS validation chain. No fine-tuned models. No custom builds. No compromised weights. Every model in this vault is a publicly available, unmodified base model from its original publisher.

---

## Policy

```
SwarmOS runs on BASE MODELS ONLY in the validation chain.

The judge thinks (9B base). The recorder writes (2B base).
You don't hire a lawyer to fill out the deed at the courthouse.

Any model that has been fine-tuned, LoRA-adapted, merged, or
otherwise modified from its original published weights is
EXCLUDED from the validation chain. Period.
```

---

## Active Models (Production)

| Role | Model | Size | Quant | Source | SHA256 |
|------|-------|------|-------|--------|--------|
| **Judge** | Qwen3.5-9B | 5.3GB | Q4_K_M | [Qwen/Qwen3.5-9B](https://huggingface.co/Qwen/Qwen3.5-9B) | See manifest |
| **Recorder** | Qwen3.5-2B | 1.2GB | Q4_K_M | [Qwen/Qwen3.5-2B](https://huggingface.co/Qwen/Qwen3.5-2B) | See manifest |

## Vault (Available)

| Model | Size | Quant | Purpose |
|-------|------|-------|---------|
| Qwen3.5-27B | 16GB | Q4_K_M | Heavy judge (not in production) |
| Qwen3.5-27B | 27GB | Q8_0 | Reference / evaluation |
| Qwen3.5-9B | 5.3GB | Q4_K_M | **Production judge** |
| Qwen3.5-4B-base | 2.6GB | Q4_K_M | Available for edge judge |
| Qwen3.5-2B | 1.2GB | Q4_K_M | **Production recorder** |
| Qwen3.5-0.8B | 508MB | Q4_K_M | Micro edge recorder |
| Qwen2.5-7B-Instruct | 4.4GB | Q4_K_M | Legacy reference |

---

## Why Base Models Only

1. **Uncompromised** — No fine-tuning bias. No domain opinion baked into weights. The model evaluates pairs on general intelligence, not trained preference.

2. **Reproducible** — Anyone can download the same base model from HuggingFace and verify our results. The weights are public. The prompts are in SwarmOS. The chain has the receipts.

3. **Auditable** — When a client challenges a verdict, we show: the base model ID, the system prompt, the input, and the output. No hidden fine-tuning that could have biased the score.

4. **Warranty** — SwarmOS flight sheet terms state: *"All verdicts rendered by uncompromised base models. No fine-tuned bias. No model opinion. Deterministic protocol."* Using base models is not a choice — it's the warranty.

---

## Fleet Deployment

```
SWARMRAILS (primary rig):
  RTX PRO 6000 (96GB):  12× Qwen3.5-9B-Q4  → judges
  RTX PRO 4500 (32GB):   1× Qwen3.5-2B-Q4  → recorder
  Xeon w9-3475X (AMX):   5× Qwen3.5-2B-Q4  → recorders (CPU)

WHALE (192.168.0.99):
  RTX 3090 Ti (24GB):    1× Qwen3.5-2B-Q4  → recorder

JETSON (192.168.0.79):
  Orin Nano (8GB):       1× Qwen3.5-2B-Q4  → recorder (edge)
```

---

## Measured Performance

```
ALGO: validate-finance (Epoch 2, 2026-03-29)

Judge (9B base):     86 verdicts/min per 12 instances
Recorder (2B base):  196 deeds/min across 8 instances
Cost to mint:        $0.0001/deed
System power:        862W (full fleet)
```

---

## Model Provenance

All models are GGUF quantizations of publicly available HuggingFace models:

- **Publisher:** Alibaba Cloud (Qwen team)
- **License:** Apache 2.0
- **Quantization:** llama.cpp (Q4_K_M, Q8_0)
- **Verification:** SHA256 checksums in `manifest.json`

No modifications to weights. No LoRA merges. No post-training.

---

*SwarmBase — the vault is clean. The chain is uncompromised.*

*Swarm & Bee — Defendable Commercial Compute Intelligence Refinery*
