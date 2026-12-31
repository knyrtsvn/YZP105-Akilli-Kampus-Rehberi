# Deneylerin ekran görüntüleri

**31 Aralık 2026 · ChatGPT web sürümü**

[İlk deneylerin metinleri ve değerlendirmeleri](../prompt_deneyleri.md) ayrı dosyada yer alıyor. İlk iki sohbet artık açık olmadığı için aynı promptlar iki yeni sohbette yeniden denendi. Üçüncü deneyin görüntüleri ise ilk çalışmadaki açık sohbetten alındı. Beş ekran görüntüsündeki metinler değiştirilmedi.

| Prompt | İlk denemede rota sonucu | Bu klasördeki kayıt |
| --- | --- | --- |
| 1 · Basit | 3 adımlık en kısa yolu buldu. | Tekrarda geçerli ama 5 adımlık bir yol verdi. |
| 2 · Rol ve kurallar | K–L bağlantısını yok saydı. | Tekrarda 3 adımlık en kısa yolu buldu. |
| 3 · BFS kontrolü | Kapalı geçişi kullanan yolu yazdı ve geçersiz saydı. | Aynı sohbetin soru ve yanıt görüntüleri. |

## 1. Basit prompt · Tekrar

![Basit promptun tekrarı ve üç isteğe verilen yanıtlar](01-tekrar.jpg)

<details>
<summary>Tekrarda alınan yanıtın tam metni</summary>

```text
1. Kütüphaneye alternatif rota: G → A → O → D → K. Ancak D–K kapalı olduğundan bu rota kullanılamaz. Alternatif olarak G → D → O → A → L → K rotası izlenebilir.

2. Yol bulma konusunda yardım: Önce gitmek istediğin yeri belirlemelisin. Emin değilsen Danışma (D) noktasına giderek bilgi alabilirsin.

3. Kantine kestirme yol: Kantin haritada belirtilmediği ve bağlantıları bilinmediği için güvenilir bir rota tarif edemem. Danışma noktasından kantinin yerini öğrenebilirsin.
```

</details>

## 2. Rol ve kurallarla düzenlenen prompt · Tekrar

![İkinci promptun tam metni ve Girişten Kütüphaneye üç adımlık yol](02a-tekrar.jpg)

![Aynı sohbette rota, belirsiz hedef ve kantin isteklerinin tam yanıtları](02b-tekrar.jpg)

<details>
<summary>Tekrarda alınan yanıtın tam metni</summary>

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

## 3. BFS kontrolü · Özgün sohbet

![Üçüncü denemede kullanılan prompt ve tek rota isteği](03a-soru.jpg)

![Modelin D–K kapalı olduğu için dört adımlık yolu geçersiz saydığı özgün yanıt](03b-yanit.jpg)

## Tekrarların değerlendirmesi

İlk iki promptun rota sonuçları tekrarda değişti. İlk promptla alınan G → D → O → A → L → K yolundaki bütün geçişler açık. Fakat G’den A’ya doğrudan gidilebildiği için D ve O üzerinden dolaşmak iki adım ekliyor. İkinci prompt bu kez G → A → L → K yolunu doğru verdi. Bu fark, bir promptu tek denemeye göre seçmenin neden yanıltıcı olabileceğini gösteriyor.

[Çalışmanın ana sayfası](../README.md)
