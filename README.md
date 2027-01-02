<!-- SerUP brand -->
<p align="center">
  <a href="https://serup.com.tr/">
    <img src="assets/brand/serup-badge.png" width="72" height="72" alt="SerUP amblemi">
  </a>
  <br>
  <strong><a href="https://serup.com.tr/">SerUP</a></strong>
</p>
<!-- /SerUP brand -->

# SerUP

SerUP yazılım ekosistemini ve dijital çözümlerini tanıtan Türkçe, tek sayfalık web sitesi. SC Kimlik, Sunday AI ve SSCore gibi ürünlere ilişkin tanıtım içeriğini bir araya getirir.

## Dosyalar

- [index.html](index.html): HTML, CSS ve JavaScript ile hazırlanan ana sayfa.
- [logo.jpg](logo.jpg): siyah zemin üzerinde beyaz SerUP amblemi.
- [assets/brand/serup-emblem.png](assets/brand/serup-emblem.png): amblemin özgün PNG dosyası ve paylaşım görseli.
- [favicon.ico](favicon.ico) ve [favicon-32.png](favicon-32.png): tarayıcı sekmesi ikonları.
- [apple-touch-icon.png](apple-touch-icon.png): 180×180 mobil ana ekran ikonu.

## Yerel önizleme

Python 3 kurulu bir ortamda depo kökünden:

```bash
python3 -m http.server 8080 --bind 127.0.0.1
```

Tarayıcıdan http://127.0.0.1:8080/ adresini açın. Bazı yazı tipleri ve kütüphaneler harici CDN'lerden geldiği için internet bağlantısı gerekebilir.

## Kapsam

Bu depo tanıtım arayüzüdür; ürünlerin arka uçları, kimlik hizmetleri veya gerçek API anahtarları bu dosyalardan sağlanmış sayılmaz. Canlı site: https://www.serup.com.tr/ . GitHub'daki kaynak ile canlı sunucunun aynı sürümde olduğu ayrıca doğrulanmalıdır. Bu belge canlı sunucuda değişiklik yapmaz.

SerUP amblemi güncellenirken ürünlerin kendi logoları korunur. Sunucuya dağıtımda HTML ile yukarıdaki görseller birlikte aktarılmalıdır. Eski `logo.jpg` yolu uyumluluk için korunur; sayfadaki sürüm parametresi tarayıcının eski logoyu kullanmasını önler.

