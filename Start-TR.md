[Ana sayfa](https://github.com/theomgdev/OdyssNet/wiki/TR)　/　[English](https://github.com/theomgdev/OdyssNet/wiki/Start)　/　[OdyssNet ↗](https://theomgdev.github.io/OdyssNet/?lang=tr)

# Kurulum ve XOR

Git ve Python 3.10–3.13 ile temiz bir ortam kur. Paket PyTorch ≥ 2.4, NumPy ve Matplotlib kullanır. XOR için CPU yeterli. Klonlamadan sonraki komutları depo kökünde çalıştır.

```sh
git clone https://github.com/theomgdev/OdyssNet.git
cd OdyssNet
python -m venv .venv
```

PowerShell’de `.\.venv\Scripts\Activate.ps1`, Bash’te `source .venv/bin/activate` ile ortamı aç. Windows’ta etkinleştiremiyorsan `python` yerine `.\.venv\Scripts\python.exe` yaz.

```sh
python -m pip install -e .
python -c "import torch, odyssnet; print(odyssnet.__version__, torch.__version__, torch.cuda.is_available())"
python examples/convergence_gates.py
```

Dört satırda **OK**, sonda **CONVERGED** görmelisin. Çıkmak için grafiği kapat. Sadece terminal çıktısı için önce PowerShell’de `$env:ODYSSNET_DISABLE_PLOT='1'`, Bash’te `export ODYSSNET_DISABLE_PLOT=1` çalıştır.

## İlk betiğin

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

İşaretler `− + + −` olmalı. Yalnızca tahmin derinliğini bir adıma indir. Sıfır durumundan başlarken ilk iki konuma giren sinyal henüz üçüncüye ulaşmaz. Aynı üç nöronun birkaç adım sonra XOR öğrenebilmesinin anahtarı burada.

MNIST için `torchvision` kur. Metin deneyleri için `python -m pip install -e ".[llm]"` komutunu kullan. Öğretmen çalıştırırken `".[distill]"`, testler için `".[dev]"` seç. CUDA kullanıyorsan Torch ve torchvision sürümlerini [PyTorch seçicisiyle](https://pytorch.org/get-started/locally/) eşleştir.

---

← [OdyssNet](https://github.com/theomgdev/OdyssNet/wiki/TR)　·　[Rakam deneyinin içi](https://github.com/theomgdev/OdyssNet/wiki/Playground-TR) →
