# 2. Resimden model: körlemesine test setleri (denemeler 10, 11, 14)

**Dönem:** 22-23 Kasım 2026

Bu, günlüğün en ölçülebilir kısmı. Soru şuydu: Claude, yalnız bir teknik resme bakarak bir parçayı **benim çizeceğim gibi** çizebilir mi?

## Yöntem

1. Kendi arşivimden, daha önce çizdiğim 10 parça seçildi: sac, torna, talaşlı ve kaynaklı karışık.
2. Claude her parçayı **yalnız PDF teknik resminden** modelledi. Orijinal dosyayı görmedi.
3. Çizim bitince orijinal dosya salt okunur açılıp karşılaştırıldı: hacim, unsur ağacı, taslak düzlemleri, ölçü referansları, adlandırma.
4. Her hata sınıflandırıldı ve çıkan dersler skill'e (ajanın kural kitabına) işlendi.
5. Aynı işlem yeni 10 parçayla iki kez daha tekrarlandı.

> Bu parçaların dosyaları ve resimleri depoya konmadı. Aşağıdaki sayılar karşılaştırma sonuçlarıdır.

## Sonuçlar

| Ölçüt | Set 1 | Set 2 | Set 3 |
|---|---|---|---|
| Taslak düzlemi bana uyan parça | 2/10 | 5/10 | **9/10** |
| Unsur ağacı uyumu "iyi" olan parça | 1/10 | 2/10 | **5/10** |
| Alışkanlıktan gelen hata | 35 | — | **15** |
| API kaynaklı veri hatası olan parça | 7 | 3 | — |
| Sorduğu soruların doğruluğu | — | %80 | %74 |

![Öğrenme eğrisi: üç test setinde taslak düzlemi ve unsur ağacı uyumu, alışkanlıktan gelen hata](../gorseller/ogrenme-egrisi.png)

## Set 1: Hacim tuttu, model tutmadı

- 10 parçanın 7'sinde hacim birebir tuttu, ama **unsur ağacı hiçbirinde tam tutmadı.**
- Farkların çoğu tekrarlayan alışkanlıklardan geliyordu: hangi düzlemde başlanacağı, pahın yeri, aynalama yerine iki ayrı unsur kullanılması.
- 7 parçada hacim doğruyken unsur verisi yanlıştı: kozmetik diş çapı, diş bitişi, boşaltma tipi, ölçü adı. **Hacim kontrolü bunları yakalamıyor.**
- En pahalı hata: genel bir kuralın parçaya özgü kanıtın önüne geçmesi. Kaynaklı bir parçada profil derinliği varsayılınca hacim %313 saptı.

## Set 2: Kuralların yarısı yanlış çıktı

- Resimden kurulabilecek ortak geometri 10/10 birebir tuttu (set 1'de 6/10).
- Ama önemli bir öz eleştiri çıktı: **set 1'den genellenen kuralların yaklaşık yarısı tutmadı.** 72 hatanın 29'u kuralın kendisinin yanlış olmasından geliyordu.
- Sebep: parçalar farklı dönemlerde ve farklı amaçlarla çizilmişti; alışkanlıklarım parçadan parçaya değişiyordu.
- Bundan sonra kurallar "kesin kural" değil, **"varsayılan + emin değilsen sor"** biçiminde yazıldı. Kardeş parçanın ve aynı projenin kanıtı genel istatistiğin önüne kondu.

## Set 3: Kural kitabı donduruldu

- Bu kez skill değiştirilmeden kullanıldı.
- Taslak düzlemi uyumu 9/10'a, iyi ağaç uyumu 5/10'a çıktı; alışkanlık hatası 35'ten 15'e indi.
- Birebir hacim 3/10'a düştü, ama bu bir gerileme değil: farklar resimde olmayan bilgiden geliyordu (eski resim, görünmeyen arka yüz, sonradan eklenen delik). Resimden kurulabilecek geometri 8/10 tuttu.
- En açık kanıt kardeş bir parçada: set 2'de 6 delik grubunun 5'i tutmamıştı, set 3'te 4'ü birebir tuttu.
- **Kalan zayıflıklar:** delik konumlarında ölçü referansı (19 grubun 10'u tutmadı), sac köşe ve büküm ayrıntısı.

## Bu bölümün dersi

"Aynı şekli çizmek" kolay; "benim çizeceğim gibi çizmek" zor. Asıl ölçüt hacim değil; ağaç, referanslar ve alışkanlıklar. Bunu öğretmenin yolu da genel kurallar değil, kanıta dayalı varsayılanlar ve doğru zamanda sorulan sorular.

---

<p align="center"><a href="1-ilk-adimlar.md">← Önceki: İlk adımlar</a> · <a href="../README.md#bölümler">İçindekiler</a> · <a href="3-api-dedektifligi.md">Sonraki: API dedektifliği →</a></p>
