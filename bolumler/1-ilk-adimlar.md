# 1. İlk adımlar (denemeler 01-09)

**Dönem:** 12-22 Kasım 2026

İlk hafta basit parçalarla geçti. Ama baştan bir alışkanlık oturdu: her parçayı çizdikten sonra ölç, bir ölçüyü değiştir, modelin doğru tepki verdiğini gör, geri al.

---

## 01 · İlk parça: delikli plaka

Ortasında delik olan, köşeleri yuvarlatılmış 153 × 54 × 5 mm bir plaka; üst yüzüne kısa bir yazı kazındı.

**Öğrenilenler**
- MCP aracında radyus, ölçü, yazı ve kesme komutu yoktu. Bu adımlar PowerShell'den doğrudan SolidWorks COM API'sine gönderildi. İleride büyüyecek C# yardımcı kitaplığı burada doğdu.
- Serbest yazının konumu API ile bir ölçüye bağlanamıyor. Yazı, harf sınırları ölçülerek elle ortalandı.

## 02 · Gövdeden tersine modelleme: kamalı tahrik adaptörü

İçinde unsur ağacı olmayan "aptal" bir gövdeden (Parasolid), kama kanallı bir adaptör unsur ağacıyla yeniden kuruldu.

**Öğrenilenler**
- Doğrulama yöntemi: hacmi ve yüzey alanını kaynakla karşılaştır. Fark 0,05 mm³ çıktı.
- Ölçülere anlamlı adlar verildi, denklemler kuruldu: kanal derinliği yuva derinliğini izliyor.
- Tasarım amacı sınandı: ölçüler değiştirilip geri alındı (53 → 50 → 53, Ø40 → Ø45 → Ø40).
- Kama ölçüleri standart tablodan alındı; kaynakta olmayan pah ve radyus eklenmedi.

## 03-04 · İsim plakası ve dalgalı (S) plaka

Düz bir paslanmaz plaka, sonra aynı plakanın sinüs dalgalı hâli. Dalgalı yüzeye yazı Sar (Wrap) unsuruyla kazındı.

**Öğrenilenler**
- Merkez dikdörtgenle simetrik kurulan plakada genişlik değişince yazı ortada kalıyor.
- Sinüs eğrisinin yay boyu eliptik bir integral; SolidWorks denklemleriyle hesaplanamıyor. Periyot dışarıda sayısal olarak hesaplanıp modele girildi.
- Bu bir katı model, sac değil; açınım alınamıyor. Sınırlama dürüstçe not edildi.

## 05 · Optik cihaz gövdesi (konsept)

Bir ürün fotoğrafı ve dış ölçülerden konsept bir alüminyum kutu gövde (23 unsur) ve A4 teknik resmi.

**Öğrenilenler**
- Unsur sırası et kalınlığını değiştiriyor: radyuslar kabuktan önce verilince köşede et korunuyor, sonra verilseydi yaklaşık 1 mm'ye düşecekti.
- Ölçüler değiştirilince 36 unsurun hiçbiri hata vermedi.

## 06 · Fotoğraftan lazer kesim tablosu

Düşük çözünürlüklü bir fotoğraftan 600 mm'lik tek parça metal duvar tablosu için lazer kesim DXF'i.

**Öğrenilenler**
- Görüntüden vektöre bir hat kuruldu: eşikleme, büyütme, yumuşatma, kontur sadeleştirme (Python, OpenCV, ezdxf).
- Lazere özgü kontroller: en ince metal köprü, en dar oyuk, kesilince düşen ada var mı. 1,15 mm'lik zayıf bir köprü kalınlaştırıldı.

## 07 · Torna pimi

![Torna pimi](../gorseller/07-torna-pim.png)

Yarım kesitten döndürme; M12 kozmetik diş, diş kanalı, uç pahları; kendi şablonum ve özel özellikler.

**Öğrenilenler**
- Kanal taslağı omuza ve uç çapına bağlandı: boy ve çap değişince kanal birlikte kayıyor.
- Hacim Pappus teoremiyle elle hesaplanıp doğrulandı.
- Kozmetik diş boyutu uç çapına bağlanamadı (sınırlama).

## 08 · Sac sensör braketi

![Sac sensör braketi](../gorseller/08-sac-sensor-braketi.png)

M18 sensör için 2 mm paslanmaz L braket ve açınımlı teknik resmi.

**Öğrenilenler**
- `InsertSheetMetalEdgeFlange` boş unsur üretti; tek açık L profil + taban flanşıyla çözüldü. (Bölüm 3'te kenar flanşı da çalıştırıldı.)
- Açınım boyu K faktörüyle elle doğrulandı: 106,71 mm.
- Sac resimlerinde benim tercihim öğrenildi: notta yalnız malzeme ve kalınlık, adet antette.

## 09 · Resimden kama kanallı mil

Bir mil yalnız teknik resminden modellendi; orijinal dosya, çizim bitene kadar açılmadı.

**Öğrenilenler**
- Resimdeki çelişkiler bana soruldu: toplam boy 113 mü 115 mi, delik tek duvarda mı? **"Önce sor" alışkanlığı burada oturdu.**
- Toleranslı ölçüler (h9/H9) kuruldu; hacim orijinalle 0,02 mm³ farkla tuttu.
- Bu deneme, bir sonraki bölümdeki körlemesine test setlerinin habercisiydi.

---

**Bu bölümün özeti:** İlk gün MCP'nin eksikleri doğrudan API çağrılarıyla kapatıldı. Bir hafta içinde "çiz, ölç, değiştir, geri al" akışı her parçada standart hâle geldi.

---

<p align="center"><a href="../README.md#bölümler">İçindekiler</a> · <a href="2-test-setleri.md">Sonraki: Resimden model: körlemesine test setleri →</a></p>
