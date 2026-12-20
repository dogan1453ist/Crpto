# CRYPTON AI — iPhone web app (PWA)

## Bu sürüm
- OKX public WebSocket üzerinden BTC-USDT, ETH-USDT, SOL-USDT ve XRP-USDT ticker verilerini almaya çalışır.
- Sanal 10.000 USDT bakiye.
- Sanal manuel alım ve EMA(9)/EMA(21) kesişimine dayalı otomatik demo stratejisi.
- Günlük zarar limiti ve demo işlem geçmişi.
- iPhone ana ekranına eklenebilir PWA yapısı.

## Dürüst teknik sınırlar
- Bu prototip gerçek OKX hesabına bağlanmaz ve gerçek emir göndermez.
- Otomatik strateji gerçek AI/ML modeli değildir; kural tabanlı bir demo örneğidir.
- Fiyat verisi bağlantısı internet, OKX erişimi ve tarayıcı WebSocket desteğine bağlıdır.
- Bu örnekte pozisyon muhasebesi ve risk motoru üretim seviyesi değildir; gerçek para için kullanılmamalıdır.
- Bu uygulama finansal tavsiye veya kâr garantisi sunmaz.

## Mac olmadan iPhone'da kullanma
PWA'yı iPhone'a ana ekran uygulaması olarak eklemek için HTTPS üzerinden yayınlamak gerekir:
1. ZIP'i aç.
2. İçindeki dosyaları bir statik web barındırma hizmetine (ör. GitHub Pages, Netlify veya Cloudflare Pages) yükle.
3. Sana verilen HTTPS adresini iPhone Safari'de aç.
4. Paylaş > Ana Ekrana Ekle seç.
5. Uygulamayı ana ekrandaki CRYPTON AI simgesinden aç.

Yayınlama sırasında tüm dosyaları aynı klasör yapısıyla yükle. `index.html`, `manifest.webmanifest`, `sw.js` ve iki ikon dosyası aynı kök dizinde olmalı.

## Gerçek OKX demo trading entegrasyonu sonraki aşama
OKX Demo Trading emir API'si, ayrı demo API anahtarları ve güvenli sunucu tarafı entegrasyon gerektirir. Gizli anahtarlar asla bu HTML/JavaScript dosyasına veya sohbet mesajına konmamalıdır. Önce test ağı, emir doğrulama, idempotency, rate limit, reconnect, stop-loss ve kill-switch testleri yapılmalıdır.
