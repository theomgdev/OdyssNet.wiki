[Home](https://github.com/theomgdev/OdyssNet/wiki/Home)　/　[Türkçe](https://github.com/theomgdev/OdyssNet/wiki/Memory-TR)　/　[OdyssNet ↗](https://theomgdev.github.io/OdyssNet/)

# Knowledge tables and StateVault

## Choose by the question you can ask

| Available query | Mechanism | Lifetime |
|---|---|---|
| What was active recently? | attention KV cache | bounded stream |
| Which features occurred together? | Hebbian trace | until reset or decay |
| Which tokens preceded this one? | knowledge table | external rows |
| Have we been in a similar state? | StateVault | external state vectors |

**KnowledgeTable.** ContextHasher maps recent token n-grams to several rows. The reader projects the gathered rows into the input embedding through `x_extra`. Addresses depend on tokens, so the next chunk can be fetched during computation. Hash collisions can mix contexts. Only touched rows receive a row-wise Adagrad update. The trainer handles AMP scaling. A custom loop must call `knowledge_step(grad_scale)` after backward with the scale it actually used.

**StateVault.** Recall uses a projected signature of the current state. A chunk starts with recall and ends with a possible write. Similar states can merge. With attention, recalled vectors compete with recent states under the same softmax. Without attention a learned gate mixes the recall into the state. Smaller `stride` permits more frequent recall at extra cost.

## Plan before allocation

```sh
python examples/advanced/experiment_distill.py --mode plan --rows 8M --dim 64
```

Here 8,388,608 rows × 260 bytes need 2.03 GiB. L1 uses VRAM, L2 pinned RAM, L3 disk. Reserve space for the live training step with `--reserve-vram`. A plan made before CUDA initialization can overstate free space. Check the actual placement and hit fractions in the training log.

For a joint budget use `plan_memory(..., vault_dim=core.num_neurons, vault_states=count)`. Wrap in this order, from inside out. `rebalance(table, vault)` redistributes the existing budget using reads per byte. Keep table files and vault shards alongside your run.

```text
StatefulOdyssWrapper(KnowledgeOdyssWrapper(core, table, hasher), vault)
```

[Construction and budgeting](https://github.com/theomgdev/OdyssNet/blob/main/docs/KNOWLEDGE.md) · [Storage and retrieval](https://github.com/theomgdev/OdyssNet/blob/main/docs/STATE_VAULT.md) · [Reading the GPU results](https://github.com/theomgdev/OdyssNet/wiki/Results)

---

← [One memory, eight bodies](https://github.com/theomgdev/OdyssNet/wiki/Hive)　·　[Language models and distillation](https://github.com/theomgdev/OdyssNet/wiki/Language) →
