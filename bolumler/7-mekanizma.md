# 7. Mekanizma serisi (denemeler 39-57)

**Dönem:** 6-9 Aralık 2026

Son seride hedef değişti: artık "modeli kurmak" değil, **SolidWorks'ün mekanizmaları gerçekte nasıl çözdüğünü haritalamak.** Her mekanizma formülle hesaplandı, SolidWorks'te kuruldu ve iki sonuç karşılaştırıldı.

- **D serisi (D1-D5):** Temel mekanizmalar, API'nin normal (statik) çözümüyle.
- **E serisi (E1-E13):** İleri mate'ler ve hareket etüdü (Basic Motion).

## Serinin en önemli bulgusu

| Mate türü | Statik çözüm (API ile konum yazıp yeniden kurma) | Basic Motion |
|---|---|---|
| Dişli, kremayer | ❌ Hareket iletmiyor, **hata da vermiyor** | ✅ Kuramla birebir |
| Vida | ❌ İletmiyor, hata yok | ✅ 3 turda 12,0000 mm |
| Üniversal mafsal | ❌ İletmiyor, hata yok | ✅ Cardan yasasıyla birebir |
| Kayış | ❌ İletmiyor, hata yok | ✅ 1:2 oranla birebir |
| Kam | ✅ İletiyor (4 µm) | ✅ |
| Yuva (slot) | ✅ İletiyor | ✅ |

Ve bütün seri boyunca: **mate hatası 0 iken** yanlış fazda bir dişli, yanlış dalda bir paralelkenar, yanlış kipte bir makas kaldırıcı ve kilitli kollar görüldü.

---

## D serisi

### D1 · Dört çubuk
![Dört çubuk](../gorseller/39-d1-dort-cubuk.png)

- Kapalı döngüde yalnız krankı yazıp yeniden kurunca diğer uzuvlar izliyor, ama krank yazılan açıda kalmıyor (70° yerine 70,6°; büyük adımda 21°'ye kadar sapma). **Gerçekleşen açıyı her zaman geri oku.**
- Çıkışı (sarkacı) yazınca çözücü onu geri çekiyor; hangi bileşeni tutacağını kendi seçiyor.
- Montaj kipini (açık ya da çapraz) mate'ler değil, bileşenlerin ilk yerleşimi belirliyor.

### D2 · Silindirli kol
![Silindirli kol](../gorseller/40-d2-silindirli-kol.png)

- Limitli mesafe mate'i yeniden kurmada konumu her zaman nominale çekiyor.
- Erişim sınırı dışındaki bir konum, bileşenin dönüşüm matrisini kalıcı olarak bozdu; tek çare bileşeni silip yeniden eklemek oldu.
- Limit bastırılıp geçici bir açı mate'iyle sürülünce konum formülle beş haneye kadar tuttu.

### D3 · Disk kam
![Disk kam](../gorseller/41-d3-disk-kam.png)

- 360 noktalı spline ile sikloid profilli kam; kam mate'i ilk denemede kuruldu ve kinematiği 4 µm hassasiyetle taşıdı. Basınç açısı hesapla 0,05° içinde.
- Spline ofseti, eğrilik yarıçapından büyük bir değerde kendini kesen geometri üretmek yerine False döndürüyor; alttan kesme böyle yakalanabiliyor.

### D4 · Düz dişli ve kremayer
![Düz dişli](../gorseller/42-d4-duz-disli.png)

- Evolvent profilli Z20 ve Z40 dişliler ile kremayer.
- Dişli mate oranı API'de **uzunluk biriminde (metre)** giriliyor; 20/40 yazınca 20 m / 40 m oluyor.
- Statik çözümde dişli mate'i hareketi hiç taşımadı, hata da vermedi. Montaj bir kez yanlış fazda "hatasız" olarak kaydedildi.

### D5 · Hareket etüdü kapısı açılıyor
<table>
  <tr>
    <td align="center"><img src="../gorseller/hareket/43-dort-cubuk.gif" width="300" alt="Dört çubuk hareket etüdü"><br><sub>D1 dört çubuk, krank motorla</sub></td>
    <td align="center"><img src="../gorseller/hareket/43-disli-kremayer.gif" width="300" alt="Dişli ve kremayer hareket etüdü"><br><sub>D4 dişli ve kremayer</sub></td>
  </tr>
</table>

- Basic Motion eklentisiz çekirdek SolidWorks'te çalışıyor; API'den kurulabiliyor. Motor hızı rad/s.
- `Calculate()` hemen dönüyor, oynatma arkada sürüyor. Okumak için bitmesini bekle, durdur, sonra her zaman adımına git ve oturmasını bekle.
- D1'deki krank kayması Motion'da yok (0,001° içinde). D4'te statikte çalışmayan dişli Motion'da birebir çalıştı. **Serinin dönüm noktası.**

---

## E serisi

### E1 · Paralelkenar: dal geçişi
![Paralelkenar, hareket etüdü](../gorseller/hareket/44-paralelkenar.gif)

- Statik yolda krank 180°'yi geçince montaj hatasız ve sessizce antiparalelkenara geçti.
- Çare: krank ile sarkaç arasına paralel bir mate eklemek. Motion'da hız sürekliliği zaten paralelkenarda tuttu.

### E2 · Krank-biyel-kızak
![Krank-biyel-kızak, hareket etüdü](../gorseller/hareket/45-krank-biyel-kizak.gif)

- Statikte kızaktan sürmek imkânsız: çözücü krankı tutup kızağı geri çekiyor.
- Doğrusal motor m/s; salınımlı motorda genlik tepeden tepeye.
- Ölü noktadan sonra krankın dönüş yönü belirsiz: gerçek mekanizmadaki belirsizliğin sanal karşılığı.

### E3 · Menteşe ve limit
![Menteşe ve limit](../gorseller/46-e3-mentese-limit.png)

- Limitli açı mate'inin sınırı nominali denetlemiyor: 90° sınıra rağmen 100° yazıldı, hata yok.
- Motion'da limitli mate'li kol motora rağmen hiç dönmedi. **Limit, dayama gibi değil kilit gibi davranıyor.**

### E4 · Dişli oranının yönü
- Tanımdan okunan pay ve payda yer değiştirmiş görünse de fiziksel oran doğru.
- Kural: oranı tanımdan okuma; motorla sür, izleyenin hızından doğrula.

### E5 · Silindir strok uçları
![Silindir strok](../gorseller/48-e5-silindir-strok.png)

25 hareket etüdü:
- Alt montajda sabitlenmiş silindir gövdesi Motion'da bütün mekanizmayı kilitledi.
- Basic Motion'da temas yok: mil gövdenin içine geçebiliyor (girişim 945 mm³).
- **Kritik tuzak:** Bir etüt açıkken bastırılan mate yalnız o etüde ve zaman çubuğunun o anki zamanına yazılıyor. Yeni etüt bunu almıyor. Bu bulgu üzerine bazı eski sınamaların geçersiz olduğu anlaşıldı.

### E6 · Kendi sonuçlarını denetleme
![Etkin etüt](../gorseller/49-e6-etkin-etut.png)

- Önceki denemelerin hangi adımlarının bir etüt açıkken yapıldığının envanteri çıkarıldı; riskli sonuçların hepsi Model sekmesinde yeniden sınandı. Hemen hepsi birebir tekrarlandı.
- Fazla bir mate, bastırılmış başka bir mate'in yokluğunu gizleyebiliyor. Gösterge tasarlarken bütün mate'lerin durumu okunmalı.

### E7 · Vida mate'i
![Vida](../gorseller/50-e7-vida.png)

- Hatve veri nesnesinden yazılamıyor; çalışan yol mate ölçüsünü doğrudan yazmak.
- **Birim tuzağı:** "tur başına mesafe" metre cinsinden (4 yazmak 4 m/tur demek).

### E8 · Makas kaldırıcı
![Makas kaldırıcı](../gorseller/51-e8-makas-kaldirici.png)

10 bileşen, 22 mate, çok döngülü:
- Bileşen eklerken dönüşüm `Object[]` olarak gidince parçalar hatasız ama orijine düştü; `double[]` şart.
- Çok döngüde kipi mate'ler değil başlangıç konumu belirliyor; hatasız ama yanlış kip (üst kat katlanmış) mümkün.
- Tutarlı fazla mate'ler hata vermiyor; tutarsız tek bir mate hatayı döngüdeki 8 mate'e yayıyor.

### E9 · Yuva ve yol mate'leri
![Kulisli kol: krank pimi koldaki yuvada kayıyor](../gorseller/hareket/52-kulis.gif)

- Yuva mate'i statikte de hareketi birebir taşıdı.
- Yol mate'i bu kurulumda API'den 24 denemede de kurulamadı, hata da vermedi.
- Silinen bir etüdün adı yeniden verilince eski motor "hayalet" olarak geri geldi ve çalışmadı.

### E10 · Üniversal mafsal
![Üniversal mafsal](../gorseller/53-e10-universal-mafsal.png)

- 30°, 45° ve 0° kırılma açılarında çıkış hızı ölçüldü; Cardan yasasıyla birebir (30°'de hız oranı 0,866…1,155).
- Mafsalın çatal evresi geometriden değil, mate'in kurulduğu konumdan geliyor.

### E11 · Kayış
![Kayış](../gorseller/54-e11-kayis.png)

- Kayış unsuru API ile kuruldu; kayış boyu formülle tam (588,76 mm).
- "Kayış parçası oluştur" seçeneği betiği durduran bir "Farklı Kaydet" penceresi açtı ve üretilen parçada katı gövde yoktu.

### E12 · Zincir deseni
![Zincir deseni](../gorseller/55-e12-zincir-deseni.png)

- Zincir deseni veri alanlarıyla kurulamadı; doğru ön seçimle kuruldu.
- Kayış boyu sürülünce iki kasnak da sabitken montaj aşırı tanımlandı; bir kasnak serbest bırakılınca merkez mesafesi formülle tam ayarlandı.
- Zincir tam kapanmadı: 2 baklalık fark kaldı.

### E9b · Temiz sınama
![Temiz sınama](../gorseller/56-e9b-temiz-sinama.png)

E8'den beri açık kalan soru küçük, kontrollü sınamalarla kapatıldı:
- Basic Motion bastırmayı zaman içinde değiştirmiyor; etüdün t = 0'daki hâlini bütün süreye uyguluyor.
- **Güvenli sıra:** etüdü kur → zamanı 0'a al → bastır → motoru ekle → hesapla.
- `IsSuppressed` okuması iki yönde de yanıltıcı; bastırmanın etkisi yalnız hareketle doğrulanabiliyor.

### E13 · Çift kardan
![Çift kardan](../gorseller/57-e13-cift-kardan.png)

- İlk kurulumda çift kardan sabit hız vermedi: iki mafsalın sapması birbirini götürmek yerine toplandı (16°'ye kadar).
- İkinci mafsal **ters seçim sırasıyla** kurulunca çatal evresi 90° döndü ve tam sabit hız elde edildi (fark 0,0000°).
- **Kural:** Çift kardanı kurduktan sonra Motion'da giriş ile çıkış arasındaki farkı ölç; sıfır değilse ikinci mafsalı ters sırayla yeniden kur.

---

## Bu bölümün dersi

1. **"Hatasız" doğru demek değil.** Her adımdan sonra konumu formülle karşılaştır.
2. **Tek bileşeni yazıp çözücüye bırakma.** Bütün uzuvları formülden tutarlı yaz ya da geçici açı mate'i veya Motion motoru kullan. Çıkıştan sürmek çalışmıyor.
3. **Önce kaydet, deneme işini kopyada yap.** Seride iki SolidWorks çökmesi ve bellekte bozulan bir belge yaşandı; dosya kaybı olmadı, çünkü her iş kopyada yapılıyordu.
4. **Kendi sonuçlarını denetle.** Bir tuzak bulunduğunda geriye dönüp eski sonuçları yeniden sınamak, serinin en değerli kısmı oldu.

---

<p align="center"><a href="6-cok-ajan.md">← Önceki: Çok ajan ve altyapı</a> · <a href="../README.md#bölümler">İçindekiler</a></p>
