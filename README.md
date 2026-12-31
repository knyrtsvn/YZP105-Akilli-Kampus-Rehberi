# YZP105 | Akıllı Kampüs Rehberi

Bir ziyaretçi girişten kütüphaneye gitmek istiyor. Danışma ile kütüphane arasındaki geçiş kapanırsa rehber hangi yolu önermeli? Bu çalışmada rota hesabını, tabela tanıma sonuçlarını ve bir dil modelinin üç farklı isteğe verdiği yanıtları aynı kampüs haritası üzerinden inceledim.

| Senaryo | Seçim |
| --- | --- |
| Öğrenci grubu | Çift |
| Başlangıç ve hedef | Giriş (G) → Kütüphane (K) |
| Kapalı bağlantı | Danışma (D) ↔ Kütüphane (K) |
| Kullanılan yapay zekâ aracı | ChatGPT |

## Sonuçlar

Tüm yollar açıkken en kısa rota **G → D → K** ile 2 adım. D–K kapandığında **G → A → L → K** ile 3 adım gerekiyor. İlk deneylerde üç prompt arasında yalnızca ilkinde model bu ikinci rotayı doğru verdi.

Tabela testinde altı tahminden üçü doğru çıktı. Modelin %84 güvenle laboratuvar tabelasını kütüphane sanması, %80 kabul eşiğinin tek başına yanlış yönlendirmeyi önleyemediğini gösterdi.

## Çalışmanın bölümleri

| Görev | İçerik |
| --- | --- |
| [1 · Rota ve karar kuralları](rota_ve_kurallar.md) | Harita, adım hesabı, BFS ve DFS karşılaştırması, iki karar kuralı |
| [2 · Model analizi](model_analizi.md) | Altı tahmin, doğruluk, K sınıfının kesinliği ve insan kontrolü |
| [3 · Prompt deneyleri](prompt_deneyleri.md) | Üç ayrı sohbette gönderilen metinler, özgün yanıtlar ve karşılaştırma |
| [4 · Bireysel değerlendirme](bireysel_degerlendirme.md) | Tabela tanıma, dil modelleri, veri koruma ve güvenilirlik |
| [Kanıtlar · Ekran görüntüleri](kanitlar/) | Üçüncü deneyin özgün sohbeti ve ilk iki promptun tekrarları |

Harita ve altı tabela sonucu ödevde verilen verilerdir. Yeni bir model eğitilmedi. ChatGPT hem deneylerde hem de raporun hazırlanmasında kullanıldı. Deney yanıtları değiştirilmeden kaydedildi. Kontrol hesapları ve yorumlar ayrı başlıklar altında verildi.
