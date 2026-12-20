[Ana sayfa](https://github.com/theomgdev/OdyssNet/wiki/TR)　/　[English](https://github.com/theomgdev/OdyssNet/wiki/Experiments)　/　[OdyssNet ↗](https://theomgdev.github.io/OdyssNet/?lang=tr)

# Görüntü ve deney rehberi

## Önce MNIST sorusunu seç

PyTorch sürümüne uygun torchvision kur. Örnekler ilk kullanımda MNIST’i indirir ve eğitim yapar. Hazır modelle denemek için [Rakam deneyinin içi](https://github.com/theomgdev/OdyssNet/wiki/Playground-TR) sayfasını aç.

| Soru | Girdi yolu | Bildirilen doğruluk |
|---|---|---:|
| [Pikseller görevi çözebilir mi?](https://github.com/theomgdev/OdyssNet/blob/main/examples/convergence_mnist.py) | 784 girdi, 10 çıktı, 10 adım | %98,71 |
| [Model küçülebilir mi?](https://github.com/theomgdev/OdyssNet/blob/main/examples/advanced/convergence_mnist_record.py) | spiral sırayla 16 adet 7×7 parça, 10 nöron, 4 dikkat başlığı | %89,89 |
| [Görüntüyü küçültürsek?](https://github.com/theomgdev/OdyssNet/blob/main/examples/advanced/convergence_mnist_tiny.py) | 7×7 görüntü, 4.669 parametre | %96,05 |

Spiral model her 49 değerlik parçayı dört girdi konumuna yansıtır. Çekirdek ve izdüşümlerin 430 parametresi ile dikkatin 204 parametresi toplam 634 eder. 784 pikselin tamamı zamana yayılarak girer. 7×7’ye küçültülmüş tek bir görüntü ise yalnızca 49 değer taşır. Her skorla birlikte ön işlemeyi, tohumu ve değerlendirme bölümünü kaydet.

## Tanımadan üretime

[Ters MNIST](https://github.com/theomgdev/OdyssNet/blob/main/examples/advanced/convergence_mnist_reverse_record.py) sınıftan görüntü parçaları üretir. [Difüzyon](https://github.com/theomgdev/OdyssNet/blob/main/examples/advanced/experiment_diffusion.py) gürültüden görüntüye bir yol izler. Gürültü giderme karelerinin sayısı ile kare içindeki çekirdek adımlarını ayrı tut. Bellek deneyi durumu kareler arasında taşıyan modeli her karede sıfırlanan modelle karşılaştırır.

```sh
python -u examples/advanced/experiment_diffusion.py --mode sweep --sweep memory --minutes 4
```

[Üç dakikalık karşılaştırmada](https://github.com/theomgdev/OdyssNet/blob/main/docs/LIBRARY.md) iki kol da 573.376 parametre kullandı. Koşul uyumu durum taşındığında %83,6, bağımsız karelerde %10,4 oldu. Bu ölçü, bir sınıflandırıcının üretilen örneklerde istenen sınıfı ne sıklıkta tanıdığını gösterir.

## Başka başlangıç noktaları

* **Zamanlama.** [Mandal](https://github.com/theomgdev/OdyssNet/blob/main/examples/advanced/convergence_latch.py) sinyali tutar. [Kronometre](https://github.com/theomgdev/OdyssNet/blob/main/examples/advanced/convergence_stopwatch.py) süreyi izler. [Gecikmeli toplama](https://github.com/theomgdev/OdyssNet/blob/main/examples/advanced/convergence_adder.py) bir değerin gerekene kadar korunmasını sınar.
* **Aktarım.** [Beceri aktarımı](https://github.com/theomgdev/OdyssNet/blob/main/examples/advanced/convergence_skill_transfer.py) görevler arasında ağırlık taşır. [Bilgi aktarımı](https://github.com/theomgdev/OdyssNet/blob/main/examples/advanced/convergence_knowledge_transfer.py) harici satırlardan ne öğrenilebildiğini ölçer.

---

← [SFT, DPO ve GRPO](https://github.com/theomgdev/OdyssNet/wiki/Alignment-TR)　·　[GPU sonuçlarını okumak](https://github.com/theomgdev/OdyssNet/wiki/Results-TR) →
