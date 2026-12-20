[Ana sayfa](https://github.com/theomgdev/OdyssNet/wiki/TR)　/　[English](https://github.com/theomgdev/OdyssNet/wiki/Language)　/　[OdyssNet ↗](https://theomgdev.github.io/OdyssNet/?lang=tr)

# Dil modelleri ve damıtma

## Doğrudan metinle eğit

[Kurulum ve XOR](https://github.com/theomgdev/OdyssNet/wiki/Start-TR) ortamında `python -m pip install -e ".[llm]"` çalıştır. Komutları depo kökünde ver. İlk eğitimde derlem indirilebilir ve belirteçleyici eğitilebilir. Hazırlık süresini ayrı tut.

```sh
python examples/advanced/experiment_llm.py --help
python -u examples/advanced/experiment_llm.py --mode train --tag first --minutes 3
python -u examples/advanced/experiment_llm.py --mode sweep --sweep attn --max-steps 600 --batch 128
```

Referans belirteçleyici derlem üzerinde öğrenilen 2.048 birimlik BPE kullanır. Büyük sözlük gömme ve kod çözücü maliyetini değiştirir. Şaşkınlık değerlerini aynı belirteçleyici ve değerlendirme metniyle karşılaştır. `think_gap=1` belirteç girdileri arasına bir ek adım koyar. Önbellek etkisi ve deney bütçeleri için [Zamansal dikkat ve plastisite](https://github.com/theomgdev/OdyssNet/wiki/Attention-TR) sayfasına bak.

## Öğretmenden damıt

`python -m pip install -e ".[distill]"` ile bağımlılıkları kur. Küçük, rastgele bir öğretmenle başla. Kısa test hizalama dahil bütün aşamaları çalıştırır. Dil yeteneğini ölçmek için gerçek metin gerekir.

```sh
python examples/advanced/experiment_distill.py --mode smoke
```

Gerçek deney için `corpus.txt` içine UTF-8 metin koy, yeni bir dizin seç ve [Bilgi tabloları ve StateVault](https://github.com/theomgdev/OdyssNet/wiki/Memory-TR) ile boş alanı denetle. Aşağıdaki örnek bütçeyle öğretmen indirilir ve önbellek yazılır. Belirteç sınırını derlemin boyutuna göre seç.

```sh
python examples/advanced/experiment_distill.py --mode teach --teacher Qwen/Qwen3.5-0.8B --text corpus.txt --tokens 4M --rows 8M --dim 64 --run runs/qwen
python examples/advanced/experiment_distill.py --mode train --run runs/qwen --steps 2000
python examples/advanced/experiment_distill.py --mode eval --run runs/qwen
python examples/advanced/experiment_distill.py --mode gen --run runs/qwen --prompt "Once upon a time"
```

**Teach** en yüksek k log olasılığı kaydeder ve öğretmen durumlarının izdüşümünü tabloya işler. **Train** önbelleği ve öğretmen sayımlarından oluşturulan öğrenci sözlüğünü kullanır. Tablo öğretmenin kimliklerini korur. **Eval** ayrılmış belirteçlerde uzaklığı ve uyumu ölçer. **Gen** ortalamalarda görünmeyen hataları gösterir. Ayarları, sözlük eşlemesini, önbelleği, tabloyu ve ağırlıkları birlikte tut. [Betik](https://github.com/theomgdev/OdyssNet/blob/main/examples/advanced/experiment_distill.py) · [Örnekler](https://github.com/theomgdev/OdyssNet/blob/main/research/runs/2026-12-19-samples_TR.md)

---

← [Bilgi tabloları ve StateVault](https://github.com/theomgdev/OdyssNet/wiki/Memory-TR)　·　[SFT, DPO ve GRPO](https://github.com/theomgdev/OdyssNet/wiki/Alignment-TR) →
