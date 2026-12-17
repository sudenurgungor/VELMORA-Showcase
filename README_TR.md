
# VELMORA

**İki Dilli Moda E-Ticaret Mobil Uygulaması ve Yönetim Paneli**

**Türkçe** | [English](README.md)

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white)
![Showcase](https://img.shields.io/badge/Repository-Showcase-7C3AED?style=flat-square)

## Proje Hakkında

VELMORA, Flutter tabanlı bir Android alışveriş uygulamasını Next.js tabanlı bir yönetim paneliyle bir araya getiren, iki dilli bir moda e-ticaret portföy projesidir.

Proje; modern mobil uygulama geliştirme, ilişkisel veritabanı tasarımı, güvenli backend mimarisi, çoklu dil desteği ve e-ticaret iş mantığını bir araya getirmektedir.

Görsel kimliği; profesyonel ürün fotoğrafları, zarif tipografi, fildişi tonları ve moda odaklı minimalist bir arayüzden oluşmaktadır.

<p align="center">
  <img src="media/android-onboarding.png" width="30%" alt="Karşılama Ekranı">
  <img src="media/android-home.png" width="30%" alt="Ana Sayfa">
  <img src="media/android-product.png" width="30%" alt="Ürün Detayı">
</p>

## Temel Özellikler

### Mobil Alışveriş Uygulaması

- Moda odaklı karşılama ekranları ve ürün keşfi
- Ürün arama ve kategori filtreleme
- Görsel galeri ve yakınlaştırma destekli ürün detayları
- Ürün varyantları, beden seçimi ve stok durumu
- Favori ürün yönetimi
- Varyant bazlı alışveriş sepeti
- Adres bazlı sipariş oluşturma simülasyonu
- Sipariş onayı ve kalıcı demo sipariş geçmişi
- Türkçe ve İngilizce dil desteği
- TRY ve USD para birimi desteği
- Çevrimdışı portföy demonstrasyonu

### Yönetim Paneli

- Mobil ve masaüstü uyumlu arayüz
- Rol tabanlı personel erişimi
- Katalog ve kategori yönetimi
- Ürün ve stok yönetimi
- Özel medya taslaklarının yönetimi
- Korumalı koleksiyon önizlemeleri
- Demo sipariş ve sipariş karşılama süreçlerinin yönetimi
- TRY ve USD tutarlarının ayrı raporlanması
- Türkçe ve İngilizce dil desteği
- TOTP tabanlı çok faktörlü personel kimlik doğrulaması

## Kullanılan Teknolojiler

| Kategori | Teknolojiler |
| --- | --- |
| Mobil Uygulama | Flutter, Dart |
| Durum Yönetimi | Riverpod |
| Sayfa Yönlendirme | GoRouter |
| Yönetim Paneli | Next.js, React, TypeScript |
| Arayüz Bileşenleri | Tailwind CSS, shadcn/ui, Lucide |
| Veri Görselleştirme | Recharts |
| Backend | Supabase |
| Veritabanı | PostgreSQL |
| Kimlik Doğrulama | Supabase Auth, TOTP MFA |
| Dosya Depolama | Supabase Storage |
| Veritabanı Güvenliği | Row-Level Security, Kısıtlı RPC İşlemleri |
| Dil Desteği | Türkçe, İngilizce |
| Versiyon Kontrolü | Git, GitHub |

## Sistem Mimarisi

VELMORA, birbirinden bağımsız olarak gösterilebilen iki istemci içerir: çevrimdışı Android alışveriş uygulaması ve yerel yönetim paneli.

```mermaid
flowchart TD
    A[Çevrimdışı Android Demo] --> B[Yerleşik Ürün Kataloğu]
    A --> C[Yerel Favoriler, Sepet ve Demo Siparişler]

    D[Yapılandırılmış Flutter Uygulaması] --> E[Supabase Auth ve API]

    F[Next.js Yönetim Paneli] --> G[Personel Kimlik Doğrulama ve MFA]
    G --> H[Yetki Kapsamlı RPC İşlemleri]

    E --> I[(PostgreSQL)]
    H --> I
    H --> J[Özel Supabase Storage]
```

Backend bağlantısı yapılandırılmış mobil uygulama ve yönetim paneli ortak bir backend mimarisini kullanmaktadır.

Bağımsız Android portföy demosu ise çevrimdışı çalışmakta ve simüle edilen siparişleri cihaz üzerinde saklamaktadır.

## Mobil Uygulama Ekran Görüntüleri

### Karşılama, Ana Sayfa ve Ürün Detayları

<p align="center">
  <img src="media/android-onboarding.png" width="30%" alt="Karşılama">
  <img src="media/android-home.png" width="30%" alt="Ana Sayfa">
  <img src="media/android-product.png" width="30%" alt="Ürün Detayı">
</p>

### Alışveriş Sepeti ve İki Dilli Sipariş Ekranı

<p align="center">
  <img src="media/android-bag.png" width="30%" alt="Alışveriş Sepeti">
  <img src="media/android-checkout-en.png" width="30%" alt="İngilizce Sipariş Ekranı">
  <img src="media/android-checkout-tr.png" width="30%" alt="Türkçe Sipariş Ekranı">
</p>

### Sipariş Onayı ve Sipariş Geçmişi

<p align="center">
  <img src="media/android-confirmation.png" width="30%" alt="Sipariş Onayı">
  <img src="media/android-order-history.png" width="30%" alt="Sipariş Geçmişi">
</p>

## Yönetim Paneli Ekran Görüntüleri

### İngilizce Yönetim Paneli — Masaüstü

![İngilizce Yönetim Paneli](media/admin-overview-en-desktop.png)

### Türkçe Yönetim Paneli — Masaüstü

![Türkçe Yönetim Paneli](media/admin-overview-tr-desktop.png)

### Mobil Uyumlu Yönetim Paneli

<p align="center">
  <img src="media/admin-overview-en-mobile.png" width="40%" alt="İngilizce Mobil Yönetim Paneli">
  <img src="media/admin-overview-tr-mobile.png" width="40%" alt="Türkçe Mobil Yönetim Paneli">
</p>

### Demo Sipariş Yönetimi

![Demo Sipariş Yönetimi](media/admin-demo-order.png)

### Koleksiyon Önizlemesi

![Koleksiyon Önizlemesi](media/admin-collection-preview.png)

## Teknik Özellikler

### Çoklu Dil ve Para Birimi Yönetimi

- Dil ve işlem para biriminin bağımsız seçilebilmesi
- Türkçe ve İngilizce arayüz desteği
- TRY ve USD için ayrı katalog fiyatları
- Teslimat konumuna bağlı sipariş hesaplamaları
- Para birimine duyarlı biçimlendirme ve raporlama

### Sipariş ve Stok Yönetimi

- Varyant bazlı ürün seçimi
- Yapılandırılmış backend üzerinde işlemsel stok güncellemeleri
- Güvenli sipariş tekrarlarını destekleyen istek tanımlayıcıları
- Ürün ve fiyat bilgilerinin sipariş geçmişinde korunması
- Stok doğrulaması ve kayıt altına alınan personel stok düzenlemeleri

### Güvenlik ve Yetkilendirme

- Supabase kimlik doğrulaması
- PostgreSQL Row-Level Security (RLS)
- Rol tabanlı erişim kontrolü
- Personel için TOTP tabanlı çok faktörlü kimlik doğrulama
- Yetki kapsamlı veritabanı işlemleri
- Özel medya depolama alanı
- Korumalı denetim kayıtları

### Çevrimdışı Demonstrasyon

Android portföy sürümü, yerleşik katalog verileri ve yerel veri saklama mekanizmaları sayesinde canlı backend bağlantısına ihtiyaç duymadan alışveriş deneyiminin gösterilmesini sağlar.

Favoriler, alışveriş sepeti ve simüle edilen sipariş kayıtları cihaz üzerinde saklanmaktadır.

## Yazılım Geliştirme Kazanımları

VELMORA projesi aşağıdaki alanlardaki uygulamalı yazılım geliştirme deneyimimi yansıtmaktadır:

- Çapraz platform mobil uygulama geliştirme
- Full-stack web uygulaması geliştirme
- Responsive yönetim paneli tasarımı
- İlişkisel veritabanı mimarisi
- Güvenli kimlik doğrulama ve yetkilendirme
- E-ticaret iş mantığı
- Durum yönetimi ve repository tabanlı mimari
- Uluslararasılaştırma ve çoklu para birimi yönetimi
- Çevrimdışı uygulama iş akışları
- Otomatik testler ve teknik dokümantasyon

## Proje Durumu

**Portföy Sürümü — Yerel ve Çevrimdışı Demonstrasyon**

Android alışveriş uygulaması ve yerel yönetim paneli iş akışlarına ilişkin doğrulamalar dokümante edilmiştir.

| Bileşen | Durum |
| --- | --- |
| Android Portföy Demosu | Geliştirildi |
| Türkçe ve İngilizce Dil Desteği | Geliştirildi |
| Çevrimdışı Alışveriş Deneyimi | Geliştirildi |
| Yerel Yönetim Paneli | Geliştirildi ve yerel ortamda doğrulandı |
| Personel Kimlik Doğrulama ve MFA | Yerel ortamda doğrulandı |
| Sipariş ve Sipariş Karşılama Süreçleri | Simülasyon |
| Barındırılan Staging Ortamı | Beklemede |
| Canlı Ödeme Entegrasyonu | Mevcut kapsam dışında |
| Production Dağıtımı | Doğrulanmadı |
| iOS Sürümü | Doğrulanmadı |

Portföy demonstrasyonu gerçek ödeme işlemleri gerçekleştirmez veya ticari gönderim başlatmaz.

Çevrimdışı Android uygulaması ve yerel yönetim paneli birbirinden bağımsız demonstrasyonlardır. Çevrimdışı uygulamada oluşturulan siparişler yönetim panelinin test ortamıyla senkronize edilmez.

## Kaynak Kod ve Erişilebilirlik

VELMORA, kişisel bir yazılım mühendisliği portföy projesidir.

Bu herkese açık repository; uygulamanın özelliklerini, teknik mimarisini, arayüz tasarımlarını ve seçili geliştirme detaylarını sergilemek amacıyla hazırlanmıştır.

Uygulamanın tam kaynak kodu ve Android APK dosyası bu repository üzerinden herkese açık olarak paylaşılmamaktadır.

## Geliştirici

**Sude Güngör**

Yazılım Geliştirici | Backend, Web ve Mobil Uygulama Geliştirme

[![Portfolio](https://img.shields.io/badge/Portfolio-7C3AED?style=for-the-badge&logo=netlify&logoColor=white)](https://sudegungor.netlify.app/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/sudenurgungor)

---

Sude Güngör tarafından tasarlandı ve geliştirildi.
