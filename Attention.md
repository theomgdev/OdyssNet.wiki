[Home](https://github.com/theomgdev/OdyssNet/wiki/Home)　/　[Türkçe](https://github.com/theomgdev/OdyssNet/wiki/Attention-TR)　/　[OdyssNet ↗](https://theomgdev.github.io/OdyssNet/)

# Temporal attention and plasticity

## Which history does the next step need?

**Attention** retrieves earlier states. The current state produces one query. Keys and values from earlier writes compete in a single softmax. Each entry is already in the past, so a wrapped cache can stay in physical order. Position is encoded when the key is written. A ring supports inference under `no_grad`. During training, new writes are differentiable until the call ends.

```python
from odyssnet import OdyssNet, set_seed

set_seed(42)
core = OdyssNet(64, list(range(16)), [63], attn_heads=4,
                attn_head_dim=8, attn_kv_heads=1, attn_window=128,
                attn_write='token', attn_read='step')
```

A window of 128 counts writes. At four steps per token, `attn_write='step'` spends four entries per token. Reading once per token with `attn_read='token'` cuts queries. The zero-initialized output projection lets you compare the same starting core with attention disabled.

**Plasticity** changes how signals propagate. `hebb_type='temporal'` associates successive states and captures direction. `'spatial'` correlates simultaneous activity. `'both'` combines them. `hebb_res='global'` shares the controls, while `'neuron'` gives per-neuron controls. Factor and decay govern writing and retention. A learned gain starts at zero. An untrained core therefore cannot demonstrate the trained effect just by switching the flag on.

## Run the control

Compare baseline, attention only, plasticity only and both with the same seed. Measure quality at equal tokens **and** at equal time. On the documented TinyStories setup, four heads lowered perplexity from 22.19 to 18.57 at equal tokens. At two minutes the plain core saw more tokens and reached 14.55 versus 20.11. [Settings and results](https://github.com/theomgdev/OdyssNet/blob/main/docs/LIBRARY.md)

---

← [Training with ChaosGrad](https://github.com/theomgdev/OdyssNet/wiki/Training)　·　[One memory, eight bodies](https://github.com/theomgdev/OdyssNet/wiki/Hive) →
