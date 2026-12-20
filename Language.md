[Home](https://github.com/theomgdev/OdyssNet/wiki/Home)　/　[Türkçe](https://github.com/theomgdev/OdyssNet/wiki/Language-TR)　/　[OdyssNet ↗](https://theomgdev.github.io/OdyssNet/)

# Language models and distillation

## Train directly on text

Install `python -m pip install -e ".[llm]"` in the environment from [Install and solve XOR](https://github.com/theomgdev/OdyssNet/wiki/Start). Run from the repository root. The first training run may fetch the corpus and train the tokenizer. Budget for preparation separately.

```sh
python examples/advanced/experiment_llm.py --help
python -u examples/advanced/experiment_llm.py --mode train --tag first --minutes 3
python -u examples/advanced/experiment_llm.py --mode sweep --sweep attn --max-steps 600 --batch 128
```

The reference tokenizer uses in-domain BPE with 2,048 tokens. A larger vocabulary changes the cost of the embeddings and decoder. Compare perplexity with identical tokenization and evaluation text. `think_gap=1` gives an extra recurrent step between token inputs. For the effect of caching and the two ways of budgeting a sweep see [Temporal attention and plasticity](https://github.com/theomgdev/OdyssNet/wiki/Attention).

## Distil a teacher

Install `python -m pip install -e ".[distill]"`. Start with a tiny random teacher. A completed smoke run exercises the pipeline, including alignment. It says nothing about useful language ability.

```sh
python examples/advanced/experiment_distill.py --mode smoke
```

For a real run, provide UTF-8 text in `corpus.txt`, choose a fresh directory and check free space with [Knowledge tables and StateVault](https://github.com/theomgdev/OdyssNet/wiki/Memory). The following is an example budget. It downloads the teacher and writes a cache. Adjust the token limit to the available corpus.

```sh
python examples/advanced/experiment_distill.py --mode teach --teacher Qwen/Qwen3.5-0.8B --text corpus.txt --tokens 4M --rows 8M --dim 64 --run runs/qwen
python examples/advanced/experiment_distill.py --mode train --run runs/qwen --steps 2000
python examples/advanced/experiment_distill.py --mode eval --run runs/qwen
python examples/advanced/experiment_distill.py --mode gen --run runs/qwen --prompt "Once upon a time"
```

**Teach** records top-k log probabilities and folds projected teacher states into table rows. **Train** uses the cache and a student vocabulary built from teacher counts. The table retains teacher IDs. **Eval** measures divergence and agreement on held-out tokens. **Gen** reveals failure modes that aggregate scores hide. Keep the configuration, tokenizer mapping, cache, table and weights together. [Driver](https://github.com/theomgdev/OdyssNet/blob/main/examples/advanced/experiment_distill.py) · [Samples](https://github.com/theomgdev/OdyssNet/blob/main/research/runs/2026-12-19-samples.md)

---

← [Knowledge tables and StateVault](https://github.com/theomgdev/OdyssNet/wiki/Memory)　·　[SFT, DPO and GRPO](https://github.com/theomgdev/OdyssNet/wiki/Alignment) →
