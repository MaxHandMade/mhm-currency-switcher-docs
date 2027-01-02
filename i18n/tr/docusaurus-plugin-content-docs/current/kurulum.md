---
sidebar_position: 2
title: Kurulum
slug: /installation
---

# Kurulum ve Gereksinimler

## Gereksinimler

| Gereksinim | Minimum Sürüm |
|-----------|---------------|
| WordPress | 7.0 |
| PHP | 8.2 |
| WooCommerce | 11.1 |

WordPress veya PHP sürümünüz daha eskiyse WordPress güncellemeyi kurmaz, mevcut sürümünüz çalışmaya devam eder. WooCommerce sürümünüz daha eskiyse bu eklentiden önce WooCommerce'i güncelleyin.

## Kurulum Adımları

1. `mhm-currency-switcher` klasörünü `/wp-content/plugins/` dizinine yükleyin
2. **Eklentiler** menüsünden eklentiyi etkinleştirin
3. WooCommerce'in yüklü ve etkin olduğundan emin olun
4. **WooCommerce > MHM Currency** sayfasına gidin

Yönetim sayfasını görebilmek için `manage_woocommerce` yetkisine sahip olmanız gerekir (mağaza yöneticisi ve site yöneticisi rolleri bu yetkiye sahiptir).

## Etkinleştirme Sonrası Durum

Eklenti ilk etkinleştirildiğinde:

- **Para birimi listesi boş başlar.** Hazır para birimi eklenmez; istediklerinizi kendiniz eklersiniz.
- Konum algılama **kapalı** olarak gelir (2.2.0'dan itibaren). Ziyaretçinin ülkesini IP adresinden çözmek bir veri işleme kararıdır; bu yüzden bilerek açmanız beklenir. Güncelleme yapan mağazalarda daha önce seçilmiş ayar olduğu gibi kalır.
- Dönüştürücü görünümü şu varsayılanlarla gelir: bayrak **açık**, simge **açık**, kod **açık**, para birimi adı **kapalı**, boyut **Orta**.
- Önbellek uyumluluğu modu **açık** olarak gelir (bkz. [Gelişmiş Ayarlar](/docs/advanced-settings)).

> **Not:** Temel para biriminiz (base currency) her zaman WooCommerce ayarlarından okunur. Değiştirmek için **WooCommerce > Ayarlar > Genel > Para birimi seçenekleri** bölümüne gidin. Temel para birimini eklentinin para birimi listesine ekleyemezsiniz — o zaten çevirinin çıkış noktasıdır.

## Yönetim Sekmeleri

Eklentinin yönetim ekranı beş sekmeden oluşur:

| Sekme | İçerik |
|-------|--------|
| **Para Birimlerini Yönet** | Para birimi listesi, kur, komisyon, yuvarlama, sıralama |
| **Görüntüleme Seçenekleri** | Dönüştürücünün görünümü ve ürün fiyat bileşeni |
| **Gelişmiş** | Konum algılama, otomatik kur güncelleme aralığı ve önbellek uyumluluğu |
| **Nasıl kullanılır** | Dönüştürücünün sitenize nerelerde yerleştirilebileceğini gösteren kopyalanabilir kod örnekleri |
| **Hakkında** | Eklentinin sürümü ile belge, destek ve kaynak kod bağlantıları |

Değişiklikleriniz kaydedilmemişse sayfanın üstünde bir uyarı çubuğu belirir. **Değişiklikleri kaydet** düğmesi hem bu çubukta hem de sayfanın altında bulunur ve bütün sekmelerdeki değişiklikleri tek seferde kaydeder.

## Diller

Eklenti İngilizce, Türkçe, Almanca, İspanyolca, Fransızca, İtalyanca, Brezilya Portekizcesi, Felemenkçe ve Lehçe gelir; bu dillerden birini kullanan bir sitede eklentinin tamamı, desteklenen her WordPress sürümünde (7.0 ve üstü) o dilde görünür. WordPress.org'da dilinize ait bir dil paketi varsa öncelik pakettedir; paketin henüz taşımadığı metinleri eklentinin kendi çevirisi tamamlar. Başka dillere çeviriler [translate.wordpress.org](https://translate.wordpress.org/projects/wp-plugins/mhm-currency-switcher/) üzerinde yapılır; WordPress.org hesabı olan herkes katkıda bulunabilir.
