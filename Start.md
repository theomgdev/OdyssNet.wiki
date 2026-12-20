[Home](https://github.com/theomgdev/OdyssNet/wiki/Home)　/　[Türkçe](https://github.com/theomgdev/OdyssNet/wiki/Start-TR)　/　[OdyssNet ↗](https://theomgdev.github.io/OdyssNet/)

# Install and solve XOR

Use Python 3.10–3.13, Git and a fresh environment. The package requires PyTorch ≥ 2.4, NumPy and Matplotlib. XOR runs on CPU. Run commands from the repository root after cloning.

```sh
git clone https://github.com/theomgdev/OdyssNet.git
cd OdyssNet
python -m venv .venv
```

Activate with `.\.venv\Scripts\Activate.ps1` in PowerShell or `source .venv/bin/activate` in Bash. If activation is unavailable on Windows, use `.\.venv\Scripts\python.exe` in place of `python`.

```sh
python -m pip install -e .
python -c "import torch, odyssnet; print(odyssnet.__version__, torch.__version__, torch.cuda.is_available())"
python examples/convergence_gates.py
```

Look for four **OK** rows and **CONVERGED**. Close the plot to exit. For a terminal-only run set `$env:ODYSSNET_DISABLE_PLOT='1'` in PowerShell or `export ODYSSNET_DISABLE_PLOT=1` in Bash first.

## Your first script

```python
import torch
from odyssnet import OdyssNet, OdyssNetTrainer, set_seed

set_seed(42)
model = OdyssNet(3, input_ids=[0, 1], output_ids=[2])
trainer = OdyssNetTrainer(model)
x = torch.tensor([[-1., -1.], [-1., 1.], [1., -1.], [1., 1.]])
y = torch.tensor([[-1.], [1.], [1.], [-1.]])
losses = trainer.fit(x.repeat(50, 1), y.repeat(50, 1),
                     epochs=50, batch_size=8, thinking_steps=5, verbose=False)
scores = trainer.predict(x, thinking_steps=5)
print(scores.flatten().tolist())
assert torch.equal(scores.sign(), y)
```

The signs should be `− + + −`. Change only the prediction depth to one step. From a cold start, information injected into the first two positions has yet to reach the third. This explains why the same three neurons can implement XOR after several steps.

Install `torchvision` for MNIST, `python -m pip install -e ".[llm]"` for text, `".[distill]"` for teacher runs or `".[dev]"` for tests. For CUDA, choose matching Torch and torchvision builds with the [PyTorch selector](https://pytorch.org/get-started/locally/).

---

← [OdyssNet](https://github.com/theomgdev/OdyssNet/wiki/Home)　·　[Inside the digit demo](https://github.com/theomgdev/OdyssNet/wiki/Playground) →
