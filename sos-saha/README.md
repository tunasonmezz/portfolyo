# SOS Saha

<p><img src="https://img.shields.io/badge/TR-T%C3%BCrk%C3%A7e-0b7a52?style=for-the-badge" alt="Türkçe"> <a href="README.en.md"><img src="https://img.shields.io/badge/EN-English-d9dcd6?style=for-the-badge&labelColor=8a9097" alt="English"></a></p>

**2024 – Halen · ürün geliştirici**

Mikro ERP kullanan mağazalarda satışı durdurmadan stok sayımı yapmayı ve sonucu ERP'ye doğrulayarak aktarmayı sağlayan saha uygulaması. 2024'te kendi işletmemiz için bir sayım aracı olarak başladı, 2026'da başka işletmelere kurulabilen bir ürüne dönüştü.

🔗 [Vaka anlatımı](https://tunasonmez.com/saha.html) · 📱 [Etkileşimli demo](https://tunasonmez.com/saha-demo.html)

| Bölge seçip okut | Fark özeti | Fiyat ve stok |
|---|---|---|
| ![Sayım](gorseller/m-03-sayim.jpg) | ![Özet](gorseller/m-04-sayim-ozeti.jpg) | ![Fiyat stok](gorseller/m-05-fiyat-stok.jpg) |

## Neler yapıyor

- **Sayım:** Operatör adını seçip PIN'iyle girer, barkod okutur. Aynı sayıma birden çok telefon katılabilir; aynı ürün birden çok yerde ise adetler toplanır.
- **Satış sürerken sayım:** Normal sayımın yanında, mağaza açıkken yapılabilen dinamik sayım.
- **Bağlantısız çalışma:** Ağ kesilse de okutma sürer; kayıtlar telefonda bekler, bağlantı gelince bir kez gönderilir.
- **Kapanış ve aktarım:** Fazla/eksik özeti, 2 saniye basılı tutarak onaylanan aktarım, büyük farklarda ek onay. Sonuç Mikro ERP'ye API ile aktarılır, her satır doğrulanır.
- **Yönetim:** Mağazadaki SOS Sunucu; cihazlar, operatörler, yetkiler, sayımlar ve yedekler. Telefon sunucuya tek kullanımlık QR koduyla eşleşir.

| Kim çalışıyor? | PIN | Açık sayımlar | Aktarım onayı |
|---|---|---|---|
| ![](gorseller/m-01-kim-calisiyor.jpg) | ![](gorseller/m-02-pin.jpg) | ![](gorseller/m-06-sayimlar.jpg) | ![](gorseller/m-04-aktarim-onayi.jpg) |

**Yönetim paneli**

![Sayım detayı](gorseller/p-03-sayim-detayi.jpg)
![Operatörler ve yetkiler](gorseller/p-04-operatorler.jpg)

## Sonuç

Satışı süren bir mağazada yaklaşık **1.300 satırlık canlı sayım** yapıldı ve Mikro ERP'ye doğrulanarak aktarıldı.

## Nasıl geliştirdim

Yapay zekâ kodlama ajanlarıyla: işi rollere böldüm (Android, sunucu, test), her sürüm için kabul kontrol listesi yazdım, her sürümü gerçek cihazda deneyip kayda geçirdim.

## Teknik

Android: Kotlin · Jetpack Compose · Room · WorkManager · CameraX + ML Kit (Android 8.0+)
Sunucu: .NET Windows servisi · SQLite · Mikro ERP API

> SOS Saha ticari bir ürün olduğu için kaynak kod paylaşılmıyor. Görüntülerdeki mağaza, ürün ve kişi adları sahtedir.
