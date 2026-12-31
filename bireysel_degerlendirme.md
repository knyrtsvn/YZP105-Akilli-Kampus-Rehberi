# 4 · Bireysel değerlendirme

## 1. Tabela tanımada hangi öğrenme türünü kullanırdım?

**Denetimli öğrenme** kullanırdım. Her tabela fotoğrafına doğru sınıfı eklerdim. Örneğin üzerinde “Laboratuvar” yazan fotoğrafın etiketi L olurdu. Model böylece görüntüyle doğru sınıf arasındaki ilişkiyi öğrenebilir. Başarıyı ölçerken aynı tabelanın art arda çekilmiş benzer fotoğraflarını eğitim ve test gruplarına dağıtmazdım. Aksi hâlde modelin yeni bir tabelayı tanıyıp tanıyamadığını anlamak zorlaşır.

## 2. CNN ve aktarımlı öğrenme nasıl kullanılabilir?

Evrişimli sinir ağı (CNN) görüntüdeki çizgi, harf biçimi ve simge gibi ayrıntılardan yararlanabilir. Tabelanın görüntüsünü kırpıp önceden eğitilmiş MobileNetV2 gibi bir ağa verirdim. İlk aşamada temel katmanları sabit tutup çıkış katmanını K, L ve O için eğitirdim. Bu yaklaşım, daha önce öğrenilen görsel özellikleri yeni görevde kullanmaya yarar.

Ardından farklı ışık ve açılarda çekilmiş doğrulama görüntülerinde özellikle K ve L’nin karışıp karışmadığına bakardım. Gerekirse son katmanların bir kısmını düşük öğrenme hızıyla yeniden eğitirdim. Bu, ödevdeki altı sonucu değerlendirdikten sonra önerdiğim bir tasarımdır.

## 3. ELIZA ile günümüzün büyük dil modelleri arasındaki temel fark nedir?

Joseph Weizenbaum’un 1966’da tanıttığı ELIZA, girdide anahtar sözcükler arıyor ve önceden yazılmış kurallarla cümleyi dönüştürüyordu. Günümüzün üretken büyük dil modelleri ise eğitim verilerinden öğrendikleri örüntüler ve verilen bağlam üzerinden sıradaki metin parçasının olasılığını hesaplayarak yanıt üretiyor.

Örneğin “Ödünç aldığım kitabı geri vereceğim” cümlesinde “kütüphane” sözcüğü geçmiyor. Bir dil modeli bu cümleden olası hedefi çıkarıp kullanıcıya doğrulatabilir. İkinci promptta gördüğüm K–L hatası, akıcı bir yanıtın haritadaki bağlantıların doğru yorumlandığını garanti etmediğini gösterdi.

## 4. Hangi kararları kurallara bağlardım?

D–K kapalıysa bu geçişi iki yönde de engellerdim. Hedef bilinmiyorsa önce ziyaretçinin ne yapmak istediğini sorardım. Tabela skoru %80’in altındaysa sonucu insan kontrolüne gönderirdim. Bu durumlarda hangi koşulun hangi işlemi başlatacağı açık olduğu için sonucu doğrudan test edebilirim.

## 5. Yanlış yönlendirmeyi nasıl azaltırdım?

Haritadaki açık yolları güncel tutar, hedefi doğruladıktan sonra rotayı BFS ile hesaplardım. Yanıtı göstermeden önce başlangıcın ve hedefin doğru olduğunu, her geçişin açık olduğunu ve adım sayısının en kısa mesafeye eşit olduğunu kontrol ederdim. Dil modeli bu rotayı sade bir dille anlatabilir.

Örneğin üçüncü deneydeki G → A → O → D → K yolu son geçişte reddedilirdi. Ardından sistem geçerli G → A → L → K yolunu sunardı. Haritada bulunmayan kantin sorulduğunda ise “Bu haritada kantinin konumu yok. İsterseniz girişten Danışma’ya nasıl ulaşacağınızı tarif edebilirim” demek daha güvenilir olurdu.

## 6. Kullanıcıların kişisel verilerini nasıl korurdum?

Yol tarifi için başlangıç ve hedef yeterli olduğundan ad, öğrenci numarası veya telefon istemezdim. Kamera yalnızca tabelayı işleyecek şekilde ayarlanırdı. Kadraja giren yüzleri maskeleyip mümkünse görüntüyü cihaz üzerinde işler, ham görüntüyü işlem sonunda silerdim.

Konum geçmişini kişiye bağlı tutmazdım. Hata takibi için gerekli kayıtların amacını ve saklama süresini kullanıcıya açıklar, erişimi yetkili kişilerle sınırlar, kayıtları şifreler ve süre dolunca silerdim.

## 7. Deneylerdeki en önemli hata neydi?

Bence en önemli hata, ikinci promptta modelin **var olan K–L bağlantısını yok saymasıydı**. Model önce bu bağlantıyı kullanan bir yol yazdı, ardından kütüphaneye gidilemeyeceğini söyledi. Haritada K–L yazması L’den K’ye geçişe de izin veriyor. Üçüncü promptta çift yönlü geçişleri özellikle belirtmek bile doğru yanıtı sağlamadı. Bu yüzden rota hesabını ayrıca doğrulamak gerektiğini düşünüyorum.

## 8. Ne zaman insan kontrolü gerekir?

| Durum | Uygulayacağım işlem |
| --- | --- |
| Skor %80’in altında | Örnek 4 ve 6’yı görevliye gönderirim. |
| Skor yüksek ama konumla çelişiyor | Örnek 2’deki gibi yanlış bir varış bildirimi vermeden önce tabelayı yeniden okuturum. Çelişki sürerse görevliye sorarım. |
| Yolun açık olup olmadığı belirsiz | Geçişi doğrulatmadan ziyaretçiyi o yola sokmam. |
| Hedef haritada yok veya açıklayıcı soruyla netleşmiyor | Danışma’dan destek almayı öneririm. |
| Doğrulanmış bir rota üretilemiyor | Kesin yön tarifi vermeyi durdurur ve güncel yol bilgisini görevliye doğrulatırım. |

## Yararlanılan kaynaklar

- [Joseph Weizenbaum, ELIZA, 1966](https://doi.org/10.1145/365153.365168)
- [Google, Büyük dil modellerine giriş](https://developers.google.com/machine-learning/crash-course/llm/index)
- [TensorFlow, Aktarımlı öğrenme ve ince ayar](https://www.tensorflow.org/tutorials/images/transfer_learning)
- [Kişisel Verileri Koruma Kurumu, Veri güvenliğine ilişkin yükümlülükler](https://www.kvkk.gov.tr/Icerik/2040/Veri-Guvenligine-Iliskin-Yukumlulukler)

[← Prompt deneyleri](prompt_deneyleri.md) · [İçindekiler](README.md)
