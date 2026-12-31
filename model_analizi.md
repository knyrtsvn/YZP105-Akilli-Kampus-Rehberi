# 2 · Yön tabelası modelinin analizi

K, Kütüphane’yi, L, Laboratuvar’ı, O ise Öğrenci İşleri’ni gösteriyor. Bir tahmini değerlendirirken önce gerçek sınıfla tahminin eşleşmesine baktım. Güven skorunu yalnızca sistemin hangi tahminleri otomatik kabul edeceğini belirlemek için kullandım.

| Örnek | Gerçek | Tahmin | Güven | Sonuç | %80 eşiğine göre işlem |
| --- | :---: | :---: | ---: | --- | --- |
| 1 | K | K | %93 | Doğru | Otomatik kabul |
| 2 | L | K | %84 | **Yanlış** | **Otomatik kabul** |
| 3 | O | O | %92 | Doğru | Otomatik kabul |
| 4 | K | L | %55 | Yanlış | İnsan kontrolü |
| 5 | L | L | %95 | Doğru | Otomatik kabul |
| 6 | O | K | %52 | Yanlış | İnsan kontrolü |

## Doğruluk (Accuracy)

- Doğru tahminler 1, 3 ve 5. Toplam 3 örnek.
- Yanlış tahminler 2, 4 ve 6. Toplam 3 örnek.

**Doğruluk = Doğru tahmin sayısı / Tüm tahminler = 3 / 6 = 0,50 = %50.**

## Kütüphane sınıfı için kesinlik (Precision)

Model bir tabelaya “Kütüphane” dediğinde kaç kez haklı çıktı?

1. Tahmin sütununda K yazan kayıtları seçtim. Bunlar 1, 2 ve 6.
2. Bunların yalnızca birinde gerçek sınıf K. Örnek 1 doğru pozitif olduğu için **TP = 1**.
3. Örnek 2 gerçekte L, örnek 6 gerçekte O. İkisi de yanlış pozitif olduğu için **FP = 2**.
4. **Precision(K) = TP / (TP + FP) = 1 / (1 + 2) = 1 / 3 ≈ %33,33.**

Örnek 4’ün gerçek sınıfı K olduğu hâlde model L demiş. Bu bir yanlış negatif (FN). Model bu örnekte K tahmin etmediği için kayıt, K kesinliğinin paydasına girmez.

## Güven eşiği neyi değiştirdi?

**%80 ve üzeri** olan 1, 2, 3 ve 5 otomatik kabul edilir. **%80’in altında** kalan 4 ve 6 insan kontrolüne gider. Otomatik kabul edilen dört tahminin üçü doğru olduğundan bu alt kümede doğruluk 3 / 4 = **%75** olur. Altı örnek için hesaplanan genel doğruluk hâlâ %50’dir.

**En riskli örnek 2.** Model laboratuvar tabelasını %84 güvenle kütüphane olarak tanıdı. G → A → L → K rotasında bu hata olursa rehber, ziyaretçi henüz laboratuvardayken “Kütüphaneye ulaştınız” diyebilir. Oysa bir geçiş daha gerekiyor.

Güven skoru modelin tahminine verdiği sayısal değerdir. Gerçek başarı oranıyla ne kadar örtüştüğü ayrıca ölçülmelidir. Benzer yazı tipleri, yansıma veya eğitimde görülmeyen bir çekim açısı yüksek güvenli bir yanlışa yol açabilir. Altı kayıtta görüntüler bulunmadığı için bu hatanın kesin nedenini bilmiyoruz. Daha fazla etiketli örnekle farklı güven aralıklarındaki başarıyı ölçer, konumla çelişen tahminleri yüksek skorda bile doğrulamaya gönderirdim.

[← Rota ve kurallar](rota_ve_kurallar.md) · [İçindekiler](README.md) · [Prompt deneyleri →](prompt_deneyleri.md)
