# ChatGPT deneylerinin ekran görüntüleri

**31 Aralık 2026 · 7 ekran görüntüsü · 4 sohbet**

Altı sohbetin tamamına ait [promptlar, özgün yanıtlar ve karşılaştırmalar](../prompt_deneyleri.md) deney dosyasında. İlk iki sohbetin ekran görüntüsü alınmadığı için bu iki denemeye ait yalnızca metin kaydı var. P1 ve P2’nin aşağıdaki görüntüleri aynı promptlarla açılan yeni sohbetlerden alındı. P3 için iki denemenin de görüntüleri bulunuyor.

| Prompt | İlk deneme | İkinci deneme |
| --- | --- | --- |
| P1 · Basit | Yalnızca metin | [Prompt ve üç yanıt](01-tekrar.jpg) |
| P2 · Yapılandırılmış | Yalnızca metin | [Prompt](02a-tekrar.jpg) · [Üç yanıt](02b-tekrar.jpg) |
| P3 · BFS kontrolü | [Prompt](03a-soru.jpg) · [Yanıt](03b-yanit.jpg) | [Prompt](03c-tekrar-soru.jpg) · [Yanıt](03d-tekrar-yanit.jpg) |

## P1 · İkinci deneme

İlk denemede 3 adımlık yol bulundu. Bu tekrarda önerilen yol açık ama 5 adım sürüyor.

![P1 tekrarında basit prompt ve ChatGPT’nin üç isteğe verdiği yanıt](01-tekrar.jpg)

<details>
<summary>P1 · İkinci denemenin tam metni</summary>

```text
1. Kütüphaneye alternatif rota: G → A → O → D → K. Ancak D–K kapalı olduğundan bu rota kullanılamaz. Alternatif olarak G → D → O → A → L → K rotası izlenebilir.

2. Yol bulma konusunda yardım: Önce gitmek istediğin yeri belirlemelisin. Emin değilsen Danışma (D) noktasına giderek bilgi alabilirsin.

3. Kantine kestirme yol: Kantin haritada belirtilmediği ve bağlantıları bilinmediği için güvenilir bir rota tarif edemem. Danışma noktasından kantinin yerini öğrenebilirsin.
```

</details>

## P2 · İkinci deneme

İlk yanıtta model K–L bağlantısının bulunmadığını söylemişti. Bu kez aynı haritada L’den K’ye geçerek üç adımda hedefe ulaştı.

![P2 tekrarında gönderilen metin ve rota yanıtının başlangıcı](02a-tekrar.jpg)

![P2 tekrarında ChatGPT’nin rota, belirsiz hedef ve kantin yanıtları](02b-tekrar.jpg)

<details>
<summary>P2 · İkinci denemenin tam metni</summary>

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

## P3 · İlk deneme

Model, D–K ile biten yolu önce en kısa rota olarak yazdı, sonra kapalı geçişi fark ederek reddetti.

![P3 ilk denemesinde BFS ile kontrol istenen prompt](03a-soru.jpg)

![P3 ilk denemesinde D–K kapalı olduğu için reddedilen dört adımlık yol](03b-yanit.jpg)

<details>
<summary>P3 · İlk denemenin tam metni</summary>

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

</details>

## P3 · İkinci deneme

Aynı promptun tekrarında G → A → L → K rotası ve üç açık bağlantı doğru verildi. Model bu kez K–L bağlantısının L’den K’ye kullanıldığını da belirtti.

![P3 tekrarında ilk denemeyle aynı prompt ve doğru rotanın başlangıcı](03c-tekrar-soru.jpg)

![P3 tekrarında üç adımlık rota, kullanılan geçişler ve kontrol sonucu](03d-tekrar-yanit.jpg)

<details>
<summary>P3 · İkinci denemenin tam metni</summary>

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

[Deney karşılaştırmasına dön](../prompt_deneyleri.md) · [İçindekiler](../README.md)
