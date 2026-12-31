# 2 · Yön tabelası modelinin analizi

Model 6 tabelanın **3’ünü doğru** tanıdı. Kütüphane dediği 3 tabeladan ise **yalnızca 1’i** gerçekten kütüphaneye aitti. Bu iki hesap farklı soruları yanıtlıyor.

## Tahminler ve inceleme kararı

Sınıflar **K** (Kütüphane), **L** (Laboratuvar) ve **O** (Öğrenci İşleri). Gerçek etiketle modelin tahmini aynıysa sonuç doğru. Sistem, güven skoru **%80 ve üzerinde** olan tahminleri otomatik kabul ediyor.

| Örnek | Gerçek sınıf | Tahmin | Güven | Sonuç | Sistemin kararı |
| ---: | :---: | :---: | ---: | --- | --- |
| 1 | K | K | %93 | Doğru | Otomatik kabul |
| **2** | **L** | **K** | **%84** | **Yanlış** | **Otomatik kabul** |
| 3 | O | O | %92 | Doğru | Otomatik kabul |
| 4 | K | L | %55 | Yanlış | İnsan kontrolü |
| 5 | L | L | %95 | Doğru | Otomatik kabul |
| 6 | O | K | %52 | Yanlış | İnsan kontrolü |

## Doğruluk (Accuracy)

Doğru tahminler **1, 3 ve 5**. Yanlış tahminler **2, 4 ve 6**.

**Doğruluk = Doğru tahmin sayısı / Toplam örnek sayısı = 3 / 6 = 0,50 = %50.**

## Kütüphane sınıfı için kesinlik (Precision)

Model “Bu tabela K” dediğinde ne sıklıkla haklı çıktı?

1. **K tahminlerini seçtim.** Model 1, 2 ve 6. örneklerde K tahmin etti.
2. **Doğru pozitifleri saydım.** 1. örnekte gerçek sınıf da K. Bu yüzden **TP = 1**.
3. **Yanlış pozitifleri saydım.** 2. örnek gerçekte L, 6. örnek gerçekte O. Bu yüzden **FP = 2**.
4. **Kesinlik(K) = TP / (TP + FP) = 1 / (1 + 2) = 1 / 3 ≈ %33,33.**

**4. örnekte** gerçek sınıf K, modelin tahmini L. Bu örnek K açısından yanlış negatiftir (FN). Model K demediği için kesinlik hesabının paydasına girmez.

### Karışıklık matrisiyle kontrol

Satırlar gerçek sınıfı, sütunlar tahmini gösteriyor. Her hücrede örnek sayısı var.

| Gerçek sınıf | K tahmini | L tahmini | O tahmini | Toplam |
| --- | ---: | ---: | ---: | ---: |
| K | **1** | 1 | 0 | 2 |
| L | 1 | **1** | 0 | 2 |
| O | 1 | 0 | **1** | 2 |
| Toplam | **3** | 2 | 1 | **6** |

Köşegendeki 1 + 1 + 1 doğru tahminlerin sayısını veriyor. K sütununda toplam 3 tahminin yalnızca üstteki 1’i doğru. Bu da iki hesabı doğruluyor.

## %80 eşiği yanlış yönlendirmeyi önledi mi?

| İşlem | Örnekler | Doğru | Yanlış |
| --- | --- | ---: | ---: |
| Otomatik kabul (≥ %80) | 1, 2, 3, 5 | 3 | 1 |
| İnsan kontrolü (< %80) | 4, 6 | 0 | 2 |

Sistem üç hatanın ikisini incelemeye gönderdi. **2. örnekteki hata ise otomatik kabul edildi.** Otomatik kabul edilen dört tahminin üçü doğru olduğu için bu grubun doğruluğu **3 / 4 = %75**. Altı örneğin tamamında modelin doğruluğu hâlâ **%50**. İnsan incelemesinin sonucu verilmediği için inceleme sonrasındaki doğruluğu hesaplayamam.

### En riskli hata

Model 2. örnekte laboratuvar tabelasını **%84 güvenle kütüphane** sandı. Ziyaretçi G → A → L → K rotasında laboratuvara geldiğinde rehber bu tahmine dayanarak “Kütüphaneye ulaştınız” diyebilir. Oysa bir geçiş daha var.

Güven skoru, modelin kendi tahminine ne kadar güvendiğini yansıtır. Skorları iyi ayarlanmış bir modelde bile %84 civarında güven verilen çok sayıda benzer tahminin bir kısmı yanlış çıkabilir. Tek bir tabelanın doğru okunacağı garanti edilemez. Tabelaların birbirine benzemesi, yansıma veya farklı bir çekim açısı bu tür bir hataya yol açabilir. Görüntüler verilmediği için 2. örneğin kesin hata nedenini bilemiyorum.

**Önerim, tanınan tabelayı rotada beklenen durakla karşılaştırmak.** Örneğin ziyaretçinin asansörden sonra yalnızca bir geçiş yaptığı doğrulanmışsa K’ye ulaşmış olması mümkün değil. Çünkü A ile K arasında doğrudan bağlantı yok. Bu durumda %84 skora rağmen varış bildirimi durdurulmalı ve tabela yeniden kontrol edilmeli.

Kaynaklar · [scikit-learn, Sınıflandırma ölçütleri](https://scikit-learn.org/stable/modules/model_evaluation.html) · [Güven skorlarının kalibrasyonu](https://scikit-learn.org/stable/modules/calibration.html)

[← Rota ve kurallar](rota_ve_kurallar.md) · [İçindekiler](README.md) · [Prompt deneyleri →](prompt_deneyleri.md)
