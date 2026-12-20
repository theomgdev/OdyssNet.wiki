[Home](https://github.com/theomgdev/OdyssNet/wiki/Home)　/　[Türkçe](https://github.com/theomgdev/OdyssNet/wiki/Hive-TR)　/　[OdyssNet ↗](https://theomgdev.github.io/OdyssNet/)

# One memory, eight bodies

A fresh ring is drawn every episode. Imagine three bodies see `A → D`, `D → F` and `F → B` separately. A fourth body is asked where A leads after three hops. Can it answer B when its own state has been wiped?

```sh
python examples/advanced/convergence_hive_mind.py
```

1. Eight bodies share weights. Each sees a different directed edge in two study steps under `torch.no_grad()`. The first symbol establishes a source. The second writes a directed correlation.
2. The core pools the eight traces by their mean. Clear private state and attention caches while keeping that trace. Pass `current_state` explicitly to avoid a batch-size reset during evaluation.
3. Query the ring. Only reading is trained. At evaluation time weights stay fixed. Run the same inputs with isolated bodies and again with the trace erased.

| 320 queries per column | 1 hop | 2 hops | 3 hops |
|---|---:|---:|---:|
| Shared | 1.000 | 1.000 | 1.000 |
| Alone | 0.297 | 0.134 | 0.094 |
| Erased | 0.147 | 0.141 | 0.112 |

Chance is 0.125. Replacing the trace with another colony’s trace makes answers follow the other ring. The effect has a horizon. A separate seven-hop training run reached 1.000 through four hops and 0.228 at seven. [Protocol](https://github.com/theomgdev/OdyssNet/blob/main/examples/advanced/convergence_hive_mind.py) · [Measurements](https://github.com/theomgdev/OdyssNet/blob/main/README.md)

---

← [Temporal attention and plasticity](https://github.com/theomgdev/OdyssNet/wiki/Attention)　·　[Knowledge tables and StateVault](https://github.com/theomgdev/OdyssNet/wiki/Memory) →
