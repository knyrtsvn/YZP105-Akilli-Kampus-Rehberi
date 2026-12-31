# 4 · Bireysel değerlendirme

## 1. Tabelaları tanımak için hangi öğrenme türünü kullanırdım?

**Denetimli öğrenme** kullanırdım. Kütüphane, Laboratuvar ve Öğrenci İşleri tabelalarının fotoğraflarını sırasıyla K, L ve O olarak etiketlerdim. Model, fotoğraf ile doğru sınıf arasındaki ilişkiyi bu örneklerden öğrenirdi.

Aynı tabelanın peş peşe çekilmiş neredeyse aynı fotoğraflarını eğitim ve test kümelerine dağıtmazdım. Bu, modelin yeni bir tabelada nasıl davranacağını ölçmeyi zorlaştırır. Ödevdeki altı kayıt yalnızca tahminleri değerlendirmeye yarıyor. Bir görüntü modeli eğitmek için ayrıca etiketlenmiş fotoğraflara ihtiyaç var.

## 2. CNN ve aktarımlı öğrenme nasıl kullanılabilir?

Bir evrişimli sinir ağı (CNN) fotoğraftaki kenarları, harf biçimlerini ve simgeleri ayırt etmeyi öğrenebilir. Tabelayı görüntüden kırptıktan sonra önceden eğitilmiş bir CNN olan MobileNetV2’yi kullanırdım.

1. Önceden öğrenilmiş görsel özellikleri korumak için ilk aşamada modelin temel katmanlarını sabit tutardım.
2. K, L ve O sınıfları için üç çıkışlı yeni bir sınıflandırma katmanı eğitirdim. Önceden öğrenilen özellikleri bu yeni görevde kullanmak **aktarımlı öğrenme** olurdu.
3. Doğrulama görüntülerinde özellikle laboratuvar ve kütüphane tabelalarının karışıp karışmadığını incelerdim. Gerekirse son katmanların bir kısmını düşük öğrenme hızıyla yeniden eğitirdim. Son başarıyı eğitimde veya ayar yaparken kullanmadığım test görüntülerinde ölçerdim.

## 3. ELIZA ile günümüzdeki büyük dil modelleri arasındaki fark nedir?

Joseph Weizenbaum’un 1966’da tanıttığı ELIZA, cümledeki anahtar sözcüklere göre önceden tanımlanmış kuralları seçiyor ve cümlenin parçalarını yeniden düzenliyordu. Günümüzün üretken büyük dil modelleri, eğitimde öğrendikleri dil örüntülerini ve konuşmanın bağlamını kullanarak bir sonraki metin parçasının olasılıklarını hesaplıyor.

Örneğin bir ziyaretçi “Ödünç aldığım kitabı geri vereceğim” derse kütüphane sözcüğünü kullanmış olmaz. Bir dil modeli buradan olası hedefi çıkarıp “Kütüphaneye mi gitmek istiyorsunuz?” diye sorabilir. ELIZA’da böyle bir yanıtın üretilebilmesi, ilgili kalıbın ve dönüşümün yazılmış olmasına bağlıdır.

## 4. Kampüs rehberinde ne zaman kural tabanlı sistemleri tercih ederim?

Koşulu kesin olarak belirleyebildiğim kararları kurallara bağlarım. D–K kapalıysa yönü ne olursa olsun bu geçişi kaldırırım. Hedef yoksa soru sordururum. Tabelanın güven skoru %80’in altındaysa tahmini incelemeye gönderirim.

Eşik kuralını test etmek için iki varsayımsal değer seçerdim. %79 güvenli bir tahmin incelemeye giderken tam %80 güvenli bir tahmin otomatik kabul edilmeli. Böylece eşik değerinin hangi gruba girdiğini de kontrol edebilirim.

## 5. Yanlış yönlendirmeyi nasıl azaltırdım?

**Önce hedefi doğrular, sonra yolu hesaplar, son olarak tarifi kontrol ederdim.** Başlangıç veya hedef belirsizse ziyaretçiye sorarım. Haritada bulunmayan kantin için yol tarif etmem. Hedef biliniyorsa güncel kapanışları iki yönde de uygulayıp BFS ile en kısa rotayı çıkarırım.

Dil modeli tarifi yazdıktan sonra yer adlarının sırasını ve geçiş sayısını hesaplanan rotayla karşılaştırırım. Böylece hem kapalı bağlantıları hem de gereksiz geçişleri yakalayabilirim.

| Önerilen yol | Kontrol sonucu |
| --- | --- |
| G → A → O → D → K | D–K kapalı. Son geçiş yapılamaz. |
| G → D → O → A → L → K | Yol açık ama 5 adım. BFS ile bulunan 3 adımlık yol daha kısa. |
| G → A → L → K | Üç geçiş de açık ve hedefe en kısa mesafede ulaşılıyor. Bu tarif gösterilebilir. |

Yolda yeni bir kapanış bildirilirse ziyaretçinin o anki konumundan yeniden hesaplama yaparım.

## 6. Ziyaretçilerin kişisel verilerini nasıl korurdum?

Yol tarifi için başlangıç ve hedef yeterli. Ad, öğrenci numarası veya telefon istemezdim. Kamerayı yalnızca tabela alanını alacak şekilde kullanır, kadraja giren kişilerin yüzlerini maskeler, mümkünse görüntüyü cihaz üzerinde işleyip ham kaydı silerdim.

Ziyaretçinin izlediği yolu kimliğiyle ilişkilendirmezdim. Hata takibi için mümkünse yalnızca anonim sayımlar tutardım. Kayıt gerekirse amacını ve saklama süresini açıklardım. Erişimi yetkili kişilerle sınırlar, verileri aktarım sırasında ve depolarken şifreler, süre dolunca silerdim.

## 7. Deneylerde karşılaştığım en önemli hata neydi?

Bence en önemli hata, **ikinci promptun ilk denemesinde modelin K–L bağlantısını yok saymasıydı**. Model bir önceki satırda laboratuvardan kütüphaneye geçen bir yol yazmıştı. Haritada K–L var ve çift yönlü. Dolayısıyla ziyaretçi L’den K’ye gidebilir.

Aynı prompt tekrarlandığında model bu kez doğru yolu verdi. [İki seride de](prompt_deneyleri.md) aynı harita kullanıldığı hâlde sonuç değişti. Bu yüzden tek bir doğru yanıtı yeterli bulmuyorum. Rota hesabını dil modelinden ayrı tutmayı tercih ederim.

## 8. Hangi durumlarda insan kontrolü gerekir?

| Durum | Nasıl hareket ederdim? |
| --- | --- |
| Güven skoru %80’in altında | Verilen eşik kuralına göre 4 ve 6. örnekleri görevliye gönderirim. |
| Skor yüksek fakat tabela, doğrulanmış konumla çelişiyor | 2. örnekteki gibi bir hata yaşanırsa varış bildirimini durdururum. Yeniden okumada çelişki sürerse görevliye sorarım. |
| Geçişin açık olup olmadığı bilinmiyor | Güncel durumu kampüs görevlisi doğrulayana kadar bu yolu önermem. |
| Hedef haritada yok veya soruyla netleşmiyor | Kullanıcı isterse danışma noktasına ulaşmasına yardımcı olurum. |
| Geçerli bir yol bulunamıyor | Doğrulanamayan bir tarif vermem. Görevliden güncel yol bilgisi isterim. |

Ödevdeki %80 eşiği tek başına uygulandığında 2. örnek otomatik kabul ediliyor. Konumla çelişen yüksek güvenli tahminleri ayrıca incelemek, [model analizinden](model_analizi.md) sonra önerdiğim ek bir önlem.

## Yararlanılan kaynaklar

- [TensorFlow · Aktarımlı öğrenme ve ince ayar](https://www.tensorflow.org/tutorials/images/transfer_learning)
- [Joseph Weizenbaum · ELIZA, 1966, özgün makale](https://web.stanford.edu/class/cs124/p36-weizenabaum.pdf)
- [Google · Büyük dil modellerine giriş](https://developers.google.com/machine-learning/crash-course/llm/index)
- [Kişisel Verileri Koruma Kurumu · Veri güvenliğine ilişkin yükümlülükler](https://www.kvkk.gov.tr/Icerik/2040/Veri-Guvenligine-Iliskin-Yukumlulukler)

[← Prompt deneyleri](prompt_deneyleri.md) · [İçindekiler](README.md) · [Deney kanıtları](kanitlar/)
