---
sidebar_position: 4
title: "Opcje wyświetlania"
slug: /display-options
---

# Opcje wyświetlania

**WooCommerce > MHM Currency > Opcje wyświetlania**

## Wygląd przełącznika

| Ustawienie | Działanie | Domyślnie |
|---|---|---|
| **Pokaż ikonkę flagi** | Wyświetla flagę kraju obok waluty | Włączone |
| **Pokaż nazwę waluty** | Wyświetla pełną nazwę (np. „US Dollar”) | **Wyłączone** |
| **Pokaż symbol waluty** | Wyświetla symbol (np. „$”, „€”) | Włączone |
| **Pokaż kod waluty** | Wyświetla kod ISO (np. „USD”, „EUR”) | Włączone |

Etykieta składa się z tych elementów, które są włączone, w kolejności: symbol → kod → nazwa. Wyłączenie wszystkich czterech nie powoduje, że etykieta będzie pusta — jako rozwiązanie zastępcze wyświetlany jest kod waluty.

## Rozmiar przełącznika

| Rozmiar | Rozmiar czcionki |
|---|---|
| Mały | 12px |
| Średni (domyślny) | 14px |
| Duży | 16px |

## Obsługa z klawiatury

Z przełącznika walut możesz korzystać bez myszy. Przejdź do niego klawiszem Tab, a następnie naciśnij **Enter**, **Spację**, **↓** lub **↑**, aby otworzyć listę na bieżącej walucie. Klawisze **↑ ↓ Home End** służą do poruszania się po liście, **Enter** lub **Spacja** wybiera walutę, a **Escape** zamyka listę bez wprowadzania zmian. Fokus klawiatury jest wyróżniony obramowaniem, także wtedy, gdy przełącznik znajduje się w menu nawigacyjnym.

## Widżet cen produktu

Pasek pod główną ceną na stronach produktów, pokazujący cenę przeliczoną jednocześnie na kilka walut.

| Ustawienie | Działanie |
|---|---|
| **Włącz widżet cen produktu** | Włącza lub wyłącza widżet |
| **Wyświetlane waluty** | Wybierz maksymalnie 5 walut |
| **Pokaż flagi w widżecie** | Wyświetla flagę obok każdej ceny |

Po włączeniu widżet pojawia się automatycznie w podsumowaniu ceny produktu — nie musisz dodawać do tego shortcode'u. Pozostaje ukryty, jeśli nie wybrano żadnej waluty. Jest też ukryty zawsze wtedy, gdy ukryta jest cena samego produktu: jeśli motyw lub wtyczka ukrywa ceny (tryb katalogu lub tryb konserwacji, „zaloguj się, aby zobaczyć ceny”), przeliczone ceny również znikają. Wtyczka, która jedynie coś dodaje do ceny, na przykład przyrostek „zawiera VAT”, nie ukrywa widżetu.

**Przykład:**

```
Product price: $500.00

€459.20 | £395.10 | ¥75,300
```

Podgląd na dole karty odzwierciedla bieżące ustawienia; jest to uproszczona reprezentacja, a rzeczywisty wygląd zależy od motywu.

## Przełączanie bez przeładowania strony

Gdy tryb zgodności z pamięcią podręczną jest włączony (domyślnie — zobacz [Ustawienia zaawansowane](/docs/advanced-settings)), a odwiedzający wybierze inną walutę na dowolnej stronie innej niż koszyk, zamówienie lub konto, strona nie jest przeładowywana: wtyczka zapisuje ciasteczko, przelicza widoczne ceny na miejscu i odświeża mini-koszyk. Na stronie koszyka, zamówienia lub konta, na stronie, na której motyw lub wtyczka definiuje stałą koszyka WooCommerce (zobacz [FAQ](/docs/faq)), w przypadku zalogowanego odwiedzającego lub przy wyłączonym trybie zgodności z pamięcią podręczną strona przeładowuje się jak dotychczas.

Pełne FAQ znajdziesz na stronie [FAQ](/docs/faq); pełna lista znanych ograniczeń jest
na stronie [Znane ograniczenia](/docs/known-limits).
