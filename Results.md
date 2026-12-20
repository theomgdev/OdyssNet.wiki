[Home](https://github.com/theomgdev/OdyssNet/wiki/Home)　/　[Türkçe](https://github.com/theomgdev/OdyssNet/wiki/Results-TR)　/　[OdyssNet ↗](https://theomgdev.github.io/OdyssNet/)

# Reading the GPU results

The [memory study](https://github.com/theomgdev/OdyssNet/blob/main/research/runs/2026-12-19-memory-arms.md) compares one Qwen3.5-0.8B cache over 4M wikisent2 tokens. The 18M-parameter student trained for 2,000 steps of 32 × 64 tokens on an RTX 3060 Ti 8 GB. Final evaluation used 32,768 held-out tokens. Values below use the corrected 4.5.1 vault run.

| Placement | KL ↓ | Perplexity ↓ | Tokens/s ↑ | Peak GiB |
|---|---:|---:|---:|---:|
| No table | 2.6871 | 111.65 | 16,147 | 0.96 |
| GPU table | 1.8536 | 52.88 | 12,678 | 3.00 |
| GPU / RAM / disk 18 / 23 / 59% | 1.8536 | 52.88 | 12,612 | 1.34 |
| Table + vault | 1.8547 | 53.31 | 11,893 | 3.07 |

## Read the trade-offs

* KL measures divergence from the teacher. Removing the table makes training faster and increases divergence. The 18M figure counts the core. The full table adds 2.03 GiB of storage.
* 59% of rows on disk accounted for only 6.1% of lookups. Different access patterns can make the same split much slower. The vault provided no clear quality gain here.
* Peak GiB is the student’s PyTorch allocation. The initial teacher pass took 19.1 minutes and peaked around 7.9 GB. Do not size the entire experiment from the student column.

For a comparison, keep a pristine harvested table and start each arm with `--table-from` and its own `--out`. Compare `--table off` with table on, then add `--vault on --rebalance-every 250`. Record observed tier fractions after startup. Match token count and evaluate on the same holdout. [Original run](https://github.com/theomgdev/OdyssNet/blob/main/research/runs/2026-12-19-qwen3.5-distillation.md) · [Open questions](https://github.com/theomgdev/OdyssNet/blob/main/research/FINDINGS.md)

---

← [Vision and experiment guide](https://github.com/theomgdev/OdyssNet/wiki/Experiments)　·　[Checkpoints and growth](https://github.com/theomgdev/OdyssNet/wiki/Saving) →
