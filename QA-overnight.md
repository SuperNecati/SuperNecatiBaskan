# Gece QA günlüğü

Bu günlük yalnızca kalite ve test kayıtları içerir; gizli oyun koşullarını veya başarı rotalarını açıklamaz.

## Başlangıç – V18 (25 Aralık 2026)

- Oyun kodu commit: `fb2264e88da2339d59dc381732910d68f2d6f586`.
- Canlı: https://supernecati.github.io/SuperNecatiBaskan/?v=fb2264e
- Eleştirmen tahmini: V17.3 7,9/10; V18 8,5/10. Bu puanlar gerçek oyuncu araştırması değil, bağımsız tasarım değerlendirmesidir.
- Önceki sürümde sorunlar: aynı kongre etkisine sahip seçenekleri ayırmanın zorluğu; uzun öğreticiden tek dosya bazında çıkamama; yetersiz sezon ilerleme sinyali; son dosyanın yanlışlıkla elenmesi; sezonların mali/sportif eğilimini okuyamama.
- V18 değişiklikleri: karar karşılaştırması, anlık önizlemede gerçek taslak farkları, seçili belgeyi gösteren karar alanı, son dosya için ikinci onay, sezon ilerlemesi, cari sezon karar arşivi, geçmiş sezon göstergeleri, yerel kariyer rekoru ve paylaşım metni, dosya bazında öğreticiyi geçebilme.
- QA: 50 rehber alt adımı, 7 dosya görünümü, kayıt devamı ve geri/kapatma, 320/390/1366 px yerleşim hesapları; 164 karar, 10 sezon, 170 sabit maç içeren bir tam UI simülasyonu; 24 rastgele kariyer (hiçbiri nihai başarıya ulaşmadı); önceki 32 başarılı stratejik rotanın tamamı aynı sonuca ulaştı. Masaüstü canlı sayfada karşılaştırma açıldı, farklı bir belge seçildi ve hiçbir imza uygulanmadı. Fiziksel telefon testi henüz yok. GitHub Pages dağıtımı başarılı.
- Sonraki kritik konular: altı seçeneğin karşılaştırma alanı fazla uzun ve mobilde daha da uzayabilir; 50 zorunlu/isteğe bağlı alt adımın temposunu gözden geçir, ancak tüm ana modalları gerçek açtırma ve okla tanıtma şartını koru. Mobilde sticky HUD/karar alanı ve erişilebilirliği gerçek mümkünse ölç. Grafiklerin renk/kıyas ölçeklerini ayrı değerlendir. Oyun dengesini veriler olmadan gevşetme. Eski kayıtları koru.

---

Sonraki plan: Her ayrı çalışmada bulgular, kritik düzeltmeler, gerçek test sonuçları, önce/sonra puanı ve yayın commit'i eklenecek. Her sürümde güncel main'i okuyup önceki sürümle karşılaştır.
