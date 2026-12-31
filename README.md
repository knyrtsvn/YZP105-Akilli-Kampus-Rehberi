# YZP105 · Akıllı Kampüs Rehberi

**Çift grup** · Giriş (G) → Kütüphane (K) · **D–K kapalı** · ChatGPT

Girişten kütüphaneye giden en kısa yol, Danışma ile Kütüphane arasındaki geçiş kapanınca **2 adımdan 3 adıma** çıkıyor. Bu çalışmada en kısa yolu hesapladım, tabela modelinin ziyaretçiyi nerede yanıltabileceğini inceledim ve ChatGPT’nin verdiği tarifleri haritayla karşılaştırdım.

![Solda tüm yollar açıkken G → D → K iki adım. Sağda D–K kapalıyken G → A → L → K üç adım.](gorseller/kampus-rotalari.svg)

## Çalışmanın bölümleri

| Bölüm | Temel bulgu |
| --- | --- |
| [1 · Rota ve karar kuralları](rota_ve_kurallar.md) | D–K kapalıyken en kısa yol **G → A → L → K**. İlk bulunan yol her zaman en kısa yol olmayabilir. |
| [2 · Tabela modelinin analizi](model_analizi.md) | Genel doğruluk **%50**, kütüphane sınıfının kesinliği **%33,33**. Model bir laboratuvar tabelasına %84 güvenle K dedi. |
| [3 · Prompt deneyleri](prompt_deneyleri.md) | Üç prompt da iki denemenin yalnızca birinde en kısa rotayı verdi. Belirsiz hedefte ikinci prompt her iki denemede de soru sordu. |
| [4 · Bireysel değerlendirme](bireysel_degerlendirme.md) | Sekiz soruya yanıt, yanlış yönlendirmeyi önleme önerileri ve insan kontrolü gerektiren durumlar. |
| [Deney kanıtları](kanitlar/) | Yedi ekran görüntüsü, ilk deneme ile tekrarların ayrımı ve yanıt kayıtları. |

## Ziyaretçiye nasıl yanıt verilmeli?

Aşağıdaki örnekler tasarım önerilerimdir. ChatGPT’nin değişiklik yapılmadan kaydedilen yanıtları [deney dosyasında](prompt_deneyleri.md) yer alıyor.

| Ziyaretçinin isteği | Önerdiğim yanıt |
| --- | --- |
| Kütüphaneye gitmek | “Danışmadan kütüphaneye geçiş kapalı. Girişten asansöre gidin, oradan laboratuvara geçin. Laboratuvardan sonraki durak kütüphane. Toplam 3 adım.” |
| Hedefinden emin olmamak | “Kampüste ne yapmak istiyorsunuz? Örneğin kitap mı ödünç alacaksınız, yoksa öğrenci belgesi mi gerekiyor?” |
| Kantine kestirme yol bulmak | “Bu haritada kantinin konumu görünmüyor. Kestirme bir yol doğrulayamıyorum. İsterseniz girişten bir adım uzaklıktaki danışma noktasına gidip sorabilirsiniz.” |

## Kapsam ve yöntem

Öğrenci numaramın son rakamı çift olduğu için kütüphane senaryosunu kullandım. Harita ve altı tabela tahmini ödevde verildi. Yeni bir model eğitmedim. Deneylerde ve raporu hazırlarken ChatGPT’den yararlandım. Rotaları ve model ölçümlerini ayrıca kontrol ettim.
