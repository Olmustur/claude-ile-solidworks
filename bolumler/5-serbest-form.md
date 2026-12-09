# 5. Serbest form ve ürün modelleme (denemeler 23-34)

**Dönem:** 24-27 Kasım 2026

Bir lamayla başlayan seri, birkaç gün içinde yüzey modellemeye ve nokta bulutundan tersine mühendisliğe ulaştı.

---

## 23-25 · Lama, mil ve ilk betikli montaj

| | | |
|---|---|---|
| ![Lama](../gorseller/23-lama-200x100.png) | ![Mil](../gorseller/24-mil-12x500.png) | ![Lama-mil montajı](../gorseller/25-lama-mil-montaji.png) |

- Basit parçada bile standart akış: tam tanımlı merkez dikdörtgen, orta düzlem ekstrüzyon, Delik Sihirbazı, malzeme ve özellikler, tasarım amacı testi, elle hacim kontrolü.
- Döner parçada Sağ Düzlem kuralı; iki uca tek pah unsuru.
- İlk betikle kurulan montaj: mil, lama deliğine eş merkezli, kalınlığa ortalı ve dönmesi kilitli. Mate yüzleri yarıçaplarından bulundu, mate'lere anlamlı adlar verildi.

## 26-27 · Cam su bardağı

Konik bardak döndürmeyle, ardından kulp ve dış yüzeye sarılmış bir gravür.
- Sar unsuru konik yüzde yazı taslağıyla çalışmadı; küçük bir deneme silindirinde çözüldü (ayrıntı [Bölüm 3](3-api-dedektifligi.md)'te).
- Paralel iç ve dış cidar sayesinde ölçü değişince et kalınlığı korunuyor.
- Saydam camda oyma görünmüyor; oyma yüzlerine ayrı bir görünüm (buzlu) verildi.

## 28 · Elmas kesimli parfüm şişesi

![Elmas parfüm şişesi](../gorseller/28-elmas-parfum-sisesi.png)

- Ofset düzlemlerdeki 12 kenarlı çokgenler arasında loft ile faset geometrisi.
- Çok gövdeli sunum modeli: cam gövde, ayrı malzemeli pirinç bilezik ve kapak.
- İlk yorumda şişenin yönü ters anlaşılmıştı (sivri uç altta olmalıydı); bir düzeltmeyle oturdu.

## 29 · Piramit dokulu küre şişe

![Küre parfüm şişesi](../gorseller/29-kure-parfum-sisesi.png)

- Döndürerek kesilen V kanallar iki farklı eksende dairesel desenlendi; kesişen "büyük daireler" piramit dokusunu oluşturdu.
- Kanallar sıklaştırılıp genişletilince komşu kanallar birleşip sivri piramitlere dönüştü.

## 31 · Tarih kodlu ilk parça

![Lama 200x100x3](../gorseller/31-lama-200x100x3.png)

- Tarihe dayalı dosya kodlama düzeninin (YYAAGG-NNN) ilk uygulaması.
- Şablonda eksik standart satırlar (genel tolerans gibi) not edildi; sonraki şablon işlerine girdi oldu.

## 33 · Yüzey modellemeyle fare gövdesi

![Fare gövdesi](../gorseller/33-fare-govdesi-yuzey.png)

Kendi ölçülerimle (128 × 72 × 41 mm) bir fare gövdesi.
- Yüzey modellemenin temel akışı: plan kütüğü → yan profil kılavuzlu 5 kesitli loft yüzeyi → Yüzeyle Kes → yardımcı yüzeyi sil → radyus → kabuk → tuş yarıkları.
- Kesitlerin tepe noktası kılavuzu "deliyor" (`sgATPIERCE`); böylece kesitler profili izliyor.
- Hacim sayısal elle hesapla %0,00 farkla doğrulandı.
- Yöntem, açık paylaşılmış bir modelin incelenmesinden öğrenildi; model kopyalanmadı.

## 34 · Nokta bulutundan tersine mühendislik

Bu denemede bir modelin yüzey geometrisi, dosya açılmadan görüntü verisinden nokta bulutuna çevrildi; bulut ölçeklendi, kesitler çıkarıldı ve gövde 15 enine + 14 yan kesitli kılavuzlu loft'larla yeniden kuruldu.

> Bu modelin görseli ve ayrıntıları paylaşılmadı. Yalnız teknik dersler:

- Bir SolidWorks dosyasının görüntü verisinden nokta bulutu üretmek ve ondan spline kesitler çıkarmak mümkün.
- Türkçe kurulumda malzeme adı Türkçe veritabanı adıyla verilmeli; İngilizce ad sessizce yok sayılıyor.
- Kablo için 3B spline yol + dairesel süpürme.

---

**Bu bölümün özeti:** Loft (28) → desenli kanallar (29) → kılavuzlu loft ve yüzeyle kesme (33) → nokta bulutundan yüzey (34). Serbest form becerisi dört günde hızla gelişti.

---

<p align="center"><a href="4-sablonlar.md">← Önceki: Şablonlar ve standartlar</a> · <a href="../README.md#bölümler">İçindekiler</a> · <a href="6-cok-ajan.md">Sonraki: Çok ajan ve altyapı →</a></p>
