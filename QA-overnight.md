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


## 1. iterasyon – V18.1 (25 Aralık 2026)

- **Bağımsız eleştiri (önce: 8,5/10):** Yüksek şiddet: altı seçeneğin her biri kendi uzun kartında yer alıyordu; aynı metrikleri kıyaslamak için kartlar arasında bakış ve kaydırma gerekiyordu. Karşılaştırma sırasında belge/imza alanı da açık olduğundan yanlışlıkla işlem riski vardı. Orta şiddet: öğreticinin 50 alt adımı, fiziksel telefondaki okunabilirlik ve uzun dönem stratejik çeşitlilik hâlâ ayrıca değerlendirilmeli.
- **Düzeltme:** Seçili belge sabit sol sütun, diğer açık belgeler erişilebilir seçim listesiyle sağ sütun. Kongre, nakit ve borç aynı satırda ve işaretli; ikincil metriklerin birleşimi ve kongre grupları yan yana. Sıfır değişim açıkça yazılıyor. İki taslak önizleme (önceden altı seçenekli durumda altı). Karşılaştırma açıkken imza alanı gizli, klavye işlemi de engelleniyor; iki belgeye dönme eylemi açık. Öğretici ok hedefi yeni ana metrik satırlarına ve gerçek panel kapatma düğmesine taşındı. Orijinal simülasyon/kararlar, görseller, ses ve kayıt kuralları değişmedi.
- **Otomatik QA:** 50 rehber alt adımı, 7 dosya görünümü, eski kayıt devamı / yeni kariyerde öğretici / geri / dosyayı geçme; 320/390/1366 px öğretici yerleşim hesapları; altı mesajdan kalan 5 alternatifin tamamına erişim; elenen alternatifin listeden kalkması; karşılaştırma önizlemesi ile imza girişimlerinde oyun durumunun değişmemesi. 164 karar, 10 sezon, 170 sabit maç içeren bir tam başarılı kariyer; 24 rastgele kariyer (0 nihai başarı); önceki 32 başarılı stratejik rotanın tamamı korundu. Son dosya eleme onayı ve modal kontrolleri geçti.
- **Canlı QA:** 1363 × 936 masaüstü tarayıcıda kayıt devamı, 6 mesajdan 5 alternatif, gerçek seçenek değişimi ve seçili belgeye dönme, kapatma/açma ve imza alanının gizlenmesi doğrulandı. Panel 708 × 541 CSS px, tablo 682 px genişliğinde (kaydırma genişliği 681 px); uygulama kaynaklı konsol hata/uyarı mesajı yok. Seçim onaylanmadan kongre %88, kasa 20 M€, borç 110 M€ aynen kaldı. Tarayıcı eklentisinin uygulama dışı hata mesajları görüldü. Fiziksel telefon veya gerçek dar ekran tarayıcısı erişimi olmadığından mobil görsel doğrulama tamamlanmadı; 320/390 px öğretici hesabı ve responsive CSS testinin kapsamı ayrı tutuldu.
- **Sonra: 8,6/10** — karar karşılaştırması belirgin şekilde daha okunabilir, bilgi kaybı veya denge regresyonu saptanmadı. 9/10 verilmedi: gerçek mobil test, rehber temposu, sonraki sezonların tekrar hissi ve finans grafiklerinin okunabilirliği henüz kapsamlı incelenmedi. Puan eleştirmen tasarım değerlendirmesidir, oyuncu araştırması değildir.
- Oyun kodu commit: `f45354b513abb615cad7f115e8d3d3ea9746daf9`; Pages dağıtımı: başarılı (run 51683438023). Canlı: https://supernecati.github.io/SuperNecatiBaskan/?v=f45354b .
- Bir sonraki tur: öğreticinin erken oyun temposunu gerçek akışta eleştir; ana dosyaların gerçek açılışını koruyarak gereksiz tekrarları azalt ve telefonda dokunma/kontrastı incele. Oyun dengesini verisiz değiştirme.
