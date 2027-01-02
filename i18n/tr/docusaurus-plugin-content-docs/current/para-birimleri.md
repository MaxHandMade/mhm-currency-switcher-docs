---
sidebar_position: 3
title: Para Birimlerini Yönet
slug: /managing-currencies
---

# Para Birimlerini Yönet

**WooCommerce > MHM Currency > Para Birimlerini Yönet** sekmesi

Mağazanızda kullanılacak para birimlerini burada yapılandırırsınız.

## Para Birimi Tablosu

| Sütun | Açıklama |
|-------|----------|
| **Etkin** | Para birimini açıp kapatır. Kapalı birimler dönüştürücüde görünmez. |
| **Kod** | ISO 4217 kodu, bayrak simgesi ve para biriminin tam adı |
| **Kur** | Kur türü (Otomatik / Manuel) ve kur değeri |
| **Komisyon** | Kura uygulanacak ek komisyon (Yok / Yüzde / Sabit) |
| **Yuvarlama** | Çevrilen fiyata uygulanacak yuvarlama kuralı |
| **Sıra** | Yukarı/aşağı okları ile listedeki sırayı değiştirir |
| **İşlemler** | Para birimini listeden kaldırır |

Sıralama, dönüştürücü açılır menüsündeki görüntülenme sırasını belirler. Temel para birimi bu
tabloda bir **satır değildir** — tablonun üstünde yazar ve **WooCommerce > Ayarlar > Genel**
bölümünden gelir. Vitrindeki dönüştürücüde ise her zaman ilk sırada yer alır.

## Müşteri Ne Görecek

*1.3.0 ile geldi.*

Her satırın altında bir önizleme satırı vardır: `Müşteri şunu görür: 100,00 <ana> → …`. Bu değer
tarayıcıda tahmin edilmez, **sunucuda mağazanın kendi fiyat biçimlendiricisiyle** hesaplanır;
yani vitrinin uygulayacağı kuru, komisyonu, yuvarlamayı ve sayı biçimini birebir uygular —
**henüz kaydetmediğiniz değişiklikler dahil**. Kuru fiyat üretemeyen satırda tire görünür.

## Para Birimi Başına Sayı Biçimi

*1.3.0 ile geldi.*

Bir satırdaki **Biçimi düzenle** bağlantısı, yalnız o para birimi için beş alan açar:

| Alan | Açıklama |
|-------|----------|
| **Sembol** | Tutarla birlikte gösterilen sembol |
| **Konum** | Sol, Sağ, Sol (boşluklu) veya Sağ (boşluklu) |
| **Ondalık basamak** | Kaç ondalık basamak, 0 ile 4 arası |
| **Ondalık ayırıcı** | Tek karakter |
| **Binlik ayırıcı** | Tek karakter |

WooCommerce bunların yalnız **bir** takımını tutar, çünkü mağazanın tek para birimi olduğunu
varsayar. Buradaki değerler para birimi başınadır ve yalnız o para birimi için geçerlidir.

Girdiler sessizce kabul edilmez, **düzeltilir**: birden uzun ayraç, 0–4 dışında ondalık sayısı,
ya da ondalık ayracıyla aynı olan binlik ayracı. Bir düzeltme yapıldığında ekran bunu söyler —
girdinizi haber vermeden değiştirmez.

## Kur Güncel mi?

*1.3.0 ile geldi.*

Her satırda bir durum satırı, sekme başlığında ise bir özet rozeti bulunur:

| Satır | Anlamı |
|-------|----------|
| **elle girildi** | Kur **Manuel** bir değerdir; onu bir senkron üretmedi |
| **Henüz kur yok — bu para birimi mağazada gösterilmiyor** | Kur 0 ya da eksik; vitrin bu para birimini listelemez |
| **kur kaydedildi, eşitleme kaydı yok** | Kur var ama bu satır için bir senkron zaman damgası yok |
| **Kur N önce güncellendi** | Bu değeri bir senkron üretti, N önce |

"Henüz kayıtlı eşitleme yok" tam olarak bunu söyler: **kayıt yok**. Bir senkronun hiç koşmadığını
iddia etmez — zaman damgası tutmayan bir sürümden yükselen mağazada doğru olan da budur.

## Mağazanızın Temel Para Birimi Değiştiğinde {/* #base-currency-change */}

*2.4.1 ile geldi.*

Her kur, girildiği ya da senkronize edildiği sıradaki temel para birimine aittir. Temel para birimini **WooCommerce > Ayarlar > Genel** altından değiştirirseniz elinizdeki kurlar yanlış fiyat üretir. Bu yüzden eklenti, kuru hâlâ eski temel para birimine dayanan her para birimini gizler: para birimi değiştirici onu listelemez, ziyaretçiler fiyatları yeni temel para biriminde görür. Mevcut siparişleriniz etkilenmez.

Bekleyen bir para birimi olduğu sürece yönetim ekranlarında bir bildirim görünür ve **Para Birimlerini Yönet** hangi para birimlerinin gizlendiğini gösterir. Geri getirmek için:

- **Otomatik** kurlar: değişiklikten kısa süre sonra kendiliğinden bir senkronizasyon çalışır. Beklemek istemezseniz **Kurları şimdi eşitle** düğmesine tıklayın. Kaynak bir para birimi için kur döndürmezse o satırda **Yeniden deneyin** çıkar; isterseniz türü **Manuel** yapıp kuru kendiniz girebilirsiniz.
- **Manuel** kurlar: senkronizasyon bunlara dokunmaz. Yeni kuru girip kaydedin ya da yazılı değer yeni temel para birimi için zaten doğruysa o satırdaki **Bu kur … için doğrudur** düğmesine tıklayın.

Bildirim elle kapatılamaz; etkin para birimlerinin hiçbiri beklemediğinde kendiliğinden kaybolur.

## Yeni Para Birimi Ekleme

1. **+ Yeni para birimi** düğmesine tıklayın
2. Açılır listeden istediğiniz para birimini seçin (temel para birimi ve zaten ekli olanlar listede çıkmaz)
3. **Ekle** düğmesine tıklayın
4. Kur, komisyon ve yuvarlama ayarlarını yapın
5. **Değişiklikleri kaydet** düğmesine tıklayın

Yeni eklenen para birimi şu değerlerle gelir: etkin, kur türü **Otomatik**, komisyon **Yok**, yuvarlama **Yok**.

## Kur Türleri

- **Otomatik:** Kur alanı düzenlenemez; değer kur senkronizasyonundan gelir.
- **Manuel:** Kuru kendiniz yazarsınız. Alan 6 ondalık basamağa kadar değer kabul eder.

Senkronizasyon yalnızca **Otomatik** kurları günceller. **Manuel** bir kur, siz değiştirene kadar yazdığınız değerde kalır.

## Komisyon Türleri

Döviz kuruna ek komisyon uygulamak için üç seçenek vardır:

| Tür | Etki | Örnek (kur 0.92) |
|-----|------|------------------|
| **Yok** | Komisyon uygulanmaz | Efektif kur 0.92 |
| **Yüzde** | Kur, yüzde oranında artırılır | %2.5 → 0.92 × 1.025 = 0.943 |
| **Sabit** | Kura sabit bir değer eklenir | 0.03 → 0.92 + 0.03 = 0.95 |

**Sabit** komisyon fiyata değil, kura eklenir; bu yüzden kur küçükken aynı sayının etkisi büyür: 0.0193 kuruna eklenen 1, fiyatları yaklaşık 53 katına çıkarır. *2.5.0'dan beri* satır, sıfırdan büyük sabit komisyonun altında toplamı gösterir; fiyatlar en az bir buçuk katına çıkıyorsa uyarır.

Komisyon türünü **Yok** yaptığınızda önceden girilmiş komisyon değeri de sıfırlanır.

## Yuvarlama

Çevrilen tutarı düzgün bir rakama oturtmak için kullanılır. Yuvarlama, kur ve komisyon uygulandıktan **sonra** devreye girer ve yalnızca ürün fiyatlarıyla sınırlı değildir — kargo, ek ücretler (fees) ve kupon indirimleri de aynı kuralla yuvarlanır.

| Tür | Etki |
|-----|------|
| **Yok** | Yuvarlama uygulanmaz |
| **En Yakına** | Tutarı belirttiğiniz adımın en yakın katına yuvarlar |
| **Yukarı Yuvarla** | Belirttiğiniz adımın bir üst katına yuvarlar |
| **Aşağı Yuvarla** | Belirttiğiniz adımın bir alt katına yuvarlar |

Yuvarlamayı **Yok** dışında bir değere ayarladığınızda iki alan açılır:

- **Adım değeri:** Neye göre yuvarlanacağı (örneğin `1`, `5`, `0.5`)
- **Çıkar:** Yuvarlamadan sonra düşülecek miktar — psikolojik fiyatlama için kullanışlıdır

**Örnek:** Çevrilen fiyat 47,30 · Tür: Yukarı Yuvarla · Adım: 1 · Çıkar: 0,01 → sonuç **47,99**.

> Adım değeri `0` bırakılırsa yuvarlama uygulanmaz.

## Kurları Eşitleme

**Kurları eşitle** düğmesi güncel kurları anında çeker ve tabloya yazar. Senkronizasyon çevrimdışı çalışmaz — sunucunuzun dışarıya HTTP isteği yapabilmesi gerekir.

Kurlar sırayla şu kaynaklardan gelir:

1. **ExchangeRate-API** (birincil) — `api.exchangerate-api.com`
2. **Avrupa Merkez Bankası** (yedek) — `www.ecb.europa.eu` adresindeki günlük referans kur akışı

İkisi de ücretsizdir ve API anahtarı istemez. Eklenti sırayla dener ve ilk yanıt
vereni kullanır; ikisi de yanıt vermezse mevcut kurlar yerinde kalır. Çekilen
kurlar 1 gün önbelleklenir, ama bu önbellek yalnızca alıcıya gösterilen fiyat
ekranını besler. **Kurları eşitle** — ister düğmeye tıklayın, ister
`wp mhmcs rates-sync` çalıştırın, ister zamanlanmış görev tetiklensin — her
durumda önbelleği atlar ve doğrudan API'ye gider.

*2.5.0'dan beri.* Temel para biriminiz USD değilse eklenti ExchangeRate-API'ye USD tablosu için ikinci bir istek gönderir ve küçük kurları bu tabloyla daha kesin hesaplar. Bu istek başarısız olursa kurlar kaynağın verdiği hâliyle kullanılır.

*2.1.0'da değişti.* Zincirde önceden iki yedek vardı — önce Currency API, sonra
Frankfurter — artık tek yedek var. Kapsam değişmedi: ECB akışı zaten eski
zincirin son durağıydı, yaklaşık otuz para birimi; kaldırılan yalnızca aradaki
duraktır. Sunucunuz dışarıya çıkan istekleri bir izin listesiyle sınırlıyorsa
`www.ecb.europa.eu` adresine izin verin.

Sunucu terminaline erişiminiz varsa kurları `wp mhmcs rates-sync` ile senkronize edebilir veya `wp mhmcs cache-flush` ile önbelleği elle temizleyebilirsiniz — bkz. [WP-CLI Komutları](/docs/wp-cli).
