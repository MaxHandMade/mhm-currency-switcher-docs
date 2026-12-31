---
slug: currency-switcher-v2.4.1-release
title: "Currency Switcher 2.4.1 — temel para birimi değişince yanlış fiyat yok"
authors: [maxhandmade]
tags: [release, currency-switcher]
date: 2026-12-17T12:00
---

2.4.1, mağazanızın temel para birimi değiştiğinde fiyatlarınızı korur: kuru hâlâ eski temel para birimine ait olan bir para birimi, kuru güncellenene kadar gizlenir. Eklenti WordPress 7.2 ile de test edildi.

{/* truncate */}

## Kuru eskiyen para birimi yanlış fiyatla gösterilmez, gizlenir

Her döviz kuru mağazanızın temel para birimine dayanır. Önceki sürümlerde, WooCommerce'te temel para birimini değiştirdiğinizde eski kurlar güncellenene kadar kullanılmaya devam eder, bu sürede dönüştürülen fiyatlar yanlış çıkardı. Artık her kur hangi temel para birimine ait olduğunu hatırlıyor. Temel para birimi değişince eklenti, kuru eskisine ait olan para birimlerini gizler ve ziyaretçiler fiyatları yeni temel para biriminde görür. Mevcut siparişler etkilenmez.

Otomatik kurlar, değişiklikten kısa süre sonra kendiliğinden çalışan bir senkronizasyonla geri gelir; **Kurları şimdi eşitle** düğmesine tıklarsanız hemen gelir. Manuel kurlar, yeni kuru girdiğinizde ya da yazılı değerin zaten doğru olduğunu tek tıkla onayladığınızda geri gelir. Neyin beklediğini yönetim panelindeki bildirim ve **Para Birimlerini Yönet** sekmesi gösterir. Adımlar: [Mağazanızın temel para birimi değiştiğinde](/docs/managing-currencies#base-currency-change).

## Güncellemeden önce

- **Temel para birimini daha önce değiştirdiyseniz ve o zamandan beri senkronizasyon çalışmadıysa** otomatik kurlu para birimleriniz güncellemenin hemen ardından gizlenir. Fiyatları zaten yanlıştı. Geri getirmek için **Kurları şimdi eşitle** düğmesine tıklayın.
- **2.4.0 kullanırken değiştirdiyseniz ve o zamandan beri bir senkronizasyon çalıştıysa** manuel kurlarınızı kendiniz kontrol edin. Eklenti bunların eski temel para birimine göre girildiğini anlayamaz. Bkz. [Bilinen sınırlar](/docs/known-limits#manual-rates-before-241).

Temel para biriminizi hiç değiştirmediyseniz hiçbir şey farklı görünmez.

## Geliştiriciler için

[Dönüştürme API'si](/docs/developers) böyle bir para birimini yeni `stale_base` nedeniyle kullanılamaz olarak bildirir. Eklentiniz bilmediği bir nedeni zaten "dönüştürülemiyor" sayıyorsa değiştirmeniz gereken bir şey yok.

[GitHub'da 2.4.1](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.4.1)
