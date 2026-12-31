---
sidebar_position: 10
title: "Przeliczanie walut"
slug: /currency-conversion
---

# Przeliczanie walut

## Wzór

```
Converted price = Base price × Effective rate   → rounding (if set)
```

Efektywny kurs uwzględnia rodzaj narzutu ustawiony dla danej waluty:

| Rodzaj narzutu | Wzór |
|---|---|
| Brak | Efektywny kurs = Kurs bazowy |
| Procentowy | Efektywny kurs = Kurs bazowy × (1 + Narzut / 100) |
| Stały | Efektywny kurs = Kurs bazowy + Stały narzut |

**Przykład** — waluta bazowa TRY, cena produktu 500:

| Waluta | Kurs bazowy | Narzut | Efektywny kurs | Przeliczona cena |
|---|---|---|---|---|
| EUR | 0.0267 | 2,5% | 0.0274 | 13,68 € |
| USD | 0.0293 | Brak | 0.0293 | 14,65 $ |
| GBP | 0.0230 | 0.002 stały | 0.0250 | 12,50 £ |

Jeśli kurs waluty wynosi 0 lub waluty nie można znaleźć, cena pozostaje nieprzeliczona, zamiast być wyświetlana jako zero.

Zaokrąglanie (do najbliższej / w górę / w dół, z określonym krokiem i opcjonalną kwotą do odjęcia — zobacz [Zarządzanie walutami](/docs/managing-currencies)) jest wykonywane **po** zastosowaniu kursu i narzutu. Nie dotyczy ono wyłącznie cen produktów — od wersji 1.1.0 obejmuje również koszty wysyłki i opłaty w koszyku, a także kupony o stałej kwocie.

## Co jest przeliczane

| Pole | Zachowanie |
|---|---|
| Cena produktu (regularna i promocyjna) | Przeliczana, zaokrąglana |
| Ceny wariantów i zakresy cen | Przeliczane, zaokrąglane |
| Sumy koszyka i zamówienia | Obliczane z już przeliczonych pozycji |
| Opłaty w koszyku | Przeliczane, zaokrąglane |
| Koszt wysyłki | Przeliczany, zaokrąglany |
| Podatek od wysyłki | Przeliczany, **niezaokrąglany** — idzie w parze z kosztem wysyłki |
| Kupony o stałej kwocie | Przeliczane, zaokrąglane |
| Minimalna/maksymalna kwota wydatków dla kuponu | Przeliczana, **niezaokrąglana** |

Kupony procentowe pozostają bez zmian — rabat 10% wynosi 10% niezależnie od waluty.

Dwa wiersze oznaczone jako „niezaokrąglane” są celowe, a nie przeoczeniem: ani pozycja podatku od wysyłki, ani próg wydatków dla kuponu nie jest kwotą, którą klient płaci bezpośrednio, więc zaokrąglenie którejkolwiek z nich zmieniałoby regułę (obliczenie podatku, próg ustalony przez sprzedawcę), zamiast porządkować cenę na ekranie.

## Zamówienia

Waluta, kurs i waluta bazowa obowiązujące w momencie realizacji zamówienia są zapisywane w zamówieniu. Ekrany zamówień w panelu administracyjnym i e-maile dotyczące zamówień zawsze pokazują kwotę, którą klient faktycznie zapłacił, w walucie, w której zapłacił — a zamówienia złożone przed instalacją wtyczki lub przed daną zmianą cen nigdy nie są zmieniane wstecz.
