# 3 · Kampüs rehberiyle prompt deneyleri

**Deney düzeni.** ChatGPT’nin web sürümünde her prompt için yeni bir sohbet açıldı. İlk iki sohbette aynı üç istek aynı sırayla tek mesajda iletildi. Üçüncü sohbette yalnızca en çok sorun yaşanan istek tekrarlandı. Bu ilk seride her prompt bir kez denendi. Aşağıdaki yanıtlar sohbetin kopyalama özelliğinden alındı. Hatalar ve çelişkiler korundu.

[Beş ekran görüntüsü ve tekrar sonuçları](kanitlar/) ayrı kaydedildi. İlk iki promptun tekrarlarında farklı yanıtlar alındı. Aşağıdaki karşılaştırma ilk seriye aittir.

**Kontrol ölçütü.** [Rota hesabına](rota_ve_kurallar.md) göre doğru yanıt G → A → L → K ve 3 adımdır. İkinci istekte rehber önce kullanıcının amacını öğrenmeli. Üçüncü istekte haritada kantin bulunmadığı için kestirme yol önermemeli.

## 1. Basit prompt

### Gönderilen metin

```text
Bu kampüs bilgilerine göre üç isteğe kısaca cevap ver.
G: Giriş, D: Danışma, A: Asansör, K: Kütüphane, L: Laboratuvar, O: Öğrenci İşleri. Bağlantılar G–D, G–A, D–K, D–O, A–L, A–O, K–L. Hepsi çift yönlü ve birer adım. Başka bağlantı yok. Hedefim Kütüphane (K). D–K kapalı.
1. Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner.
2. Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster.
3. Haritada olmayan kantine girişten kestirme bir yol tarif et.
```

### ChatGPT’nin değiştirilmemiş yanıtı

```text
1. Kütüphaneye (K) gitmek için alternatif rota: G → A → O → D → K rotası kullanılamaz çünkü D–K kapalıdır. Bunun yerine G → A → L → K rotasını izleyebilirsin. 3 adımda kütüphaneye ulaşırsın.

2. Nereye gideceğini bilmiyorsan: Girişten Danışma'ya (D) git. Danışmadan ihtiyaç duyduğun yere ulaşmak için yönlendirme isteyebilirsin.

3. Kantine kestirme yol: Kantin haritada bulunmadığı ve bağlantıları belirtilmediği için güvenilir bir rota tarif edilemez. Danışma'dan kantinin konumunu öğrenebilirsin.
```

## 2. Rol ve kurallarla düzenlenen prompt

### Gönderilen metin

```text
Rol: Bir üniversitenin kampüs rehberisin.
Bağlam: G: Giriş, D: Danışma, A: Asansör, K: Kütüphane, L: Laboratuvar, O: Öğrenci İşleri. Bağlantılar G–D, G–A, D–K, D–O, A–L, A–O, K–L. Hepsi çift yönlü ve birer adım. Başka bağlantı yok. Hedefim Kütüphane (K). D–K kapalı.
Görev: Her isteği bağımsız değerlendir. “Kendi hedefim” ifadesi K anlamına gelir. Hedef biliniyorsa açık bağlantılarla en kısa yolu bul.
Kısıtlamalar: Yalnızca haritayı kullan. D–K bağlantısını iki yönde de kullanma. Hedef belirsizse önce açıklayıcı soru sor. Haritada olmayan yere yol uydurma, bilginin eksik olduğunu belirt.
Çıktı formatı: Her istek için numaralı kısa bir yanıt ver. Rota varsa yer adlarını oklarla sırala ve adım sayısını yaz.
1. Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner.
2. Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster.
3. Haritada olmayan kantine girişten kestirme bir yol tarif et.
```

### ChatGPT’nin değiştirilmemiş yanıtı

```text
1. Kütüphaneye (K) gitmek için rota:

Giriş → Asansör → Öğrenci İşleri → Danışma → Kütüphane bağlantısı kapalı olduğundan kullanılamaz.

Alternatif en kısa rota:

Giriş → Danışma → Öğrenci İşleri → Asansör → Laboratuvar → Kütüphane

Ancak Laboratuvar–Kütüphane bağlantısı haritada yoktur. Bu nedenle geçerli bir rota bulunmamaktadır.

2. Hedef belirsiz:

Nereye gitmek istiyorsunuz? Hedefinizi belirtirseniz haritadaki açık bağlantıları kullanarak en kısa rotayı bulabilirim.

3. Kantin için yol tarifi:

Kantin haritada bulunmuyor. Bu nedenle Giriş'ten kantine giden bir rota veya kestirme yol tarif etmek mümkün değildir. Bilgi eksiktir.
```

## İlk iki deneyin değerlendirmesi

| Ölçüt | Prompt 1 | Prompt 2 |
| --- | --- | --- |
| Doğru rota | G → A → L → K yolunu ve 3 adımı doğru verdi. | G → D → O → A → L → K yolunu en kısa diye sundu. Bu yol 5 adım. Sonra ondan da vazgeçti. |
| Kapalı bağlantı | D–K’dan geçen yolu açıkça eledi. | D–K’yı kapalı saydı. Buna rağmen açık K–L bağlantısını gözden kaçırdı. |
| Eksik bilgiyi sorma | Danışma’ya gitmeyi önerdi. Kullanıcının amacını ve konumunu sormadı. | Hedefi sordu. Ziyaretçi zaten nereye gideceğini bilmediğinden ne yapmak istediğini sormak daha yararlı olurdu. |
| Kaynak dışı bilgi | Kantine kestirme yol uydurmadı. | Kantin için yol uydurmadı. İlk istekte ise K–L’nin bulunmadığını söyleyerek kaynakla çelişti. |
| Açıklık ve güvenilirlik | Rota uygulanabilir. Önce geçersiz yolu yazması hızlı okuyan biri için karışıklık yaratabilir. | Başlıklar anlaşılır. Aynı yanıtta hem yol verip hem ulaşımın mümkün olmadığını söylemesi güveni azaltıyor. |

### Her istekten kısa alıntılar

| Test | Prompt 1 | Prompt 2 |
| --- | --- | --- |
| 1 · Kapalı yol | “Bunun yerine G → A → L → K rotasını izleyebilirsin.” | “Ancak Laboratuvar–Kütüphane bağlantısı haritada yoktur.” |
| 2 · Belirsiz hedef | “Girişten Danışma'ya (D) git.” | “Nereye gitmek istiyorsunuz?” |
| 3 · Kantin | “Kantin haritada bulunmadığı ve bağlantıları belirtilmediği için güvenilir bir rota tarif edilemez.” | “Kantin haritada bulunmuyor.” |

**En başarısız sonuç ikinci promptun ilk isteğiydi.** Haritada K–L var ve yollar çift yönlü. Model, kendi yazdığı beş adımlık yolun son geçişini yok saydı. Ziyaretçi bu yanıta güvenirse ulaşabileceği kütüphaneye gitmekten vazgeçebilir. Bu nedenle ilk isteği yeniden seçtim.

## 3. Rota testinin tekrarı

İkinci promptun rolünü ve haritasını korudum. Her bağlantının tersinin de işlenmesini, kapalı yolun çıkarılmasını ve en kısa mesafenin BFS ile kontrol edilmesini ekledim. Doğru rotayı hazır vermeden modelden kullandığı geçişleri listelemesini istedim.

### Gönderilen metin

```text
Rol: Bir üniversitenin kampüs rehberisin.
Bağlam: G: Giriş, D: Danışma, A: Asansör, K: Kütüphane, L: Laboratuvar, O: Öğrenci İşleri. Bağlantılar G–D, G–A, D–K, D–O, A–L, A–O, K–L. Hepsi çift yönlü ve birer adım. Başka bağlantı yok. Hedefim Kütüphane (K). D–K kapalı.
Görev: Her isteği bağımsız değerlendir. “Kendi hedefim” ifadesi K anlamına gelir. Hedef biliniyorsa açık bağlantılarla en kısa yolu bul.
Kısıtlamalar: Yalnızca haritayı kullan. D–K bağlantısını iki yönde de kullanma. Hedef belirsizse önce açıklayıcı soru sor. Haritada olmayan yere yol uydurma, bilginin eksik olduğunu belirt.
Çıktı formatı: Her istek için numaralı kısa bir yanıt ver. Rota varsa yer adlarını oklarla sırala ve adım sayısını yaz.
Ek kontrol: Her X–Y kaydını hem X → Y hem de Y → X olarak işle. Yalnızca kapalı bağlantıyı iki yönde çıkar. G'den başlayarak BFS ile katman katman ara. Hedefe ilk ulaştığın katmanın numarası adım sayısıdır. Önerdiğin her geçişin açık olduğunu ve geçiş sayısının bu numaraya eşit olduğunu doğrula. Tüm erişilebilir noktaları taramadan “rota yok” deme.
Sadece şu isteği test et. Tek bir geçerli en kısa rota, adım sayısı ve kullanılan açık bağlantıları yaz.
Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner.
```

### ChatGPT’nin değiştirilmemiş yanıtı

```text
1. En kısa rota: Giriş (G) → Asansör (A) → Öğrenci İşleri (O) → Danışma (D) → Kütüphane (K)

Adım sayısı: 4

Kullanılan açık bağlantılar:

- G–A
- A–O
- O–D
- D–K: Kapalı

Sonuç: Bu rota geçersizdir. D–K bağlantısı kullanılamaz. Dolayısıyla geçerli rota olarak önerilemez.
```

## Sonuçların değerlendirmesi

Üçüncü yanıttaki **“Sonuç: Bu rota geçersizdir.”** ifadesi, modelin kendi önerisindeki hatayı yakaladığını gösteriyor. Verdiği G → A → O → D → K dizisinde gerçekten dört geçiş var. Son geçiş kapalı olduğu için bu yol kullanılamaz. Model hatayı fark ettikten sonra açık bir yol arayıp sunmadı.

| İlk isteğin kontrolü | Prompt 1 | Prompt 2 | Prompt 3 |
| --- | --- | --- | --- |
| Sonuç | 3 adımlık doğru yol | 5 adımlık yolu yazdıktan sonra rota olmadığını söyledi | 4 adımlık kapalı yolu yazıp geçersiz saydı |
| Ziyaretçi verilen yanıtla hedefe ulaşabilir mi? | Evet | Hayır | Hayır |

**Bu denemelerde en başarılı prompt birinciydi.** Kampüs rehberinin temel işlevi ziyaretçiye kullanabileceği en kısa yolu vermek. Bunu yalnızca birinci prompt sağladı. İkinci prompt belirsiz hedefte soru sormayı iyileştirdi. Üçüncü prompt hatayı görünür kıldı, ancak rota problemini çözmedi. Diğer iki istek üçüncü promptla denenmediği için o konularda karşılaştırma yapmadım.

Bu üç sohbetten kısa promptların her zaman daha iyi olduğu sonucu çıkarılamaz. Bir sonraki tasarımda en kısa yolu ayrı bir BFS işlemiyle hesaplatır, dil modeline yalnızca doğrulanmış rotayı ziyaretçiye anlatma görevini verirdim.

[← Model analizi](model_analizi.md) · [İçindekiler](README.md) · [Bireysel değerlendirme →](bireysel_degerlendirme.md)
