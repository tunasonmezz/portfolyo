# Finans ve Raporlama Paneli

<p><img src="https://img.shields.io/badge/TR-T%C3%BCrk%C3%A7e-0b7a52?style=for-the-badge" alt="Türkçe"> <a href="README.en.md"><img src="https://img.shields.io/badge/EN-English-d9dcd6?style=for-the-badge&labelColor=8a9097" alt="English"></a></p>

**2025 – Halen · her gün kullanımda · analizden yayına tek başıma**

Dört şubenin günlük kasasını doğrulayan, gelir-gider ve personel hakedişlerini tutan, haftalık finansal durum raporunu kendiliğinden üreten şirket içi web paneli.

🔗 [Vaka anlatımı](https://tunasonmez.com/finans.html) · 🖥️ [Canlı demo](https://tunasonmez.com/demo.html) (örnek veriyle, 37 ekran)

![Haftalık finansal durum](gorseller/01-haftalik-finans.png)

## Sorun

Her şube kasasını ayrı bir Excel dosyasına giriyordu. Kasa farkı elle hesaplanıyor, çoğu zaman günler sonra fark ediliyordu. Gider, personel ödemesi, kredi ve kart borçları farklı tablolardaydı; haftalık durum raporu her hafta elle hazırlanıyordu.

## Ne kurdum

1. **Veriyi tek yerde toplamak (ETL).** Şube Excel dosyaları her gün otomatik içe aktarılıyor; satış ve stok verisi Mikro ERP'den API ile çekiliyor. Mükerrer kaydı engelleyen kurallar var. Döviz kurları TCMB'den alınıyor.
2. **Günlük kasa mutabakatı.** Beklenen kasa (gelirler − nakit çıkışlar) sayılan kasayla karşılaştırılıyor; fark açıklamasıyla kayda geçiyor.
3. **Gelir, gider ve personel.** Kategori ağacı, gideri şubelere bölme, maaşın çalışılan şubelere otomatik dağıtımı, hakediş ve avans.
4. **Finansman takibi.** Kredi ve taksitler, kart limit ve ekstreleri, senet vadeleri, demirbaşlar.
5. **Raporlar.** Haftalık finansal durum raporu (toplam varlık, toplam borç, borç/varlık oranı, ciro, fiş, fiş ortalaması, şube kırılımı), şube karşılaştırması, aylık rapor.

| Günlük kasa mutabakatı | Şube karşılaştırması |
|---|---|
| ![Kasa](gorseller/02-gunluk-kasa.png) | ![Karşılaştırma](gorseller/03-sube-karsilastirma.png) |

## Nasıl çalışıyor

```
Şube Excel dosyaları ─┐
                      ├─► Otomatik içe aktarma + doğrulama ─► MySQL ─► Kasa · Haftalık rapor · Şube karşılaştırma
Mikro ERP API ────────┘
```

## Teknik

ASP.NET Core 8 (MVC) · Entity Framework Core · MySQL / MariaDB · Hangfire (zamanlanmış işler) · EPPlus / ClosedXML · Mikro ERP API · TCMB EVDS · GitHub Actions ile otomatik derleme ve dağıtım · yalnızca yetkili cihazlardan uzaktan erişim

> Kaynak kod şirket içi sistem olduğu için paylaşılmıyor. Görsellerde örnek veri kullanılmıştır.
