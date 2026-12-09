# 4. Şablonlar ve standartlar (denemeler 15, 22, 36)

**Dönem:** 23 Kasım - 5 Aralık 2026

Şablonlar (parça, montaj, teknik resim, özellik sekmesi, malzeme listesi) her gün kullanılan dosyalar. Bir hata, o şablonla çizilen bütün resimleri bozabilir. Bu yüzden ajan bu dosyalara yalnız benim onayımla ve sıkı bir akışla dokundu.

> Şablon dosyalarının kendisi depoya konmadı. Burada yalnız yöntem anlatılıyor.

## Akış: kopyada dene, sonra asıla uygula

1. **Yedek ve manifesto:** Her dosyanın karma (SHA256) değeri kaydedilir.
2. **Kopyada deneme:** Değişiklik önce şablonun kopyasında yapılır; kopyadan yeni parça, resim, PDF ve malzeme listesi üretilip doğrulanır.
3. **Onay:** Seçenekler bana sunulur, ben seçerim.
4. **Asıla uygulama:** Karma denetimiyle kopyalanır. Bir şey ters giderse geri yükleme betiği yedeği geri koyar.
5. **Bağımsız denetim:** İşi yapmayan başka bir ajan sonucu kontrol eder.

## 15 · Malzeme özelliğinin adını değiştirmek

![Şablon deneme montajı](../gorseller/15-sablon-deneme-montaji.png)

- Değişiklik "en az bayt" ilkesiyle yapıldı: özellik dosyasında yalnız 4 bayt değişti; BOM ve satır sonları korundu.
- Antet bağı (`$PRPSHEET:"..."`) blok notunda ve blok örneği özniteliğinde **ayrı ayrı** duruyor; ikisinin de değişmesi gerekiyor.
- Eski parçalar yeni antette boş malzeme gösterecekti. Bu yüzden denetim aracına bir "eski ad dolu, yeni adı yaz" uyarısı eklendi.

## 22 · Revizyon alanı ve malzeme listesi sütunu

![BOM deneme montajı](../gorseller/22-bom-deneme-montaji.png)

- Özellik sekmesi (.prtprp) SolidWorks açılmadan, bayt düzeyinde düzenlenebiliyor. Diğer alanlar XML olarak birebir karşılaştırıldı.
- Malzeme listesine "Makine Adedi" için iki seçenek kopyada denendi: yeni sütun mu, mevcut sütunun başlığı mı? Ben ikincisini seçtim, o uygulandı.
- BOM başlıklarında `<FONT size=3.5>` gibi biçim etiketleri metnin içinde saklı geliyor; karşılaştırırken dikkate alınmalı.

## 36 · Antette parça kodu kutusu

![Şablon kod plakası](../gorseller/36-sablon-kod-plakasi.png)

- Antetteki parça kodu kutusu dosya adı yerine bir `Kod` özelliğine bağlandı. Parça şablonuna da dosya adını otomatik çözen bir `Kod` özelliği eklendi.
- `$PRP:"SW-File Name"` dilden bağımsız çalışıyor ve "farklı kaydet"ten sonra yeni adı izliyor.
- Var olan resimler değişmez, çünkü sayfa formatı resmin içine gömülü.
- **Dürüst bir not:** Betiğin son karşılaştırması bir PowerShell dizi tuzağı yüzünden yanlışlıkla "BAŞARISIZ" yazdı; değerler doğruydu. Düzeltilen betik kopyada yeniden sınanmadan asıla uygulandı. Sonuç doğru çıktı ama bu bir süreç açığı olarak kayda geçti.

## Bu bölümün dersi

Her gün kullanılan dosyalarda hız değil geri dönülebilirlik önemli: yedek, karma, kopyada deneme, onay, bağımsız denetim.

---

<p align="center"><a href="3-api-dedektifligi.md">← Önceki: API dedektifliği</a> · <a href="../README.md#bölümler">İçindekiler</a> · <a href="5-serbest-form.md">Sonraki: Serbest form ve ürün modelleme →</a></p>
