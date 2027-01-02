---
slug: currency-switcher-v2.5.0-release
title: "Currency Switcher 2.5.0 — daha kesin küçük kurlar ve beş yeni dil"
authors: [maxhandmade]
tags: [release, currency-switcher]
date: 2027-01-02T12:00
---

2.5.0 küçük döviz kurlarını daha kesin hesaplar, sabit komisyonun gerçekte ne yaptığını gösterir ve beş dil ekler. En düşük sürümler de yükseldi; bu yüzden önce sıradaki bölümü okuyun.

{/* truncate */}

## Güncellemeden önce

2.5.0 için **WordPress 7.0, WooCommerce 11.1 ve PHP 8.2** veya üstü gerekir.

- **WordPress veya PHP sürümünüz daha eskiyse** WordPress güncellemeyi kurmaz. Mevcut sürümünüz çalışmaya devam eder.
- **WooCommerce sürümünüz daha eskiyse** önce WooCommerce'i, sonra bu eklentiyi güncelleyin.

## Küçük kurlar daha kesin

Mağazanızın temel para birimi zayıfsa kurları küçük sayılardır ve kur kaynağı bunlar için yalnızca yaklaşık üç basamak verir. Temel para birimi Türk lirası olduğunda bir lira, 0.01933 yerine 0.0193 ABD doları olarak geliyordu. Eklenti artık ABD doları tablosunu da istiyor ve eksik basamakları ondan hesaplıyor. Ayarlamanız gereken bir şey yok; bir sonraki eşitleme bunu kendiliğinden yapar. Bkz. [Kurları Eşitleme](/docs/managing-currencies).

## Sabit komisyonun etkisini görün

Sabit komisyon fiyata değil, döviz kuruna eklenir. Kur küçükken bu büyük fark yaratır: 0.0193 kuruna eklenen 1, fiyatları yaklaşık 53 katına çıkarır. **Para Birimlerini Yönet** artık komisyonun altında toplamı gösteriyor ve fiyatlar çok yükseliyorsa uyarıyor. Hesabın kendisi değişmedi.

## Beş yeni dil

Eklenti artık Fransızca, İtalyanca, Brezilya Portekizcesi, Felemenkçe ve Lehçe dillerinde de sunuluyor. Bunlar, ana dili o dil olan birinin henüz incelemediği makine çevirileridir. Düzeltmeleri [translate.wordpress.org](https://translate.wordpress.org/projects/wp-plugins/mhm-currency-switcher/) üzerinden önerebilirsiniz.

## Düzeltmeler

- Temel para birimi değiştikten sonra varyasyonlu bir ürün eski fiyat aralığını göstermeye devam edebiliyordu. Sepette her zaman doğru fiyat uygulandı.
- Storefront temasının menüsünde para birimi listesi ekranın dışında açılabiliyordu.
- Astra temasının menüsünde para birimi listesi olması gerekenden birkaç kat daha uzundu.
- Telefonda son ayarlar sekmesi ekranın dışında kalıyordu.

[GitHub'da 2.5.0](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.5.0)
