# 1 · Rota ve karar kuralları

**Çift grup** için başlangıç Giriş (G), hedef Kütüphane (K). Haritadaki yedi bağlantının her biri iki yönde kullanılabilir ve bir adım sürer. Kesikli çizgi ikinci durumda kapanan yolu gösterir.

```mermaid
flowchart TD
    G["G · Giriş"] --- D["D · Danışma"]
    G --- A["A · Asansör"]
    D -.- K["K · Kütüphane"]
    D --- O["O · Öğrenci İşleri"]
    A --- O
    A --- L["L · Laboratuvar"]
    K --- L
    linkStyle 2 stroke:#d97706,stroke-width:3px
```

## En kısa rotalar

| Durum | Rota | Geçişler | Maliyet |
| --- | --- | --- | --- |
| Bütün bağlantılar açık | Giriş → Danışma → Kütüphane | G–D, D–K | 1 + 1 = **2 adım** |
| D–K kapalı | Giriş → Asansör → Laboratuvar → Kütüphane | G–A, A–L, L–K | 1 + 1 + 1 = **3 adım** |

Bir adım, iki nokta arasındaki geçiştir. Bu yüzden dört noktalı ikinci yol üç adımdır. Haritada K–L yazdığı için L’den K’ye de gidilebilir.

### Daha kısa bir yol olabilir mi?

Girişin komşuları yalnızca D ve A. G ile K arasında doğrudan yol olmadığı için tek adımda ulaşmak mümkün değil. Bütün bağlantılar açıkken D üzerinden iki adım yeterli.

D–K kapandığında K’ye yalnızca L’den girilebilir. G’den L’ye doğrudan yol yok. Önce G’den A’ya, oradan L’ye ulaşmak iki adım sürüyor. Son geçiş L–K da eklendiğinde en az üç adım gerekiyor.

Bunu genişlik öncelikli aramayla (BFS) kontrol ettiğimde her uzaklıkta ilk kez ulaşılan noktalar şöyle oldu.

| Girişten uzaklık | Tüm yollar açık | D–K kapalı |
| --- | --- | --- |
| 0 adım | G | G |
| 1 adım | D, A | D, A |
| 2 adım | **K**, O, L | O, L |
| 3 adım | Yeni nokta yok | **K** |

## BFS mi, DFS mi?

**BFS** bir kuyruk kullanır. Önce bir adım uzaktaki noktaları, sonra iki adım uzaktakileri tarar. Her bağlantının maliyeti aynı olduğundan hedefin ilk bulunduğu katman en kısa mesafeyi verir. Her noktaya hangi komşudan gelindiği tutulursa rota da geriye doğru çıkarılabilir.

**DFS** bir dalı olabildiğince derin takip eder. D–K kapalıyken önce D’ye giderse G → D → O → A → L → K yolunu bulabilir. Bu 5 adımlık yol geçerlidir. İlk hedefte duran DFS, 3 adımlık seçeneği kaçırır. Bu nedenle bu problemde **BFS’yi seçerim**.

## İki IF–THEN kuralı

| Kural | IF (Eğer) | THEN (O hâlde) |
| --- | --- | --- |
| 1 · Kapalı geçiş | Bir bağlantı kapalıysa | Bağlantıyı iki yönde de kullanılabilir yollar listesinden çıkar. Hedef belliyse BFS ile rotayı yeniden hesapla. |
| 2 · Eksik hedef | Kullanıcı nereye gideceğini belirtmediyse | Rota vermeden önce ne yapmak istediğini sor. Hedef netleşince açık yolları kullanarak rota oluştur. |

**Birinci kuralın uygulanması.** D–K kapanınca D’den K’ye ve K’den D’ye geçiş kaldırılır. Danışma açık kalır. G → D → K elenir ve G → A → L → K seçilir.

**İkinci kuralın uygulanması.** Ziyaretçi “Nereye gideceğimi bilmiyorum” derse “Kampüste ne yapmak istiyorsunuz? Kitap mı ödünç alacaksınız, yoksa bir öğrenci belgesi mi gerekiyor?” diye sorarım. Kitap ödünç almak istediğini söylerse kütüphaneyi önerir ve hedefi doğrularım. Girişteyse ve D–K hâlâ kapalıysa üç adımlık yolu gösteririm.

[İçindekiler](README.md) · [Model analizi →](model_analizi.md)
