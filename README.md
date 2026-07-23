# 🌍 Rumi Lojistik - Global Web Platformu & SEO Mimarisi

<p align="left">
  <img src="https://img.shields.io/badge/Status-Live%20in%20Production-success?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Architecture-High%20Performance%20Static-blue?style=for-the-badge" alt="Arch" />
  <img src="https://img.shields.io/badge/SEO-Technical%20%26%20On--Page-orange?style=for-the-badge" alt="SEO" />
</p>

Bu proje, uluslararası taşımacılık hizmeti veren Rumi Lojistik için; Asya, Avrupa ve Orta Doğu pazarlarına hitap edecek şekilde **çok dilli (Türkçe, İngilizce, Rusça)** olarak kurgulanmış kurumsal bir web mimarisidir. 

🔗 **[Canlı Siteyi Ziyaret Edin](https://rumilogistics.com.tr/)**

> 📌 **Geliştirici Notu:** Bu proje, sayfa yüklenme hızlarını (TTFB) minimize etmek ve Google Core Web Vitals metriklerini (PageSpeed) maksimize etmek amacıyla bilinçli olarak veritabanı yükünden arındırılmış, statik dosya hiyerarşisiyle (HTML5/CSS3) inşa edilmiştir. Bu depo, projenin arayüzünü, performans skorlarını ve SEO yapılandırma stratejisini sergileyen bir vitrindir.

---

## 🏗️ Performans Odaklı Mimari ve Dizin Yapısı

Proje, uluslararası SEO (International SEO) standartlarına tam uyum sağlamak için URL bazlı statik dil ayrımına (Routing) gitmiştir:

```text
📦 Rumi-Global-Architecture
 ┣ 📂 css/                  # Optimize edilmiş ve minify edilmiş stil dosyaları
 ┣ 📂 js/                   # Render-blocking yaratmayan etkileşim betikleri
 ┣ 📜 .htaccess             # Apache sunucu yapılandırması (Clean URL & Caching)
 ┣ 📜 robots.txt            # Arama motoru bot (crawler) yönlendirmeleri
 ┃
 ┣ 📜 index.html            # TR (Ana Dil) Anasayfa
 ┣ 📜 en_index.html         # EN (İngilizce) Lokalizasyonu
 ┣ 📜 ru_index.html         # RU (Rusça) Lokalizasyonu
 ┃
 ┣ 📜 contact.html          # TR İletişim
 ┣ 📜 en_contact.html       # EN İletişim
 ┗ 📜 ru_contact.html       # RU İletişim
```

---

## 🔥 Temel Modüller ve Mühendislik Detayları

![Rumi Logistics UI](home-page-screen.png)

### 1. %90+ Core Web Vitals ve Sayfa Hızı Optimizasyonu
Lojistik sektöründe müşteriyi kaçırmamanın en temel kuralı hızdır. Sitenin altyapısı, gereksiz DOM yüklerinden arındırılarak Google PageSpeed Insights testlerinde en üst segment (Yeşil Skor) alacak şekilde optimize edilmiştir.
*   **Asset Optimization:** Tüm resimler ve ikonlar yeni nesil formatlarda (WebP/SVG) sunulmuştur.
*   **Sunucu Caching:** `.htaccess` üzerinden Browser Caching (Tarayıcı Önbellekleme) aktif edilerek, sayfalar arası geçiş süresi minimuma düşürülmüştür.

![PageSpeed Optimization](speed-screen.png)

### 2. On-Page SEO ve Meta Tag Mühendisliği (Türkiye Pazarı)
Arama motoru sonuç sayfalarında (SERP) tıklanma oranını (CTR) maksimize etmek için Türkiye pazarına özel `<head>` mimarisi işlenmiştir:
*   **Mikro-Lokasyon Hedeflemesi:** "Kırgızistan kargo, Almatı kargo, Taşkent kargo" gibi spesifik rota bazlı anahtar kelimeler (keywords) sisteme entegre edilmiştir.
*   **Zengin Arama Sonuçları (Rich Snippets):** Meta description etiketlerinde CTR oranını artırmak amacıyla onay işaretleri (✔) kullanılarak ana hizmetler vurgulanmıştır.

![TR SEO Architecture](home-page-seo.png)

### 3. Hardcoded i18n ve Multilingual SEO (Global Pazar)
Sitenin İngilizce ve Rusça versiyonları sadece yüzeysel bir çeviriden ibaret değildir; doğrudan hedef dildeki arama motoru botlarına (Google, Yandex) özel olarak kodlanmıştır.
*   **Uluslararası OpenGraph & Meta:** İngilizce sayfaların `title`, `description` ve `og:description` etiketleri ("Safe transportation services...", "Full truck") global arama hacimlerine göre statik olarak optimize edilmiştir.
*   **Arama Motoru İzolasyonu:** Her dilin ayrı fiziksel dosyalarda barındırılması, arama motorlarının sitenin uluslararası yapısını kusursuz taramasını (crawling) sağlar.

![EN SEO Architecture](en-page-seo.png)

---

## 🛠️ Kullanılan Teknoloji Yığını (Tech Stack)

*   **Frontend:** HTML5 (Semantik SEO odaklı), CSS3, Vanilla JavaScript
*   **Server Configuration:** Apache / `.htaccess`
*   **SEO Tools:** OpenGraph Protocol, Canonical Tags, Meta Tag Engineering, i18n
*   **Performance:** Static Delivery, Asset Minification, Web Vitals Optimization

> *"Global pazarda rekabet eden bir web sitesinin en büyük silahı, saniyeden kısa sürede açılması ve doğru dildeki müşteriyi arama motorlarından organik olarak yakalamasıdır."*
