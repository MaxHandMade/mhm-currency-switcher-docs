---
sidebar_position: 12.5
title: "Geliştiriciler için"
slug: /developers
---

# Geliştiriciler için

*2.4.0 sürümünden beri.* Eklenti, bir tutarı mağazanın temel para biriminden dönüştürmesi gereken diğer eklentiler için dört genel işlev ve ürün fiyatlarını kendisi belirleyen eklentiler için bir filtre sunar. Bunlar yalnızca WooCommerce etkinken mevcuttur.

Verilen güvence şudur: `mhmcs_convert()`, mağaza vitrininin bir sepet satırı için kullandığı kur, komisyon ve yuvarlama kuralının aynısını kullanır. Bit düzeyinde aynı kayan nokta sonuçları garanti edilmez; miktar, vergi ve WooCommerce'in kendi toplam yuvarlaması sizin formülünüzde kalır. API bir tutarı dönüştürür; bir ürünün [ürüne özel sabit fiyatı](/docs/fixed-prices) hakkında hiçbir şey bilmez.

## Dört işlev

```php
mhmcs_convert( float $amount, string $to ): float
mhmcs_can_convert( string $to ): bool
mhmcs_get_rate( string $to ): float
mhmcs_get_decimals( string $currency ): int
```

Para birimi kodlarındaki boşluklar kırpılır ve kodlar büyük harfe çevrilir. Üç harf olmayan bir kod, bilinmeyen para birimi olarak değerlendirilir.

- `mhmcs_convert()`, temel para birimindeki bir tutarı etkin kur (komisyon dahil) ve para biriminin yuvarlama kuralıyla hedef para birimine dönüştürür. Temel para birimi için tutar değiştirilmeden döndürülür, sıfır ise `0.0` döndürür. Sonuç, para biriminin ondalık basamaklarına yuvarlanmaz; bunun için `mhmcs_get_decimals()` kullanılmalıdır.
- `mhmcs_can_convert()`, para birimine dönüştürme yapılıp yapılamayacağını bildirir. Temel para birimi için true döner; diğer durumlarda yalnızca yapılandırılmış, etkin ve kullanılabilir bir kuru olan para birimi için true döner. Hiçbir zaman istisna fırlatmaz.
- `mhmcs_get_rate()`, eklentinin bir siparişe `_mhmcs_exchange_rate` olarak kaydettiği etkin kuru (komisyon dahil) döndürür. Temel para birimi için bu değer `1.0` olur.
- `mhmcs_get_decimals()`, para biriminin fiyatlarının kaç ondalık basamakla gösterildiğini döndürür: para biriminin kendi ayarı (0 dahil) ya da para biriminin bir ayarı olmadığında ve temel para biriminde WooCommerce'in `woocommerce_price_num_decimals` seçeneği. Yapılandırılmış ancak devre dışı olan bir para birimi de yanıt verir, çünkü ondalık basamaklar satış izni değil, bir biçimlendirme bilgisidir.

## İstisnalar

`mhmcs_convert()`, `mhmcs_get_rate()` ve `mhmcs_get_decimals()`, para birimi kullanılamadığında `MhmCurrencySwitcher\Api\ConversionUnavailable` fırlatır (testlerde taklit edilebilmesi için final olmayan bir `RuntimeException`). `get_reason()` nedeni döndürür:

| Neden | Anlamı |
|---|---|
| `unknown_currency` | Kod yapılandırılmamış ya da üç harfli bir kod değil. |
| `disabled` | Para birimi yapılandırılmış ancak etkin değil. |
| `no_usable_rate` | Kur sıfır ya da daha düşük veya komisyon etkin kuru bu düzeye indiriyor. |
| `not_finite` | Dönüştürülen tutar sonsuz ya da bir sayı değil. |
| `stale_base` | *2.4.1 sürümünden beri.* Kur, önceki bir temel para birimine göre girilmiş ya da en son ona göre senkronize edilmiş. Yanlış tutar vereceği için yeniden senkronize edilene veya onaylanana kadar kullanılmaz. |

Nedenler kümesi kapalı değildir. Sonraki bir sürüm yeni nedenler ekleyebilir; bu yüzden bilinmeyen bir neden düz bir "dönüştürülemiyor" olarak ele alınmalıdır. İleti İngilizcedir, geliştiricilere yöneliktir ve hiçbir zaman çağıranın rastgele girdisini değil, yalnızca normalleştirilmiş üç harfli bir kodu içerir.

`mhmcs_convert()`, tutar negatif, `NAN` veya `INF` olduğunda ayrıca `InvalidArgumentException` fırlatır. `mhmcs_get_decimals()`, listeden kaldırılmış bir para birimi için `unknown_currency` fırlatır; bu nedenle eski bir siparişin para biriminin ondalık basamaklarını sorgularken bu istisna yakalanmalıdır.

## API'nin varlığını algılama

İşlevler `plugins_loaded` önceliği 10'da tanımlanır. Bunlar 11 veya daha sonraki bir öncelikte denetlenmelidir; daha önce `function_exists()` false döndürür ve eklenti yokmuş gibi görünür.

```php
add_action( 'plugins_loaded', function () {
    if ( ! function_exists( 'mhmcs_convert' ) ) {
        return; // Currency Switcher (2.4.0 or later) is not active.
    }

    try {
        $converted = mhmcs_convert( (float) $product->get_price(), 'EUR' );
        $decimals  = mhmcs_get_decimals( 'EUR' );
        $price     = round( $converted, $decimals );
    } catch ( \MhmCurrencySwitcher\Api\ConversionUnavailable $e ) {
        // Sell in the base currency only: $e->get_reason() says why.
    }
}, 11 );
```

Gerçek bir entegrasyonda çağrı, `plugins_loaded` geri çağrısının içine değil, tutara ihtiyaç duyulan yere konur; yukarıdaki geri çağrı yalnızca algılamayı ve önceliği gösterir.

## Tutarlar, kurlar ve yuvarlama

- `$amount` bir float değerdir. WooCommerce fiyatları dize olduğundan bunları `(float) $product->get_price()` ile kendiniz dönüştürmeniz gerekir. `strict_types=1` bildiren bir dosyadan dize geçirmek `TypeError` ile sonuçlanır.
- Ana tutar en fazla 6 ondalık basamaklı bir float olarak verilmelidir. Mağaza vitrini bir sepet satırına ana fiyatını bu şekilde iletir ve eklentinin güvencesi bu yolu tanımlar.
- Negatif bir tutar reddedilir. Eklentinin komisyonlarda yaptığı gibi, tutarın mutlak değeri dönüştürülmeli ve işaret sonradan geri eklenmelidir.
- Kur bilgi amaçlıdır. `mhmcs_convert()` her zaman `amount × mhmcs_get_rate()` değildir, çünkü üzerine para biriminin yuvarlama kuralı uygulanır. Bir tutar için `mhmcs_convert()` kullanılmalıdır.
- Tek bir istek içinde, bir döviz kuru eşitlemesi iki çağrı arasında kuru değiştirebilir. Birden fazla tutarın birbiriyle tutarlı olması gerekiyorsa çağrılar art arda yapılmalıdır.

## Dönüştürme API'si mi, `mhmcs_should_convert` filtresi mi?

Bunlar farklı sorulara yanıt verir. `mhmcs_can_convert( 'EUR' )`, "bu mağaza EUR ile satış yapabilir mi" sorusunu sorar; bu yalnızca para birimi listesine ve kurlarına bağlıdır. `mhmcs_should_convert` filtresi ise "bu isteğin fiyatları dönüştürülmeli mi" sorusunu sorar; bu isteğe (yönetim paneli, REST, önbellek modu) bağlıdır. API, ziyaretçinin çerezini ve istek bağlamını yok sayar; her zaman mağaza adına yanıt verir.

## Sınırlamalar

- Çoklu site: API'nin `switch_to_blog()` sonrasında çağrılması desteklenmez. Eklenti para birimi listesini istek başına bir kez yükler; bu nedenle isteğin başladığı siteyi tanımlamaya devam eder.
- Mağazanın temel para birimi WooCommerce'te değiştirilirse API, yeni temel para birimi için mağaza vitrininin geçerli kuralını izler. 2.4.1 sürümünden beri, kuru hâlâ önceki temel para birimine dayanan bir para birimi, kuru yenisine göre senkronize edilene ya da onaylanana kadar kullanılamaz (`stale_base`); bkz. [Mağazanızın temel para birimi değiştiğinde](/docs/managing-currencies#base-currency-change).
- Temel para birimi, `get_option()` ile okunan `woocommerce_currency` seçeneğidir; bu nedenle bir `option_woocommerce_currency` filtresi uygulanır. `get_woocommerce_currency()` görüntülenen para birimidir; önbelleğe alınabilir bir sayfada, ziyaretçi başka bir para birimi seçmiş olsa bile bu temel para birimidir.

## `mhmcs_use_fixed_price` filtresi

[Ürüne özel sabit fiyat](/docs/fixed-prices), dönüştürülmüş fiyatın yerini alır. Her sepet satırının fiyatını kendisi belirleyen bir eklenti (örneğin tutarı rezervasyona göre değişen bir rezervasyon ürünü), bir ürünü bu davranışın dışında bırakarak ana fiyatının bunun yerine döviz kuruyla dönüştürülmesini sağlayabilir:

```php
add_filter( 'mhmcs_use_fixed_price', function ( $use, $product_id, $currency, $price ) {
    return my_plugin_owns_product( $product_id ) ? false : $use;
}, 10, 4 );
```

Argümanlar: `bool $use` (varsayılan `true`), `int $product_id` (ürün veya varyasyon), `string $currency` (fiyatlandırılan para birimi) ve `float $price` (kullanılacak sabit fiyat). Ürünü yalnızca katı bir `false` hariç tutar. Filtre yalnızca bir sabit fiyat mevcut olduğunda sorgulanır ve eklentinin sabit fiyat okuduğu her yerde uygulanır: mağaza fiyatları, varyasyonlar, `wc/v3` REST API ve ürün widget'ı.

Bir ürün için verilen yanıt sabit tutulmalıdır: WooCommerce, değişken bir ürünün fiyat aralığını para birimi başına önbelleğe alır ve değişen bir yanıt orada ancak bu önbellek yeniden oluşturulduğunda görünür. Geri çağrınızdan `$product->get_price()` çağrılmamalıdır, çünkü bu işlev filtreyi yeniden çalıştırır.
