# Modeller

Günlükteki denemelerin SolidWorks dosyaları, STEP ve STL karşılıkları. Klasör numaraları [bölümlerdeki](../README.md#bölümler) deneme numaralarıyla aynı.

| Dosya | Ne için |
|---|---|
| `.SLDPRT` / `.SLDASM` / `.SLDDRW` | SolidWorks 2024 parça, montaj ve teknik resim. Unsur ağacı, adlı ölçüler, mate'ler ve hareket etütleri burada. |
| `.step` | Her parça ve montajın STEP (AP203) kopyası. FreeCAD, Fusion, Onshape ya da herhangi bir STEP görüntüleyicide açılır; yalnız geometri taşır. |
| `.stl` | Üçgen ağ (78 parça, 30 montaj). **GitHub'da dosyaya tıklayınca tarayıcıda 3B açılır**, döndürülüp yakınlaştırılabilir. Montaj STL'leri parçaların montajdaki konumlarıyla tek dosyada birleştirildi. |

## İçerik

| Klasör | İçerik |
|---|---|
| 07, 08, 23, 24, 31 | Basit parçalar: torna pimi, sac braket, lamalar, mil (08, 23 ve 31'de teknik resim de var) |
| 25 | Lama-mil montajı (ilk betikli montaj) |
| 28, 29 | Elmas ve küre parfüm şişeleri (loft, desenli kanal) |
| 33 | Yüzey modellemeyle fare gövdesi |
| 36 | Antetteki parça kodu kutusunun denemesi (parçalar ve resimler) |
| 37 | İki SolidWorks örneğinin paralel çalışma denemesi |
| 39-57 | Mekanizma serisi: dört çubuk, silindirli kol, kam, dişli, paralelkenar, krank-biyel, menteşe, vida, makas kaldırıcı, kulis, kardan, kayış, zincir, çift kardan |

## Açarken

- **SolidWorks 2024 SP1 veya üstü gerekir.** SolidWorks dosyaları eski sürümlerde açılmaz; eski sürümde STEP dosyalarını kullanın (unsur ağacı gelmez, yalnız geometri).
- **Hepsini tek seferde indirmek için** [Sürümler](https://github.com/Olmustur/claude-ile-solidworks/releases/latest) sayfasındaki zip'i kullanın.
- **Montajları klasörüyle birlikte indirin.** Montaj, parçaları kendi klasöründe arar.
- Mekanizma montajlarında hareket etütleri (Basic Motion) var; SolidWorks'te alttaki "Hareket Etüdü" sekmesinden oynatılabilir.
- Bazı mekanizmalar bilerek tam tanımlı değil: hareket serbestlikleri açık bırakıldı.
- Şu dosyaların STEP'i yok, çünkü katı gövdeleri yok: 36'daki üç özellik denemesi parçası (`261202-004`, `261202-005`, `261205-001`), 41'deki alttan kesme sınaması ve 54'teki kayış profili.
