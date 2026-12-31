---
slug: currency-switcher-v2.2.1-release
title: "Currency Switcher 2.2.1 — turecki w samej wtyczce i ostrzeżenia o pamięci podręcznej, które nie znikają"
authors: [maxhandmade]
tags: [release, currency-switcher, translation, cache]
date: 2026-09-18T20:07
---

 Wersja 2.2.1 naprawia dwa widoczne problemy. Na witrynie w języku tureckim wtyczka wyświetlała się po angielsku, a dwa ostrzeżenia o zgodności z pamięcią podręczną ciągle znikały i wracały. Oba problemy zostały naprawione i po aktualizacji nie musisz nic robić.

{/* truncate */}

## Tłumaczenie tureckie jest dostarczane razem z wtyczką

Po instalacji z WordPress.org wtyczka wyświetlała się po angielsku na witrynie w języku tureckim: w paczce wydania zabrakło skompilowanych plików tłumaczeń, a nie istniał pakiet językowy z WordPress.org, który mógłby je zastąpić. Pliki wróciły do paczki. W WordPressie 6.8 i nowszym cała wtyczka jest po turecku. W wersjach 6.6 i 6.7 ekran ustawień jest po turecku, ale tekst pochodzący z kodu PHP wtyczki, na przykład etykieta menu, pozostaje po angielsku — zobacz [Znane ograniczenia](/docs/known-limits). Inne języki możesz dodać na [translate.wordpress.org](https://translate.wordpress.org/projects/wp-plugins/mhm-currency-switcher/).

## Ostrzeżenia o pamięci podręcznej już nie znikają i nie wracają

Dwa ostrzeżenia o zgodności z pamięcią podręczną znikały wcześniej — razem z wyciszeniem ustawionym przez każdego administratora — za każdym razem, gdy strona nie mogła pokazać problemu (klient otwierał koszyk albo ty przeglądałeś sklep jako zalogowany użytkownik), a przy następnym wyświetleniu strony pojawiały się z powrotem. Każde sprawdzenie kończy się teraz jedną z trzech odpowiedzi: problem występuje, strona jest w porządku albo ta strona nie pozwala tego stwierdzić. Ostrzeżenie nadal wskazuje pierwszą stronę, na której zauważono problem, i znika dopiero wtedy, gdy ta sama strona wyrenderuje się bez problemu, gdy ta strona przestanie istnieć albo gdy zapiszesz ustawienia z wyłączoną zgodnością z pamięcią podręczną. Opcja **Ukryj do czasu zmiany** teraz faktycznie działa do czasu zmiany, a oba ostrzeżenia informują, kiedy znikną. Działanie każdego z ostrzeżeń opisano w [FAQ](/docs/faq).

[2.2.1 na GitHubie](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.2.1)
