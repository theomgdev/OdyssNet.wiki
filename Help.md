[Home](https://github.com/theomgdev/OdyssNet/wiki/Home)　/　[Türkçe](https://github.com/theomgdev/OdyssNet/wiki/Help-TR)　/　[OdyssNet ↗](https://theomgdev.github.io/OdyssNet/)

# Troubleshooting and contributing

## Start with the symptom

**Import fails.** Run `python -m pip show odyssnet` and `python -c "import sys; print(sys.executable)"` in the failing terminal. Reinstall from the repository root with that interpreter. For missing torchvision or Transformers see [Install and solve XOR](https://github.com/theomgdev/OdyssNet/wiki/Start).

**The script stops at the end.** Examples may wait for a plot window. Close it or set `ODYSSNET_DISABLE_PLOT=1` before running. Use `python -u` for immediate progress when piping logs.

**A gradient is non-finite.** The trainer skips that update. Check whether the warning repeats and whether the loss recovers. If it persists, inspect input ranges and targets, reduce to one batch and reproduce on CPU. Use `debug=True` on the core for intermediate checks. Include the first failing step when reporting.

**Outputs have the wrong shape or change across calls.** Compare dtype, sequence length and step count with [Inputs, outputs and state](https://github.com/theomgdev/OdyssNet/wiki/Inputs). Use `trainer.predict` for independent examples. Check that row order is stable for continuous ones. Resetting the state can also erase shared memory.

**GPU runs out of memory.** Reduce the physical batch, accumulate gradients and measure again. Try `gradient_checkpointing=True` to trade recomputation for less activation memory. For external memory inspect [Knowledge tables and StateVault](https://github.com/theomgdev/OdyssNet/wiki/Memory). When testing compilation, separate first-call time from steady throughput and compare predictions or loss against eager execution.

## Reproduce and contribute

```sh
git rev-parse HEAD
python -m pip install -e ".[dev]"
python -m pytest tests/ -q
```

Include the commit, Python and PyTorch versions, device, seed, command, expected result and shortest failing input in an [issue](https://github.com/theomgdev/OdyssNet/issues/new/choose). For results include the split, stopping rule, peak memory, throughput and quality. [Contribution guide](https://github.com/theomgdev/OdyssNet/blob/main/CONTRIBUTING.md) · [Citation](https://github.com/theomgdev/OdyssNet/blob/main/CITATION.cff) · [MIT license](https://github.com/theomgdev/OdyssNet/blob/main/LICENSE)

---

← [Checkpoints and growth](https://github.com/theomgdev/OdyssNet/wiki/Saving)　·　[OdyssNet](https://github.com/theomgdev/OdyssNet/wiki/Home) →
