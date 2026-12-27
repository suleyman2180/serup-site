# serup-site — Teknik devir ve iş planı

27 Aralık 2026 · İncelemeye hazır · [İncelenen master sürümü](https://github.com/suleyman2180/serup-site/commit/de743c1b0819f2cc4b25bae269eb9b9a0a58382a) · Çalışma dalı `handoff/repo-review-20261227-7750`

## Mevcut durum ve kanıtlar

`index.html` proje kartlarını önce statik olarak sunuyor. GitHub API üzerinden son güncellenen 12 depoyu istiyor, kendi adını filtreleyip en fazla altısını `githubReposList` içine yazıyor. Profil verisi ayrı bir istekle geliyor. Yol haritası bağlantıları statik. Bu iki liste zaman içinde farklılaşabilir.

## İlk adım

Tarayıcıda API isteklerini taklit ederek başarılı, boş, yavaş ve 403 dönen yanıtları karşılaştır. Oturum açılmamış görünümde statik kartların ve yol haritasındaki bağlantıların ziyaretçiler için erişilebilirliğini kontrol et.

## Öncelikli işler ve kabul ölçütleri

- [ ] **P1 — Kartları güvenli üret** Şu an `repo.name` ve açıklama `innerHTML` şablonuna ekleniyor. Metin alanlarını `textContent` ile oluştur, bağlantıları beklenen GitHub adresleriyle sınırla. Özel karakterler metin olarak görünmeli ve kart düzeni bozulmamalı.

- [ ] **P2 — Veri kaynağını belirt** API kullanılamazsa statik kartları koru ve listenin güncel olmadığını anlaşılır biçimde göster. Profil hatası repo kartlarını silmemeli. Kendi deposunu eleme kuralı her iki görünümde de korunmalı.

- [ ] **P3 — İçerik bakımını kolaylaştır** Statik proje listesini ve yol haritasını tek bir içerik kaynağından üretmeyi değerlendir. Kaldırılmış bağlantıları yayın öncesi denetle. Yeni kart eklenince mobil yerleşim ve klavye odağı bozulmamalı.

## Doğrulama ve teslim

`python3 -m http.server 8080 --bind 127.0.0.1` ile aç. JavaScript kapalıyken temel bağlantıları, açıkken altı kart sınırını ve API gecikince sayfanın kullanılabilirliğini dene. Ağ konsolundaki sonuçları ekran genişliğiyle birlikte kaydet.

Bu devirde yalnızca belge değişti. Bulgular seçili dosyaların statik incelemesine dayanıyor. Çalışma zamanı testleri yapılmadı. İşleri kapatırken denenen sürümü, ortamı ve beklenen sonuçla gerçekleşen sonucu kaydet.
