# 6. Çok ajan ve altyapı (denemeler 30, 32, 35, 37, 38)

**Dönem:** 25 Kasım - 9 Aralık 2026

Bir noktadan sonra işler tek bir ajana sığmayacak kadar büyüdü. Bu bölüm, birden fazla ajanın aynı SolidWorks üzerinde nasıl çakışmadan çalıştığını anlatıyor.

## Düzen

- **Bir lider oturum** görevleri dağıtıyor, kararları topluyor ve bana raporluyor.
- **Uzman ajanlar** kendi parçasını çiziyor ve kendi notunu yazıyor.
- **Bağımsız denetçiler** işi yapmayan ajanlardan oluşuyor; plana ve sonuca bakıyor.
- **SolidWorks kilidi:** Aynı anda yalnız bir ajan SolidWorks'e yazabiliyor; diğerleri sırada bekliyor.
- **Karar listeleri:** Büyük işlerde sorular numaralanıp bana soruluyor (K1, K2, …); verdiğim cevaplar bağlayıcı belge oluyor.

## 30 ve 32 · Aynı görev, iki yaklaşım: oyuncu faresi

Yalnız bir elektronik kartın STEP dosyası verilerek 3B yazıcıda basılabilir bir oyuncu faresi kabuğu tasarlandı: alt ve üst kabuk, sağ ve sol tuş, yan tuşlar, DPI tuşu, tekerlek. Teslimde hareketli montaj, STEP ve parça başına STL vardı.

**İlk deneme (30), tek akış:**
- KiCad kaynaklı STEP montajını içe aktarmanın güvenilir bir yolu bulunamadı. "Kayıt tamam" mesajı içeriğin geldiğini kanıtlamıyor; dosya boyutu ve gövde sayısı ayrıca denetlenmeli. Çözüm: STEP'i Python ile ayrıştırıp sade bir referans parça çizmek.
- SolidWorks 2024'ün Türkçe STEP dışa aktarımı karışık kodlama yazıyor; küçük bir düzeltme betiği gerekti.
- Dönen tuşta durdurucu hesabında doğrusal yaklaşım dar payda %1,3 hata veriyor; rijit dönme bağıntısı gerekli.

**İkinci deneme (32), açık roller:**
- PCB ve alt kabuk, üst kabuk, tuşlar, küçük parçalar ve montaj/dışa aktarma için ayrı ajanlar; her biri kendi notunu yazdı, sonda notlar birleştirildi.
- 9 bileşen, 18 mate; baskı yönü ve destek tablosu da çıkarıldı.
- Plastik kabukta bilinçli bir istisna: eşit et kalınlığı için radyuslar kabuktan önce.
- Üç tur sonunda bütün parçalarda denetim "sorun yok" dedi; STL hacimleri SolidWorks'ten en çok %0,14 farklıydı.

## 35 ve 38 · Reçeteden makine kurmak

Bu iki denemede kendi arşivimdeki iki konveyör, yazılı bir "reçete" ile sıfırdan yeniden kuruldu. Birinde 16 parça, 177 bileşenli bir montaj ve 16 teknik resim çıktı; diğeri 21 parça ve 5 alt montajla hâlâ sürüyor.

> Bu makinelerin dosyaları ve görselleri depoya konmadı. Yalnız süreç dersleri:

- **Bağımsız denetim gerçek hata yakalıyor.** İlk turda arşivle farklı delik sayıları ve aralıkları, kardeş parçalar arasında unsur sırası farkı ve eksik özellikler bulundu.
- **Büyük işte "güncel durum" bloğu:** Her adımdan sonra güncellenen bir durum notu sayesinde oturum kesilse de iş üç gün sonra kaldığı yerden sürdü.
- **Ölçüm tanımları yazılı karara bağlanmalı.** "Kol boyu nereden ölçülür?" gibi bir soru yanlış yorumlanınca bütün montaj kayıyor.
- Teknik resim API'si: kama genişliğine ISO geçme (`SetFitValues('P9')`), sonradan eklenen deliğe merkez işareti, büküm notunu çizgi boyunca kaydırma.
- Antetteki dosya adı bağı aynı adlı bir özellikle geçersiz kılınamıyor; yalnız şablon değişikliğiyle çözülüyor ([Bölüm 4](4-sablonlar.md)'teki 36. denemeye yol açtı).

## 37 · İki SolidWorks'ü aynı anda çalıştırmak

![İki SW ölçüm plakası](../gorseller/37-iki-sw-olcum-plakasi.png)

Aynı bilgisayarda iki SolidWorks örneği açıkken iki betik aynı anda parça kurabilir mi?

- Doğru örneğe bağlanmak için Çalışan Nesne Tablosu'ndaki (ROT) `SolidWorks_PID_<pid>` girdisi kullanıldı. PID'siz bağlanan betik yanlış örneğe gidebiliyor.
- **Ölçüm:** İki iş birlikte %15-20 yavaşlıyor; toplamda 1,68 kat hızlanma.
- İlk denemede sabit beklemeler yüzünden iş sıralı gibi görünmüştü; ortak bir başlatma sinyaliyle paralellik açıkça görüldü.
- Günlüğü canlı izlemek (`tail -f`) dosyayı kilitledi, betik `finally` bloğunda çöktü ve ikinci örnek açık kaldı. **Ders:** `finally` hiçbir zaman hata verebilecek bir işe bağlı olmamalı.
- ROT'ta görünmek "hazır" demek değil; ilk belgeyi açmak birkaç saniye daha sürüyor.
- Sonuç kalıcı bir "örnek havuzu" oldu: her ajan kendi SolidWorks örneğine kilit atarak çalışıyor.

> Birden fazla SolidWorks örneği çalıştırmadan önce kendi lisans koşullarınızı kontrol edin.

## Bu bölümün dersi

Çok ajan, ancak net rollerle, bağımsız denetimle ve yazılı kararlarla işe yarıyor. Aksi hâlde iş hızlanmıyor, yalnız karışıyor.

---

<p align="center"><a href="5-serbest-form.md">← Önceki: Serbest form ve ürün modelleme</a> · <a href="../README.md#bölümler">İçindekiler</a> · <a href="7-mekanizma.md">Sonraki: Mekanizma serisi →</a></p>
