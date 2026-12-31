---
sidebar_position: 12
title: "Dokumentacja REST API"
---

# Dokumentacja REST API

**Przestrzeń nazw:** `mhmcs/v1` · **Bazowy URL:** `/wp-json/mhmcs/v1/`

Większość witryn nigdy nie wywołuje tych punktów końcowych bezpośrednio — przełącznik walut, widżet produktu i tryb zgodności z pamięcią podręczną korzystają z nich automatycznie. Opisujemy je tutaj z myślą o osobach, które tworzą integrację lub diagnozują konfigurację pamięci podręcznej.

## Publiczne punkty końcowe

### GET `/rates` — usunięty

*Usunięty w wersji 2.1.0.* Publiczny, nieuwierzytelniony punkt końcowy `/mhmcs/v1/rates` został usunięty i nie ma zamiennika — powielał informacje, które strona już pokazuje w cenach. Nie dotyczy to uwierzytelnionych tras `/rates/sync` i `/rates/preview` używanych przez ekran ustawień.

### POST `/convert`

*Od wersji 1.1.0.* Ten punkt końcowy przeglądarka wywołuje automatycznie, gdy włączony jest [tryb zgodności z pamięcią podręczną](/docs/advanced-settings) — pobiera prawdziwe ceny produktów oznaczonych na stronie, która poza tym jest zapisana w pamięci podręcznej w walucie bazowej. Wyślij `product_ids` (do 50 na żądanie; serwer egzekwuje ten limit niezależnie od tego, co wyślesz) oraz opcjonalnie `currency`; pomiń go, aby serwer sam [wykrył](/docs/currency-detection) walutę odwiedzającego. Odpowiedź zwraca informację, która waluta została użyta, oraz HTML z ceną dla każdego identyfikatora:

```json
{
    "currency": "EUR",
    "detected": false,
    "prices": { "101": "<span class=\"woocommerce-Price-amount amount\">€13,68</span>" }
}
```

`detected` ma wartość `true` tylko wtedy, gdy walutę ustalił sam serwer (geolokalizacja się powiodła, a w żądaniu nie wysłano `currency`) — dla jawnie podanego `currency` ma wartość `false`, podobnie jak wtedy, gdy wykrywanie nic nie dało. Ma to znaczenie, ponieważ od tej wartości zależy zapis ciasteczka przez przeglądarkę: `price-converter.js` zapisuje ciasteczko tylko wtedy, gdy `detected: true`, więc nieudane wykrywanie nie przypina odwiedzającego na stałe do waluty bazowej, a geolokalizacja zostanie ponowiona na następnej stronie, którą odwiedzi.

Punkt końcowy jest celowo nieuwierzytelniony — obsługiwane przez niego strony czytają niezalogowani odwiedzający, którzy nie mają nonce do wysłania — ale ma ściśle ograniczony zakres: zwraca wyłącznie i tak publiczny HTML produktów, niczego nie zapisuje po stronie serwera i ma limit **120 żądań na minutę** na adres, który możesz zmienić filtrem `mhmcs_convert_rate_limit`. Przekroczenie limitu zwraca `429` z nagłówkiem `Retry-After`. Pełne wyjaśnienie, dlaczego działa to w ten sposób, znajdziesz w pytaniu [„Czy istnieje limit częstotliwości wywoływania punktu końcowego konwersji?”](/docs/faq) w naszym FAQ.

## Administracyjne punkty końcowe

> Wszystkie wymagają uprawnienia `manage_woocommerce`. Sam ekran ustawień jest klientem tych samych tras.

| Metoda | Punkt końcowy | Działanie |
|---|---|---|
| GET | `/settings` | Pobiera ustawienia wtyczki |
| POST | `/settings` | Zapisuje ustawienia wtyczki |
| GET | `/currencies` | Pobiera walutę bazową i skonfigurowane waluty |
| POST | `/currencies` | Zapisuje waluty |
| POST | `/currencies/confirm-rate` | Oznacza jeden zapisany ręczny kurs jako poprawny dla bieżącej waluty bazowej *(2.4.1)* |
| POST | `/rates/sync` | Pobiera i aktualizuje kursy ze źródła |
| GET | `/rates/preview` | Surowy i efektywny kurs dla każdej waluty |
| POST | `/rates/preview` | To samo dla przesłanej (niezapisanej) konfiguracji — niczego nie zapisuje |
| POST | `/cache-notice/snooze-anomaly` | Odkłada powiadomienie administratora o anomalii pamięci podręcznej *(2.1.0)* |
| POST | `/cache-notice/snooze-fragments` | Odkłada powiadomienie administratora o fragmentach pamięci podręcznej *(2.1.0)* |

## Waluta w API produktów WooCommerce

Dodaj parametr `currency` do własnych punktów końcowych produktów WooCommerce, aby otrzymać przeliczone ceny:

```bash
curl https://yourstore.com/wp-json/wc/v3/products?currency=EUR
```

`price`, `regular_price` i `sale_price` są zwracane po przeliczeniu, a dodatkowo pojawia się pole `currency_code`. Jeśli pominiesz parametr lub podasz walutę, której twój sklep nie oferuje, odpowiedź zostanie przypięta do waluty bazowej — dzięki temu wynik zależy wyłącznie od żądania, nigdy od ciasteczek wywołującego.

Pełne FAQ znajdziesz na stronie [FAQ](/docs/faq); pełną listę znanych ograniczeń
znajdziesz na stronie [Znane ograniczenia](/docs/known-limits).
