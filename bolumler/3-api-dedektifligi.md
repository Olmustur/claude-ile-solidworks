# 3. API dedektifliği (denemeler 12, 13, 16-21, 27)

**Dönem:** 22-24 Kasım 2026

Test setlerinden sonra ajanın kullandığı yardımcı kod tek tek sınandı. Her iddia küçük bir deneme parçasında ölçüldü ve "doğrulandı / kısmen / çürütüldü" diye kaydedildi. Bu bölüm, SolidWorks API ile çalışan herkesin işine yarayacak bulgularla dolu.

## Belgede yazanla gerçekte olan

| Konu | Beklenen | Gerçekte |
|---|---|---|
| `Ddir1 = true` | Resmi belgeye göre "içe" | Deneyde **dışa** |
| Ölçü adında `@` | Kabul edilir | **Sessizce reddediliyor** (sorun noktada sanılıyordu, değil) |
| `FeatureExtrusion3` uç koşulu 10 | Çalışır | Çalışmıyor; doğru yol 4 + mark 1 |
| Montajda `CreateMateData` dizileri | `object[]` | **`DispatchWrapper[]` şart**; yoksa hata vermeden mate oluşmuyor |
| Genişlik mate'inde roller | Seçim sırası | **Mark** belirliyor (1 = genişlik, 16 = dil) |
| Malzemesiz parça | Boş malzeme | `MaterialIdName` **"Steel"** döndürüyor, yoğunluk 1000 kg/m³ |
| `GetPartBox` | Kesin dış kutu | Eğri yüzeylerde 2-5 mm gevşek; `Body2.GetExtremePoint` kullanılmalı |
| `FeatureCircularPattern5` | "Geometri deseni = true" çalışır | null döndü; false + "eşit aralık = false" ile çalıştı |

## Öne çıkan hikâyeler

### Delik Sihirbazı (12, 21)
- Konum noktası eklense bile ikinci delik, yüze çakışık ilişki verilmeden açılmıyor.
- Çok gövdeli parçada yalnız ilk gövdeyi deliyor; kapsam açıkça seçilmeli.
- Tablo dışı bir çap adı verilince delik yine açılıyor ama başka bir satırla eşleşebiliyor. Eski kod bunu sessizce geçiyordu, yenisi uyarı veriyor.
- Dişsiz kör delikte sihirbazın standart bir derinliği yok. Toolbox veritabanı salt okunur incelendi: dişli derinlik formülle hesaplanıyor (2d + 5P).

### Sac antet neden boş geliyor? (19)
7 varyantlı bir deney kuruldu ve 32 PDF'in metni denetlendi.
- Antet, sayfanın "özellik görünüşü"ndeki görünüşün konfigürasyonundan okuyor. Açınım ilk görünüşse türetilmiş açınım konfigürasyonundan okuyor.
- Türetilmiş konfigürasyon, oluştuğu anda özellikleri **kopyalıyor, bağlamıyor.** Sonradan yazılan değer oraya geçmiyor. Sonuç ya boş antet ya da daha kötüsü eski, yanlış bir değer.
- Kural: malzeme, adet ve boyut **dosya düzeyinde** tutulsun. Bu durumda 16/16 PDF doğru çıktı.

### Açınımda büküm notu UP mı DOWN mı? (20)
7 deneme parçası ve 6 gerçek parça kopyasında 26 görünüş oluşturuldu.
- Belirleyici olan taslak düzlemi değil, **açınımın sabit yüzü.** Aynı parçada sabit yüz ters çevrilince sonuç da döndü.
- Kural kitabındaki "flip = true → DOWN" kuralı birkaç örnekten yanlış genellenmişti ve düzeltildi.
- Her durumda DOWN veren yöntem: sabit yüzü oku, flip'i seç, notları say; UP fazlaysa görünüşü sil, ters flip ile yeniden oluştur.

### Konik yüzeye yazı sarmak (26-27)
- Sar unsuruna yazı taslağı doğrudan verilince hata 51.
- Sorun büyük modelde değil, ayrı küçük bir deneme silindirinde çözüldü: yazıyı geçici gövdeye çevir, harf kenarlarını taslağa dönüştür, Sar'ı o konturlarla yap, geçici gövdeyi sil.

### Boşaltma oranı 0 okunuyor (12)
Oturum içinde 0 okunuyor; doğru değeri görmek için kaydet-kapat-aç gerekiyor. **Kalıcılık testi** bu yüzden her sınamanın parçası oldu.

## Yardımcı kodu güvenle güncellemek (21)

1. Kurulu dosyanın karma (SHA) değeri yedekle aynı mı, denetle.
2. Adayı ayrı bir dosyada üret.
3. Ayrı bir süreçte derle (aynı .NET sürecine aynı tip iki kez eklenemez).
4. SolidWorks'te UYDU/UYMADI sınaması yap.
5. Eski genel imzaların korunduğunu kontrol et.

Delik sınamasında sonuç: 51 UYDU, 0 UYMADI.

## Betik dili tuzakları

SolidWorks kadar PowerShell de zaman aldı:
- Değişken adları büyük/küçük harf duyarsız: `$parca`, `$Parca`'yı eziyor.
- Tek öğeli dizi kendiliğinden açılıyor; hem yazı basan hem değer döndüren işlev dizi döndürüyor.
- CRLF/LF karışımı ve UTF-8 BOM yamaları sessizce bozabiliyor.

## Bu bölümün dersi

**Belge yanılabilir, deney karar verir.** En tehlikeli hatalar, hata mesajı vermeyenler. Bu yüzden her çağrıdan sonra sonucu geri okumak, kaydedip yeniden açmak ve elle hesapla karşılaştırmak gerekiyor.

---

<p align="center"><a href="2-test-setleri.md">← Önceki: Resimden model: körlemesine test setleri</a> · <a href="../README.md#bölümler">İçindekiler</a> · <a href="4-sablonlar.md">Sonraki: Şablonlar ve standartlar →</a></p>
