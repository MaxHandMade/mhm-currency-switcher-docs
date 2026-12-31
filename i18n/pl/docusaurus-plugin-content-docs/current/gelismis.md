---
sidebar_position: 5
title: "Ustawienia zaawansowane"
slug: /advanced-settings
---

# Ustawienia zaawansowane

**WooCommerce > MHM Currency > Zaawansowane**

Ta karta zawiera cztery ustawienia.

## Wykrywanie na podstawie geolokalizacji

| Ustawienie | Działanie |
|---|---|
| **Włącz wykrywanie waluty na podstawie geolokalizacji** | Wykrywa kraj odwiedzającego i wyświetla odpowiadającą mu walutę |

Wykrywanie kraju korzysta kolejno z dwóch źródeł i **żadne z nich nie wysyła poza twój serwer żadnych informacji o odwiedzającym** (kursy wymiany to osobna kwestia — zobacz niżej sekcję Automatyczna aktualizacja kursów):

1. **CloudFlare (źródło podstawowe)** — jeśli twoja witryna działa za CloudFlare, kod kraju jest odczytywany z nagłówka `CF-IPCountry`. Nie wymaga to żadnej konfiguracji i działa szybko. Kody nieznanego kraju i węzłów wyjściowych sieci Tor są ignorowane.
2. **Lokalna baza danych MaxMind (źródło zapasowe)** — jeśli nie ma nagłówka CloudFlare, odpytywany jest plik bazy danych MaxMind GeoIP używany przez WooCommerce, **przechowywany na twoim własnym serwerze**. Wymaga to darmowego klucza licencyjnego wprowadzonego w **WooCommerce > Ustawienia > Integracja > MaxMind Geolocation**.

**Jeśli żadne z nich nie jest dostępne:** wykrywanie niczego nie znajduje, a odwiedzający widzi walutę bazową, dopóki sam nie wybierze waluty. Żaden podmiot zewnętrzny nie jest odpytywany. Karta Zaawansowane informuje o tym bezpośrednio pod ustawieniem, niezależnie od tego, czy jest ono włączone, czy wyłączone.

> **Zmiana w wersji 2.2.0.** Wcześniejsze wersje wywoływały funkcję WooCommerce `geolocate_ip()` z domyślnymi argumentami. W sklepie bez bazy danych MaxMind powodowało to wysyłanie adresu IP każdego nowego odwiedzającego do zdalnej usługi geolokalizacji. Wersja 2.2.0 likwiduje ten mechanizm zapasowy. Jeśli geolokalizacja działała u ciebie bez CloudFlare i bez bazy danych MaxMind, teraz niczego nie znajdzie — dodaj darmowy klucz licencyjny MaxMind, aby ją przywrócić. WooCommerce pobiera plik bazy danych z MaxMind i odświeża go zgodnie z harmonogramem; to żądanie zawiera twój klucz licencyjny, nigdy adres odwiedzającego, a każde późniejsze wyszukiwanie odbywa się na twoim własnym serwerze.

**Konfiguracja bazy danych MaxMind (bezpłatna):**

1. Utwórz konto MaxMind i dokończ rejestrację w **GeoLite2**.
2. Wygeneruj klucz licencyjny w sekcji **Manage License Keys**.
3. Wklej klucz w **WooCommerce > Ustawienia > Integracja > MaxMind Geolocation** i zapisz.
4. WooCommerce pobiera bazę danych do folderu `woocommerce_uploads/` w katalogu przesłanych plików (uploads) twojej witryny — w standardowej pojedynczej witrynie jest to `wp-content/uploads/woocommerce_uploads/`; w podwitrynie sieci multisite lub gdy lokalizacja przesyłanych plików została zmieniona, jest to katalog przesłanych plików danej witryny. Nazwa pliku celowo zaczyna się od nieprzewidywalnego prefiksu, aby nie dało się odgadnąć jego adresu z zewnątrz — nie szukaj go w katalogu głównym katalogu przesłanych plików.

**Jak to działa:**

1. Wykrywanie uruchamia się tylko wtedy, gdy odwiedzający nie ma jeszcze ciasteczka waluty.
2. Kod kraju jest przypisywany do waluty.
3. Jeśli ta waluta nie jest **włączona** w twoim sklepie, wykrywanie uznaje się za nieudane i używana jest waluta bazowa.
4. Po udanym wykryciu zapisywane jest ciasteczko, dzięki czemu wykrywanie nie uruchamia się ponownie na kolejnych stronach.
5. Jeśli odwiedzający wybierze inną walutę w przełączniku walut, ten wybór zostaje zapisany w ciasteczku i od tej pory ma pierwszeństwo przed geolokalizacją.

## Automatyczna aktualizacja kursów

Kursy mogą być aktualizowane automatycznie za pomocą systemu zaplanowanych zadań WordPressa (WP-Cron).

| Opcja | Efekt |
|---|---|
| **Tylko ręcznie** | Brak automatycznych aktualizacji; zaplanowane zadanie zostaje usunięte |
| **Co godzinę** | Aktualizacja raz na godzinę |
| **Dwa razy dziennie** | Aktualizacja dwa razy dziennie |
| **Codziennie** | Aktualizacja raz dziennie |

Zmiana częstotliwości usuwa istniejące zaplanowane zadanie i planuje je ponownie. Dezaktywacja wtyczki całkowicie usuwa zadanie.

WP-Cron nie jest prawdziwym systemowym cronem — uruchamia się tylko przy przychodzącym ruchu. W witrynie o małym ruchu skieruj crontab serwera na `wp-cron.php`, aby aktualizacje odbywały się zgodnie z harmonogramem.

Źródła kursów nie wymagają klucza API, dlatego na tej karcie nie ma wyboru dostawcy ani pola na klucz.

## Tryb zgodności z pamięcią podręczną

*Od wersji 1.1.0.*

Pamięć podręczna stron przechowuje kod HTML wygenerowany przez serwer dla tego, kto poprosił o stronę jako pierwszy. Gdy ceny są przeliczane na serwerze, oznacza to, że każdy kolejny odwiedzający otrzymuje stronę w walucie pierwszego odwiedzającego.

**Tryb zgodności z pamięcią podręczną**, domyślnie włączony, zapobiega temu: dla niezalogowanych odwiedzających każda strona front-endu z wyjątkiem stron koszyka, zamówienia i konta — łącznie ze stronami sklepu, kategorii i produktów — jest zawsze renderowana w **walucie bazowej**, dzięki czemu ta sama strona z pamięci podręcznej jest poprawna dla wszystkich. Następnie, po załadowaniu strony, przeglądarka przelicza wyświetlane ceny za pomocą żądania do tej wtyczki. Jeśli motyw lub wtyczka definiuje stałą koszyka WooCommerce na każdej stronie, przestaje to działać — wtyczka ostrzega cię o tym w panelu administracyjnym; zobacz [FAQ](/docs/faq).

Ten podział jest celowy: w przeglądarce przeliczane są tylko *wyświetlane* ceny. Koszyk, zamówienie, sumy zamówień, e-maile z zamówieniami i REST API WooCommerce są zawsze obliczane na serwerze, w walucie faktycznie wybranej przez klienta — dzięki temu pobieranej kwoty nie da się zmienić z poziomu przeglądarki.

| Ustawienie | Działanie |
|---|---|
| **Zapisuj strony w pamięci podręcznej w walucie bazowej** | Wyłączenie tej opcji przywraca przeliczanie cen na serwerze, tak jak przed wersją 1.1.0 — co źle współpracuje z wtyczką do zapisywania stron w pamięci podręcznej. Koszyk, zamówienie i sumy zamówień są w obu przypadkach zawsze przeliczane na serwerze. |

Wyłączenie trybu nie przywraca dokładnie zachowania z wersji 1.0.0 — poprawki dotyczące panelu administracyjnego, REST API i zaplanowanych zadań pozostają aktywne w obu trybach.

## Co się dzieje po usunięciu wtyczki

*Od wersji 1.3.0.*

| Ustawienie | Działanie |
|---|---|
| **Usuń wszystkie dane po usunięciu wtyczki** | Domyślnie wyłączone. Gdy pozostaje wyłączone, twoje ustawienia oraz waluta i kurs wymiany zapisane przy każdym zamówieniu pozostają nienaruszone po usunięciu wtyczki. |

Te zapisy przy poszczególnych zamówieniach są jedyną podstawą historii sprzedaży wielowalutowej i nie można ich
odtworzyć później, dlatego to destrukcyjna opcja jest tą, którą musisz wybrać
świadomie, a nie tą, która obowiązuje domyślnie. Dezaktywacja wtyczki nigdy niczego nie usuwa;
robi to tylko jej skasowanie, i to wyłącznie przy włączonym tym przełączniku.

W sieci multisite przełącznik czyści dane witryny, z której usunięto wtyczkę.

Pełne FAQ znajduje się na stronie [FAQ](/docs/faq); pełna lista znanych ograniczeń jest
na stronie [Znane ograniczenia](/docs/known-limits).
