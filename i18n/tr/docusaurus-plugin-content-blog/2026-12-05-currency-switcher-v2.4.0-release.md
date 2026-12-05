---
slug: currency-switcher-v2.4.0-release
title: "Currency Switcher 2.4.0 — diğer eklentiler için dönüştürme API'si"
authors: [maxhandmade]
tags: [release, currency-switcher]
date: 2026-12-05T12:00
---

2.4.0, diğer eklentilerin tutarları mağazanızın kendi kurlarıyla dönüştürmesine ve bir ürünü sabit fiyatının dışında tutmasına olanak tanır. Mevcut bir siparişin ödemesi artık siparişin verildiği para birimini korur. Ayarlanacak bir şey yok.

{/* truncate */}

## Diğer eklentiler için bir dönüştürme API'si

Rezervasyon veya kiralama eklentisi gibi kendi tutarlarını gösteren ya da tahsil eden bir eklenti, artık bu tutarları dört fonksiyonla dönüştürebilir: `mhmcs_convert()`, `mhmcs_can_convert()`, `mhmcs_get_rate()` ve `mhmcs_get_decimals()`. `mhmcs_convert()`, mağaza önyüzünüzün bir sepet satırına uyguladığı kur, komisyon ve yuvarlama kuralının aynısını kullanır; böylece başka bir eklentinin gösterdiği tutar, sepetin tahsil ettiği tutarla eşleşir. Satış yapılamayan bir para birimi, yanlış bir sayı yerine bir gerekçeyle reddedilir. Ayrıntılar yeni [Geliştiriciler için](/docs/developers) sayfasındadır.

## Başka bir eklenti bir ürünü sabit fiyatının dışında tutabilir

[Ürüne özel sabit fiyat](/docs/fixed-prices), dönüştürülmüş fiyatın yerini alır. Bu, sıradan bir ürün için doğrudur; ancak fiyatı her rezervasyonda farklı olan bir rezervasyon gibi, tutarını başka bir eklentinin her sepet satırında belirlediği bir ürün için doğru değildir. Yeni `mhmcs_use_fixed_price` filtresi, o eklentinin "bu ürünün fiyatını bunun yerine döviz kuruyla dönüştür" demesine olanak tanır. Bir eklenti bu filtreyi kullanmadıkça hiçbir şey değişmez.

## Mevcut bir siparişin ödemesi para birimini korur

Hâlihazırda var olan bir sipariş blok ödeme sayfası üzerinden ödendiğinde (örneğin başka bir cihazda açılan bir ödeme bağlantısından ya da başka bir eklentinin belirli bir para biriminde oluşturduğu bir sipariş için), eklenti eskiden ödemeyi yapan ziyaretçinin para birimini siparişe kaydediyordu. Bu durumda siparişin kayıtlı para birimi ve kuru, sipariş toplamlarıyla uyuşmayabiliyordu. Sipariş artık verildiği para birimini korur. Normal ödeme süreci değişmedi.

## Bu sürümde ayrıca

Hakkında sekmesi artık bu belgelerin yazıldığı dört dilin tamamını listeliyor: İngilizce, Türkçe, Almanca ve İspanyolca.

[GitHub'da 2.4.0](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.4.0)
