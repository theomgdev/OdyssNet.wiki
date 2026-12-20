[Ana sayfa](https://github.com/theomgdev/OdyssNet/wiki/TR)　/　[English](https://github.com/theomgdev/OdyssNet/wiki/Playground)　/　[OdyssNet ↗](https://theomgdev.github.io/OdyssNet/?lang=tr)

# Rakam deneyinin içi

[Deney alanını aç](https://theomgdev.github.io/OdyssNet/?lang=tr#playground). Kutuya tek rakam çiz. İlk çizgi örneğin yerini alır. Parmağını veya fareyi kaldırdığında model çalışır. Çizgiler ekleyebilir, ardından sürgüyü 1’den 10’a taşıyabilirsin. **Örnek yükle** ile çizim yapmadan farklı şekilleri gezebilirsin.

## Ekranda ne görüyorum?

1. Çizim kırpılır, oranı korunarak 20 × 20 piksele sığdırılır ve 28 × 28 zeminde ortalanır. `(x − 0,1307) / 0,3081` uygulanır. Tarayıcı ağırlıkları indirir. Çizim ve tahmin sekmede kalır.
2. Harita ilk 784 durumu piksel sırasıyla gösterir. Şeftali tonu pozitif, mor negatiftir. İlk adımdan sonra konumlar tüm görüntüden bilgi taşır. Renkler nöron etkinliğini gösterir, bir pikselin karardaki önemini ölçmez.
3. Son on konum çıktı ölçekleriyle çarpılır. ±0,9 hedefleriyle eğitilen bu ham skorlardan en büyüğü kazanır. Çubuklar o adıma göre ölçeklenir. Adımları karşılaştırırken sayılara bak. Ara adımlara doğrudan sınıflandırma hedefi verilmez.

## Ağırlıkları yeniden üret

[Kurulum ve XOR](https://github.com/theomgdev/OdyssNet/wiki/Start-TR) bağımlılıklarını ve torchvision paketini kurduğun ayrı bir `web` dalı kopyasında aşağıdaki komutları çalıştır. Eğitim bu kopyadaki `assets/mnist.bin` dosyasını yeniler. Sayfayı HTTP üzerinden aç.

```sh
python tools/train.py
python -m http.server 8000 --bind 127.0.0.1
```

[Eğitim](https://github.com/theomgdev/OdyssNet/blob/web/tools/train.py) 42 tohumu, 15 tur, 128 örneklik gruplar, afin dönüşümler ve on adım kullanır. [Tarayıcı kodu](https://github.com/theomgdev/OdyssNet/blob/web/lab.js) ağırlıkları little-endian float32 olarak okur. Yayımlanan model **10.000 test rakamının 9.845’ini** doğru bildi. Elle çizilen rakamların kalınlığı ve merkezi farklı olabilir. %98,71’lik tam model ile 634 parametreli spiral model [ayrı deneylerdir](https://github.com/theomgdev/OdyssNet/wiki/Experiments-TR).

---

← [Kurulum ve XOR](https://github.com/theomgdev/OdyssNet/wiki/Start-TR)　·　[Bir adım nasıl çalışır?](https://github.com/theomgdev/OdyssNet/wiki/Core-TR) →
