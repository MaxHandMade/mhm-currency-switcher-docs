---
sidebar_position: 3
title: "Zarządzanie walutami"
slug: /managing-currencies
---

# Zarządzanie walutami

**WooCommerce > MHM Currency > Zarządzaj walutami**

Tutaj konfigurujesz, jakie waluty oferuje twój sklep.

## Tabela walut

| Kolumna | Do czego służy |
|---|---|
| **Włączono** | Włącza lub wyłącza walutę. Wyłączone waluty nie pojawiają się w przełączniku walut. |
| **Kod** | Kod ISO 4217, flaga i pełna nazwa waluty. |
| **Kurs** | Typ kursu (Automatycznie / Ręczny) i wartość kursu. |
| **Narzut** | Dodatkowy narzut doliczany do kursu (Brak / Procentowy / Stały). |
| **Zaokrąglanie** | Reguła zaokrąglania stosowana do przeliczonej kwoty. |
| **Kolejność** | Strzałki w górę/w dół do zmiany kolejności na liście rozwijanej przełącznika walut. |
| **Działania** | Usuwa walutę z listy. |

Waluta bazowa **nie** jest tu osobnym wierszem — jej nazwa widnieje nad tabelą, a sama waluta pochodzi z
**WooCommerce > Ustawienia > Ogólne**. W witrynie sklepu jest pierwszą pozycją przełącznika walut.

## Co zobaczy klient

*Od wersji 1.3.0.*

Pod każdym wierszem znajduje się linia podglądu: `Klient widzi: 100.00 <base> → …`. Jest ona obliczana na
serwerze przez własny mechanizm formatowania cen sklepu, a nie szacowana w przeglądarce, więc stosuje ten sam
kurs, narzut, zaokrąglanie i format liczb, jakie zastosuje witryna sklepu — **łącznie ze zmianami, których
jeszcze nie zapisano**. Wiersz, którego kurs nie pozwala wyliczyć ceny, zamiast tego pokazuje myślnik.

## Format liczb dla każdej waluty

*Od wersji 1.3.0.*

**Edytuj format** w wierszu otwiera pięć pól dotyczących wyłącznie tej waluty:

| Pole | Do czego służy |
|---|---|
| **Symbol** | Symbol wyświetlany przy kwocie |
| **Pozycja** | Do lewej, do prawej, do lewej ze spacją lub do prawej ze spacją |
| **Miejsca dziesiętne** | Liczba miejsc dziesiętnych, od 0 do 4 |
| **Separator dziesiętny** | Jeden znak |
| **Separator tysięcy** | Jeden znak |

WooCommerce przechowuje dokładnie jeden zestaw tych ustawień dla całego sklepu, ponieważ zakłada, że sklep ma
jedną walutę. Te wartości są ustawiane osobno dla każdej waluty i dotyczą tylko jej.

Wpisy są poprawiane, a nie przyjmowane bez słowa — separator dłuższy niż jeden znak,
liczba miejsc dziesiętnych spoza zakresu 0–4 albo separator tysięcy identyczny z separatorem dziesiętnym. Gdy nastąpi
poprawka, ekran informuje o niej, zamiast zmieniać twoje dane bez ostrzeżenia.

## Czy kurs jest aktualny?

*Od wersji 1.3.0.*

Każdy wiersz ma linię stanu, a nagłówek karty zawiera plakietkę z podsumowaniem:

| Linia | Znaczenie |
|---|---|
| **wpisano ręcznie** | Kurs to wartość typu **Ręczny**; nie pochodzi z synchronizacji |
| **Brak kursu — ta waluta nie jest wyświetlana w sklepie** | Kurs wynosi 0 lub go brakuje, więc witryna sklepu pomija tę walutę |
| **kurs zapisany, brak zarejestrowanej synchronizacji** | Kurs istnieje, ale dla tego wiersza nie ma znacznika czasu synchronizacji |
| **zaktualizowano N temu** | Tę wartość ustaliła synchronizacja, N temu |

„Nie zarejestrowano jeszcze synchronizacji” oznacza dokładnie to — brak zapisu. Nie twierdzi, że synchronizacja nigdy się nie odbyła,
co jest uczciwą interpretacją w sklepie aktualizowanym z wersji, która nie zapisywała znacznika czasu.

## Gdy zmienia się waluta bazowa sklepu {/* #base-currency-change */}

*Od wersji 2.4.1.*

Każdy kurs należy do waluty bazowej, względem której został wpisany lub zsynchronizowany. Jeśli zmienisz walutę bazową w **WooCommerce > Ustawienia > Ogólne**, dotychczasowe kursy dawałyby błędne ceny. Dlatego wtyczka ukrywa każdą walutę, której kurs nadal opiera się na starej walucie bazowej: przełącznik walut jej nie wyświetla, a odwiedzający widzą ceny w nowej walucie bazowej. Istniejące zamówienia nie są tym objęte.

Dopóki coś oczekuje, na ekranach administracyjnych pojawia się powiadomienie, a karta **Zarządzaj walutami** wymienia ukryte waluty. Aby je przywrócić:

- Kursy typu **Automatycznie**: jedna synchronizacja uruchamia się sama wkrótce po zmianie. Aby nie czekać, kliknij **Synchronizuj kursy teraz**. Jeśli źródło nie zwróci kursu dla danej waluty, jej wiersz oferuje przycisk **Spróbuj ponownie**; możesz też ustawić ją na **Ręczny** i samodzielnie wpisać kurs.
- Kursy typu **Ręczny**: synchronizacja ich nie zmienia. Wpisz nowy kurs i zapisz albo, jeśli liczba jest już poprawna dla nowej waluty bazowej, kliknij **Ten kurs jest prawidłowy dla …** w tym wierszu.

Powiadomienia nie można zamknąć. Znika, gdy żadna włączona waluta już nie oczekuje.

## Dodawanie waluty

1. Kliknij **+ Nowa waluta**.
2. Wybierz walutę z listy rozwijanej (waluta bazowa i waluty już dodane są pominięte).
3. Kliknij **Dodaj**.
4. Ustaw jej kurs, narzut i zaokrąglanie.
5. Kliknij **Zapisz zmiany**.

Nowo dodana waluta ma na początku: stan włączony, typ kursu **Automatycznie**, narzut **Brak**, zaokrąglanie **Brak**.

## Typy kursów

- **Automatycznie** — pole kursu jest tylko do odczytu; jego wartość pochodzi z synchronizacji.
- **Ręczny** — kurs wpisujesz samodzielnie, z dokładnością do 6 miejsc dziesiętnych.

Synchronizacja aktualizuje tylko kursy typu **Automatycznie**. Kurs **Ręczny** zachowuje wpisaną wartość, dopóki sam jej nie zmienisz.

## Narzuty

Trzy sposoby dodania narzutu do kursu wymiany:

| Typ | Efekt | Przykład (kurs 0.92) |
|---|---|---|
| **Brak** | Bez narzutu | Efektywny kurs 0.92 |
| **Procentowy** | Kurs zostaje zwiększony o procent | 2.5% → 0.92 × 1.025 = 0.943 |
| **Stały** | Do kursu dodawana jest stała kwota | 0.03 → 0.92 + 0.03 = 0.95 |

Narzut typu **Stały** jest dodawany do kursu, nie do ceny, więc ta sama liczba znaczy więcej, gdy kurs jest mały: 1 przy kursie 0.0193 sprawia, że ceny są około 53 razy wyższe. *Od wersji 2.5.0* wiersz pokazuje sumę pod stałym narzutem większym od zera oraz ostrzeżenie, gdy ceny stają się co najmniej półtora raza wyższe.

## Zaokrąglanie

Zaokrąglanie odbywa się **po** zastosowaniu kursu i narzutu i nie ogranicza się do cen produktów — od wersji 1.1.0 w ten sam sposób zaokrągla również koszty wysyłki, opłaty i rabaty z kuponów.

| Typ | Efekt |
|---|---|
| **Brak** | Bez zaokrąglania |
| **Do najbliższej wartości** | Zaokrągla do najbliższej wielokrotności kroku |
| **Zaokrąglaj w górę** | Zaokrągla w górę do następnej wielokrotności kroku |
| **Zaokrąglaj w dół** | Zaokrągla w dół do poprzedniej wielokrotności kroku |

Wybranie dowolnej opcji innej niż **Brak** otwiera dwa dodatkowe pola:

- **Krok** — do czego zaokrąglać (np. `1`, `5`, `0.5`)
- **Odejmij** — kwota odejmowana po zaokrągleniu, przydatna przy cenach psychologicznych

**Przykład:** przeliczona cena 47.30, Zaokrąglaj w górę, krok 1, odejmij 0.01 → **47.99**.

Krok `0` wyłącza zaokrąglanie.

## Synchronizacja kursów

**Synchronizuj kursy** natychmiast pobiera aktualne kursy i zapisuje je w tabeli. Wymaga to wychodzącego dostępu HTTP z twojego serwera — nie działa offline.

Kursy pochodzą, w tej kolejności, z:

1. **ExchangeRate-API** (główne źródło) — `api.exchangerate-api.com`
2. **Europejski Bank Centralny** (źródło zapasowe) — codzienny kanał kursów referencyjnych pod adresem `www.ecb.europa.eu`

Oba są bezpłatne i nie wymagają klucza API. Wtyczka próbuje ich po kolei i zatrzymuje się
na pierwszym, który odpowie; jeśli żaden nie odpowie, twoje dotychczasowe kursy pozostają bez zmian.
Pobrane kursy są przechowywane w pamięci podręcznej przez 1 dzień i to z niej korzysta
wyświetlanie cen kupującym. **Synchronizuj kursy** — niezależnie od tego, czy klikniesz przycisk, uruchomisz
`wp mhmcs rates-sync`, czy pozwolisz działać zaplanowanemu zadaniu — zawsze pomija pamięć podręczną
i odwołuje się bezpośrednio do API.

*Od wersji 2.5.0.* Gdy walutą bazową nie jest USD, wtyczka wysyła do ExchangeRate-API drugie żądanie, o tabelę dla USD, i na jej podstawie dokładniej wylicza małe kursy. Jeśli to żądanie się nie powiedzie, kursy są używane w postaci podanej przez źródło.

*Zmieniono w wersji 2.1.0.* Łańcuch miał wcześniej dwa źródła zapasowe, Currency API, a następnie
Frankfurter, a teraz ma jedno. Zakres obsługiwanych walut się nie zmienił — kanał EBC był już
ostatnim etapem starego łańcucha, obejmującym mniej więcej trzydzieści walut — zniknął tylko
etap pośredni. Jeśli twój sklep ogranicza żądania wychodzące do listy dozwolonych adresów,
zezwól na `www.ecb.europa.eu`.

Jeśli masz dostęp do serwera, możesz zamiast tego synchronizować kursy lub czyścić pamięć podręczną z wiersza poleceń — zobacz [Polecenia WP-CLI](/docs/wp-cli).

Pełne FAQ znajdziesz na stronie [FAQ](/docs/faq); pełna lista znanych ograniczeń jest
na stronie [Znane ograniczenia](/docs/known-limits).
