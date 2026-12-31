# 1 · Rota ve karar kuralları

**Çift grup** için başlangıç Giriş (G), hedef Kütüphane (K). Her bağlantının maliyeti 1 adım. Yedi bağlantı da çift yönlü. İkinci durumda yalnızca Danışma ile Kütüphane arasındaki geçiş kapanıyor.

![Açık durumda G, D ve K üzerinden, D–K kapandığında G, A, L ve K üzerinden geçen en kısa rotalar](gorseller/kampus-rotalari.svg)

Oklar yürüyüş yönünü gösteriyor. Haritadaki bağlantıların tam listesi **G–D, G–A, D–K, D–O, A–L, A–O ve K–L**. Başka geçiş yok.

## En kısa yollar ve adım hesabı

| Durum | İzlenen yol | Geçişler | Toplam |
| --- | --- | --- | --- |
| Tüm yollar açık | Giriş → Danışma → Kütüphane | G–D, D–K | 1 + 1 = **2 adım** |
| D–K kapalı | Giriş → Asansör → Laboratuvar → Kütüphane | G–A, A–L, L–K | 1 + 1 + 1 = **3 adım** |

Başlangıç noktası bir adım sayılmaz. Bu yüzden dört noktadan oluşan ikinci rotada **4 − 1 = 3** geçiş var. Kapanışın ek maliyeti **3 − 2 = 1 adım**.

### Daha kısa bir yol neden yok?

**Tüm yollar açıkken** G’nin komşuları D ve A. K bunlardan biri olmadığı için tek adımda kütüphaneye gidilemiyor. D üzerinden iki adımda ulaşılabildiğinden G → D → K en kısa yol.

**D–K kapandığında** K’ye yalnızca L’den girilebiliyor. Listede K–L yazması L’den K’ye de geçilebileceği anlamına geliyor. G ile L doğrudan bağlı olmadığı için L’ye en erken iki adımda ulaşılır. Son geçiş L → K ile birlikte en az üç adım gerekir. G → A → L → K bu alt sınıra ulaşıyor.

## BFS ile kontrol

Genişlik öncelikli arama (BFS), başlangıca aynı uzaklıktaki noktaları birlikte inceler. Aşağıda her nokta yalnızca ilk ulaşıldığı satırda yer alıyor.

| Girişten uzaklık | Tüm yollar açık | D–K kapalı |
| --- | --- | --- |
| 0 adım | G | G |
| 1 adım | D, A | D, A |
| 2 adım | **K**, O, L | O, L |
| 3 adım | Yeni nokta yok | **K** |

D–K kapalıyken G’den önce D ve A’ya ulaştım. D’nin komşularından yalnızca O henüz ziyaret edilmemişti. A’yı incelediğimde O zaten kuyruktaydı. Bu yüzden sadece L’yi ekledim. K’yi ilk kez L üzerinden buldum. Hedefe hangi noktadan gelindiğini geriye doğru izleyince **K ← L ← A ← G** sırası çıkıyor.

## BFS ve DFS karşılaştırması

| Özellik | BFS · Genişlik öncelikli arama | DFS · Derinlik öncelikli arama |
| --- | --- | --- |
| İlerleme biçimi | Aynı uzaklıktaki noktaları tarar. | Bir dalda ilerler, gerekirse geri döner. |
| Kullanılan yapı | Kuyruk. İlk giren önce çıkar. | Yığın veya özyineleme. Son giren önce çıkar. |
| İlk bulunan yol | Eşit maliyetli bağlantılarda en kısa yoldur. | Komşuların incelenme sırasına bağlıdır. |

**Bu problemde BFS’yi seçerim.** D–K kapalıyken DFS önce D yönüne ilerlerse G → D → O → A → L → K yolunu bulabilir. Beş geçişin hepsi açıktır. Fakat G’den doğrudan A’ya geçmek mümkünken D ve O üzerinden dolaşmak iki adım ekler. İlk hedefte duran DFS bu farkı kaçırabilir. BFS hedefi 3. katmanda bulur.

## İki IF–THEN karar kuralı

| Kural | IF (Eğer) | THEN (O hâlde) |
| --- | --- | --- |
| 1 · Kapalı bağlantı | Bir geçiş kapalıysa | Onu iki yönde de kullanılabilir bağlantılardan çıkar. Başlangıç ve hedef biliniyorsa BFS ile yeniden rota ara. |
| 2 · Belirsiz hedef | Kullanıcı hedefini belirtmemişse | Rota vermeden önce kullanıcının amacını sor. Hedefi doğruladıktan sonra açık yollar üzerinden rota hesapla. |

**Kural 1’in uygulanması.** D–K kapanınca D → K ve K → D kullanılamaz. Danışma açık kalır. G → D → K elenir ve rehber G → A → L → K yolunu önerir.

**Kural 2’nin uygulanması.** Ziyaretçi “Nereye gideceğimi bilmiyorum” derse “Kampüste ne yapmak istiyorsunuz?” diye sorarım. “Kitap iade edeceğim” derse kütüphaneye gitmek istediğini doğrularım. Ziyaretçi girişteyse ve D–K kapalıysa birinci kuralı da uygulayıp üç adımlık yolu gösteririm.

Algoritma kaynağı · [Sedgewick ve Wayne, Algorithms, Bölüm 4.1 — Yönsüz çizgeler](https://algs4.cs.princeton.edu/41graph/)

[İçindekiler](README.md) · [Model analizi →](model_analizi.md)
