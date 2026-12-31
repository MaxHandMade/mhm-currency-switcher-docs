---
slug: currency-switcher-v2.1.0-release
title: "Currency Switcher 2.1.0 — w katalogu WordPress.org, z jednym prefiksem wszędzie"
authors: [maxhandmade]
tags: [release, currency-switcher, css, rest-api]
date: 2026-08-30T15:27
---

MHM Currency Switcher jest teraz dostępny w katalogu WordPress.org, a 2.1.0 to wersja, z którą tam trafił — od tej pory WordPress proponuje jego aktualizacje tak jak w przypadku każdej innej wtyczki. To wydanie kończy też porządkowanie nazw, które zmienia trzy rzeczy, na których może polegać własny kod, więc jeśli napisałeś CSS, JavaScript lub PHP współpracujący z wtyczką, przeczytaj pierwszą sekcję przed aktualizacją.

{/* truncate */}

## Przed aktualizacją: trzy rzeczy zmieniły nazwę lub postać

**Klasy CSS.** Każda klasa używana przez przełącznik zmieniła prefiks z `mhm-cs-` na `mhmcs-`: `.mhm-cs-switcher` to teraz `.mhmcs-switcher`, `.mhm-cs-dropdown` to teraz `.mhmcs-dropdown` i tak dalej dla każdej klasy. Dla starych nazw nie zachowano aliasów, więc własny CSS lub JavaScript oparty na nich przestanie działać po aktualizacji. Pełna lista znajduje się na stronie [Klasy CSS](/docs/css).

**Zapasowe źródło kursów wymiany.** Gdy główne źródło kursów jest niedostępne, wtyczka wysyła teraz jedno żądanie do dziennego kanału kursów referencyjnych Europejskiego Banku Centralnego. Dwuetapowy łańcuch dodany w wersji 2.0.0 — najpierw Currency API, potem Frankfurter — został usunięty. Zakres obsługiwanych walut się nie zmienia, to około trzydziestu walut, ponieważ EBC był już ostatnim krokiem starego łańcucha. Jeśli twój kod filtruje adres zapasowego źródła, argument `$source` filtra `mhmcs_fallback_rates_url` ma teraz zawsze wartość `ecb`. Zobacz [Zarządzanie walutami](/docs/managing-currencies).

**Publiczny endpoint kursów.** Usunięto nieuwierzytelnioną trasę REST `GET /mhmcs/v1/rates`; powielała ona to, co strona i tak pokazuje w cenach. Uwierzytelnione trasy używane przez ekran ustawień pozostają bez zmian. Zobacz [Dokumentację REST API](/docs/rest-api).

## Mniej natrętne powiadomienia, we właściwym miejscu

- Dwa ostrzeżenia o zgodności z pamięcią podręczną można odłożyć na później. Odłożenie ukrywa ostrzeżenie tylko dla problemu wykrytego w danym momencie: jeśli później pojawi się nowy, inny problem z pamięcią podręczną, ostrzeżenie wróci, zamiast milczeć na zawsze. *Później: w wersji 2.2.1 odłożenie obowiązuje do momentu, aż ostrzeżenie przestanie dotyczyć problemu — zobacz [informacje o wersji 2.2.1](/blog/currency-switcher-v2.2.1-release).*
- Powiadomienie o braku WooCommerce i dwa ostrzeżenia dotyczące pamięci podręcznej pojawiają się teraz tylko na ekranach, do których należą, a nie na każdym ekranie panelu administracyjnego, i tylko osobom, które mogą na nie zareagować: użytkownikom mogącym włączać wtyczki w przypadku pierwszego oraz użytkownikom mogącym zarządzać WooCommerce w przypadku dwóch pozostałych.

## Także w tym wydaniu

- Usunięto migrację ustawień dla instalacji, które nigdy nie zostały zaktualizowane powyżej wydania z 2026-03, wraz z odpowiadającymi jej gałęziami obsługi starych opcji w procedurze odinstalowania. Nie ma to wpływu na żadną wersję wydaną od 1.0.0 (2026-07).
- Ostatnie nazwy `mhm-cs-`, `mhm_cs_` i `mhm_currency_switcher_` pozostałe we wtyczce otrzymały prefiks `mhmcs`.
- Pakiet wydania nie zawiera już skompilowanych plików tłumaczeń. *Później: wersja 2.2.1 przywraca do wtyczki tłumaczenie tureckie — zobacz [informacje o wersji 2.2.1](/blog/currency-switcher-v2.2.1-release).*

[2.1.0 w serwisie GitHub](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.1.0)
