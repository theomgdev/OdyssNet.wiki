[Ana sayfa](https://github.com/theomgdev/OdyssNet/wiki/TR)　/　[English](https://github.com/theomgdev/OdyssNet/wiki/Help)　/　[OdyssNet ↗](https://theomgdev.github.io/OdyssNet/?lang=tr)

# Sorun giderme ve katkı

## Belirtiden başla

**Paket bulunamıyor.** Hata veren terminalde `python -m pip show odyssnet` ve `python -c "import sys; print(sys.executable)"` çalıştır. Aynı yorumlayıcıyla depo kökünden kur. Eksik torchvision veya Transformers için [Kurulum ve XOR](https://github.com/theomgdev/OdyssNet/wiki/Start-TR) sayfasına bak.

**Betik sonda bekliyor.** Örnekler grafik penceresinin kapanmasını bekleyebilir. Kapat veya başlatmadan önce `ODYSSNET_DISABLE_PLOT=1` ayarla. Günlüğü yönlendirirken çıktıyı anında görmek için `python -u` kullan.

**Gradyan sonlu değil.** Eğitici o güncellemeyi atlar. Uyarının tekrarlanıp tekrarlanmadığına ve kaybın toparlanmasına bak. Sürerse girdi aralıklarını ve hedefleri incele, tek gruba indir ve CPU’da tekrarla. Ara değerleri denetlemek için çekirdekte `debug=True` kullan. Bildirime ilk hatalı adımı ekle.

**Çıktının biçimi yanlış veya çağrılar arasında değişiyor.** Veri türünü, dizi uzunluğunu ve adım sayısını [Girdi, çıktı ve durum](https://github.com/theomgdev/OdyssNet/wiki/Inputs-TR) ile karşılaştır. Bağımsız örneklerde `trainer.predict` kullan. Sürekli akışta satır sırasını sabit tut. Durumu sıfırlamak ortak belleği de silebilir.

**GPU belleği tükeniyor.** Fiziksel grubu küçült, gradyan biriktir ve yeniden ölç. `gradient_checkpointing=True` ile ara değerleri saklamak yerine yeniden hesaplamayı dene. Harici depolama için [Bilgi tabloları ve StateVault](https://github.com/theomgdev/OdyssNet/wiki/Memory-TR) sayfasına bak. Derlemeyi sınarken ilk çağrıyı sürekli çalışma hızından ayır, tahminleri veya kaybı derlemesiz koşuyla karşılaştır.

## Tekrarla ve katkıda bulun

```sh
git rev-parse HEAD
python -m pip install -e ".[dev]"
python -m pytest tests/ -q
```

[Hata bildirimi](https://github.com/theomgdev/OdyssNet/issues/new/choose) için commit kimliğini, Python ve PyTorch sürümlerini, cihazı, tohumu, komutu, beklenen sonucu ve en küçük hatalı girdiyi ekle. Deneylerde veri ayrımını, durma koşulunu, tepe belleği, hızı ve kaliteyi kaydet. [Katkı rehberi](https://github.com/theomgdev/OdyssNet/blob/main/CONTRIBUTING.md) · [Atıf](https://github.com/theomgdev/OdyssNet/blob/main/CITATION.cff) · [MIT lisansı](https://github.com/theomgdev/OdyssNet/blob/main/LICENSE)

---

← [Kayıt ve ağ büyütme](https://github.com/theomgdev/OdyssNet/wiki/Saving-TR)　·　[OdyssNet](https://github.com/theomgdev/OdyssNet/wiki/TR) →
