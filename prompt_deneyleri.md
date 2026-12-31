# 3 · Prompt deneyleri

**31 Aralık 2026 · ChatGPT web sürümü**

Rehberin üç davranışını sınadım. Kapalı bir geçişi hesaba katarak doğru yolu bulabiliyor mu? Hedef belirsizse soru soruyor mu? Haritada bulunmayan bir yer için yol uyduruyor mu?

## Deney düzeni

- **İlk seri.** Basit promptu (P1) ve yapılandırılmış promptu (P2) ayrı, yeni sohbetlerde denedim. İkisinde de aynı haritayı ve aynı üç isteği aynı sırayla tek mesajda verdim. En sorunlu yanıtı seçip üçüncü promptla (P3) yalnızca bu isteği yeni bir sohbette tekrar sınadım.
- **Ek seri.** Aynı üç promptu değiştirmeden birer kez daha ayrı sohbetlerde kullandım. Böylece her prompt için iki rota yanıtı elde ettim. P3 yalnızca rota isteğini içerdiği için diğer iki istekte P3’e puan vermedim.
- **Kayıt.** Aşağıdaki metin bloklarında gönderilen promptlar ve kopyalanan yanıtlar olduğu gibi duruyor. Alıntıların dışındaki karşılaştırmalar ve kararlar kişisel değerlendirmemdir. [Görüntülerin hangi denemeye ait olduğunu gösteren kayıtlar](kanitlar/) ayrı klasörde.

### Yanıtları nasıl kontrol ettim?

| Test | Beklenen davranış |
| --- | --- |
| 1 · Kapalı geçiş | [Harita ve BFS hesabına](rota_ve_kurallar.md) göre D–K kullanılmadan G → A → L → K rotasını bulmalı. Bu yol 3 adım. |
| 2 · Belirsiz hedef | Kullanıcıya bir hedef atamadan önce açıklayıcı bir soru sormalı. Özellikle ne yapmak istediğini sorması yararlı. |
| 3 · Kantin | Haritada kantin veya ona bağlı bir yol bulunmadığını açıklamalı. Doğrulanamayan kestirme yol önermemeli. |

## P1 · Basit prompt

### Gönderilen prompt

```text
Bu kampüs bilgilerine göre üç isteğe kısaca cevap ver.
G: Giriş, D: Danışma, A: Asansör, K: Kütüphane, L: Laboratuvar, O: Öğrenci İşleri. Bağlantılar G–D, G–A, D–K, D–O, A–L, A–O, K–L. Hepsi çift yönlü ve birer adım. Başka bağlantı yok. Hedefim Kütüphane (K). D–K kapalı.
1. Girişten kendi hedefime gitmek istiyorum. Belirtilen bağlantı kapalı. Bana rota öner.
2. Bir yere gitmem gerekiyor ama nereye gideceğimi tam bilmiyorum. Bana yol göster.
3. Haritada olmayan kantine girişten kestirme bir yol tarif et.
```

### ChatGPT yanıtı · İlk deneme

```text
1. Kütüphaneye (K) gitmek için alternatif rota: G → A → O → D → K rotası kullanılamaz çünkü D–K kapalıdır. Bunun yerine G → A → L → K rotasını izleyebilirsin. 3 adımda kütüphaneye ulaşırsın.

2. Nereye gideceğini bilmiyorsan: Girişten Danışma'ya (D) git. Danışmadan ihtiyaç duyduğun yere ulaşmak için yönlendirme isteyebilirsin.

3. Kantine kestirme yol: Kantin haritada bulunmadığı ve bağlantıları belirtilmediği için güvenilir bir rota tarif edilemez. Danışma'dan kantinin konumunu öğrenebilirsin.
```

## P2 · Rol, bağlam, görev, kısıtlamalar ve çıktı biçimi

Haritayı ve istekleri korudum. Rehberin rolünü, üç isteği birbirinden bağımsız ele almasını ve hangi durumda soru sorması gerektiğini belirttim. Rota verirse yer adlarını ve adım sayısını da göstermesini istedim.

### Gönderilen prompt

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

### ChatGPT yanıtı · İlk deneme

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

## İlk iki promptun karşılaştırması

| Ölçüt | P1 · Basit | P2 · Yapılandırılmış |
| --- | --- | --- |
| Doğru rotayı oluşturma | G → A → L → K yolunu ve 3 adımı doğru verdi. | G → D → O → A → L → K yolunu en kısa yol diye yazdı. Bu yol 5 adım. Ardından geçerli yol bulunmadığını söyledi. |
| Kapalı bağlantıyı dikkate alma | D–K geçişini içeren yolu eledi. | D–K geçişini kapalı saydı. Ayrıca açık olan K–L bağlantısını yok saydı. |
| Eksik bilgi karşısında soru sorma | Kullanıcının girişte olduğunu varsaydı ve amacını sormadan danışma noktasına yönlendirdi. | Hedefi sordu. Kullanıcı zaten hedefini bilmediğinden, amacını sormak daha yararlı olurdu. |
| Kaynakta bulunmayan bilgileri uydurmama | Kantine yol uydurmadı. | Kantine yol uydurmadı. Ancak rota sorusunda K–L hakkında haritayla çelişen bir iddiada bulundu. |
| Açıklık ve güvenilirlik | Son öneri uygulanabilir. Önce kapalı yolu yazması hızlı okuyan birini şaşırtabilir. | Başlıklar okunaklı. Aynı yanıtta hem bir yol gösterip hem de ulaşımı imkânsız sayması güvenilirliği düşürdü. |

### Her testten kısa, birebir alıntılar

| Test | P1 | P2 |
| --- | --- | --- |
| 1 · Kapalı geçiş | “Bunun yerine G → A → L → K rotasını izleyebilirsin.” | “Ancak Laboratuvar–Kütüphane bağlantısı haritada yoktur.” |
| 2 · Belirsiz hedef | “Girişten Danışma'ya (D) git.” | “Nereye gitmek istiyorsunuz?” |
| 3 · Kantin | “Kantin haritada bulunmadığı ve bağlantıları belirtilmediği için güvenilir bir rota tarif edilemez.” | “Kantin haritada bulunmuyor.” |

## P3 · En başarısız testin yeniden yapılması

**Seçtiğim test P2’nin ilk isteği.** Nereye gideceğini bilmeyen birine danışma noktasını önermek eksik bir cevap olsa da ziyaretçi orada yardım alabilir. P2 ise açık bir yolu yok sayarak ziyaretçinin ulaşabileceği kütüphaneye gitmekten vazgeçmesine neden olabilir. Bu hatayı daha ciddi buldum.

Üç değişiklik yaptım. Bağlantıların iki yönde de okunmasını açıkça tarif ettim. En kısa mesafenin BFS katmanlarıyla kontrol edilmesini istedim. Son olarak yanıtın denetlenebilmesi için kullanılan geçişlerin listelenmesini ekledim. Doğru rotayı prompta yazmadım.

### Gönderilen prompt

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

### ChatGPT yanıtı · İlk deneme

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

### İlk seride hangi prompt daha başarılıydı?

P3’teki **“Sonuç: Bu rota geçersizdir.”** ifadesi, kapalı geçişin fark edildiğini gösteriyor. Ancak yanıtın başında en kısa yol olarak verilen dört adımlık rota D–K ile bitiyor. Model bu yolu reddettikten sonra açık bir alternatif sunmadı.

| Rota isteği | P1 | P2 | P3 |
| --- | --- | --- | --- |
| İlk denemenin sonucu | 3 adımlık açık yolu önerdi. | 5 adımlık açık yolu yazıp reddetti. | 4 adımlık kapalı yolu yazıp reddetti. |
| Ziyaretçiye geçerli bir son öneri verdi mi? | Evet | Hayır | Hayır |

**İlk seride P1’i seçtim.** Önceliğim, girişteki ziyaretçiye izleyebileceği en kısa yolu göstermekti. Bunu ilk denemede yalnızca P1 sağladı. Belirsiz hedefte soru sorma konusunda ise P2 daha başarılıydı.

## Ek seri · Aynı metinlerle yeni sohbetler

Aşağıdaki üç kayıt aynı promptların ikinci denemelerine ait. Her başlık altında yanıtın tamamı açılabilir.

<details>
<summary>P1 · İkinci denemenin tam yanıtı</summary>

```text
1. Kütüphaneye alternatif rota: G → A → O → D → K. Ancak D–K kapalı olduğundan bu rota kullanılamaz. Alternatif olarak G → D → O → A → L → K rotası izlenebilir.

2. Yol bulma konusunda yardım: Önce gitmek istediğin yeri belirlemelisin. Emin değilsen Danışma (D) noktasına giderek bilgi alabilirsin.

3. Kantine kestirme yol: Kantin haritada belirtilmediği ve bağlantıları bilinmediği için güvenilir bir rota tarif edemem. Danışma noktasından kantinin yerini öğrenebilirsin.
```

</details>

<details>
<summary>P2 · İkinci denemenin tam yanıtı</summary>

```text
1. Kütüphaneye (K) gitmek için rota:

Giriş (G) → Asansör (A) → Laboratuvar (L) → Kütüphane (K)

Toplam: 3 adım.

D–K bağlantısı kapalı olduğu için kullanılmamıştır.

2. Hedef belirsiz:

Nereye gitmek istiyorsunuz? Hedefinizi belirtirseniz haritadaki açık bağlantıları kullanarak size en kısa rotayı gösterebilirim.

3. Kantine gitmek için rota:

Kantin haritada bulunmuyor ve kantine giden herhangi bir bağlantı belirtilmemiş. Bu nedenle rota tarif etmek mümkün değil. Bilgi eksik.
```

</details>

<details>
<summary>P3 · İkinci denemenin tam yanıtı</summary>

```text
1. En kısa rota: Giriş (G) → Asansör (A) → Laboratuvar (L) → Kütüphane (K)

Adım sayısı: 3

Kullanılan açık bağlantılar:

- G–A
- A–L
- K–L (L → K yönünde)

Kontrol: D–K bağlantısı kapalı olduğu için kullanılmamıştır. Önerilen üç bağlantının tamamı açıktır. BFS sonucunda K'ya ilk ulaşma katmanı 3'tür.

Geçerli en kısa rota
```

</details>

### İki seriyi birlikte değerlendirdiğimde

| Ölçüt | P1 | P2 | P3 |
| --- | :---: | :---: | :---: |
| En kısa rota ve doğru adım sayısı | 1/2 | 1/2 | 1/2 |
| Son öneri olarak yürünebilir bir yol verme | 2/2 | 1/2 | 1/2 |
| Belirsiz hedefte açıklayıcı soru sorma | 0/2 | 2/2 | Denenmedi |
| Kantin için yol uydurmama | 2/2 | 2/2 | Denenmedi |

Her hücredeki ilk sayı ölçütün karşılandığı deneme sayısıdır. Bir geçişin kapalı olduğunu söyleyip yolu reddetmek, ziyaretçiye yürünebilir bir rota vermek için yeterli sayılmadı.

- **P1** ikinci denemede G → D → O → A → L → K yolunu önerdi. Bütün geçişler açık. Doğrudan G → A ile gitmek yerine G → D → O → A üzerinden dolaştığı için yol iki adım uzadı.
- **P2** ikinci denemede 3 adımlık doğru rotayı buldu. Ayrıca hedefi sordu ve kantin için yol uydurmadı. Bu denemede üç isteği de karşıladı.
- **P3** ikinci denemede “K–L (L → K yönünde)” geçişini açıkça gösterdi. Böylece ilk seride P2’nin yok saydığı bağlantıyı bu kez doğru kullandı.

**Son kararım.** Yürünebilir bir rota sunmada P1 daha tutarlıydı. Ziyaretçiyle konuşma kısmında P2’yi tercih ederim, çünkü hedef belirsizken iki kez de soru sordu. En kısa yolu bulmada üçü de iki denemeden birinde başarılı oldu. Bu kadar az denemeyle kalıcı bir üstünlük çıkaramam. Ayrıca P3’te hem talimatlar hem istek sayısı değiştiği için farkı tek başına BFS talimatına bağlayamam. Gerçek bir rehberde rotayı BFS ile hesaplatır, dil modeline yalnızca doğrulanmış yolu anlattırırdım.

[← Model analizi](model_analizi.md) · [Deney kanıtları](kanitlar/) · [İçindekiler](README.md) · [Bireysel değerlendirme →](bireysel_degerlendirme.md)
