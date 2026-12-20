[Home](https://github.com/theomgdev/OdyssNet/wiki/Home)　/　[Türkçe](https://github.com/theomgdev/OdyssNet/wiki/Alignment-TR)　/　[OdyssNet ↗](https://theomgdev.github.io/OdyssNet/)

# SFT, DPO and GRPO

Use the student from [Language models and distillation](https://github.com/theomgdev/OdyssNet/wiki/Language). Each sequence starts cold so information from the previous prompt cannot influence the next score. By default the knowledge table stays frozen. A changing core can still change what the model says.

| Objective | What to supply | What to inspect |
|---|---|---|
| SFT | instructions with answers | held-out answer NLL, lower is better |
| DPO | same prompt, chosen and rejected completions | preference accuracy and margin |
| GRPO | prompts and a scoring function | reward, divergence and actual samples |

## Chain the checkpoints explicitly

These example commands download datasets. GRPO also needs the teacher for scoring. Start with `python examples/advanced/convergence_alignment.py` for a small synthetic task instead of downloading the instruction data.

```sh
python examples/advanced/experiment_distill.py --mode sft --run runs/qwen --sft-data HuggingFaceH4/ultrachat_200k --split train_sft --steps 1000
python examples/advanced/experiment_distill.py --mode dpo --run runs/qwen --weights runs/qwen/aligned_sft.pt --pairs trl-lib/ultrafeedback_binarized --steps 500
python examples/advanced/experiment_distill.py --mode grpo --run runs/qwen --weights runs/qwen/aligned_dpo.pt --steps 60
python examples/advanced/experiment_distill.py --mode gen --run runs/qwen --weights runs/qwen/aligned_grpo.pt --prompt "Explain why the sky looks blue."
```

SFT masks prompt tokens so the answer drives the loss. DPO keeps `sft_weight=1.0` by default to anchor shared tokens when two completions overlap. GRPO scores multiple samples for the same prompt. If you change sampling, verify that rescoring the same sequence gives the same log probabilities. A different context or cache changes the policy being evaluated.

In the documented run, answer NLL moved from 6.80 to 4.64, preference accuracy from 0.50 to 0.55 and mean teacher log probability from −14.4 to −8.0. These are three different objectives. Read [stage-by-stage samples](https://github.com/theomgdev/OdyssNet/blob/main/research/runs/2026-12-19-samples.md) alongside [the protocol](https://github.com/theomgdev/OdyssNet/blob/main/research/runs/2026-12-19-qwen3.5-distillation.md).

---

← [Language models and distillation](https://github.com/theomgdev/OdyssNet/wiki/Language)　·　[Vision and experiment guide](https://github.com/theomgdev/OdyssNet/wiki/Experiments) →
