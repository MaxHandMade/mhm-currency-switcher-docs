---
sidebar_position: 14
title: "Znane ograniczenia"
slug: /known-limits
---

# Znane ograniczenia

Poniższe kwestie wynikają ze sposobu działania wtyczki, a nie z błędów. Wymieniamy je tutaj, aby umożliwić ci podjęcie świadomej decyzji.

## Tryb zgodności z pamięcią podręczną

### Wyłączenie trybu nie przywraca dokładnie zachowania z wersji 1.0.0

Trzy poprawki działają niezależnie od tego ustawienia i pozostają aktywne bez względu na to, czy jest włączone, czy wyłączone: ceny nie są już przeliczane na ekranach administracyjnych ani w żądaniach AJAX panelu administracyjnego (co wcześniej powodowało zapisywanie przeliczonej ceny w pozycji zamówienia), odczyty REST `wc/v3` są przypięte do waluty bazowej, a zadania zaplanowane i WP-CLI nie wykonują już przeliczeń. Wyłączenie trybu przywraca zachowanie z wersji 1.0.0 w zakresie *wyświetlania* — ceny przeliczane na serwerze — i nic poza tym.

*Od wersji 1.1.0.* Jeśli któraś z tych reguł jest nieodpowiednia dla kontekstu zewnętrznego, którego wtyczka nie widzi, wyjściem awaryjnym jest filtr `mhmcs_should_convert`. Otrzymuje on decyzję oraz gałąź, która ją podjęła — jedną z `force`, `admin`, `rest`, `cron_cli`, `cache_compat_off`, `money`, `logged_in`, `pre_wp`, `display` — a zwrócenie `true` powoduje przeliczenie, natomiast `false` zachowuje walutę bazową. Gdy w danym żądaniu zapadnie decyzja o przeliczaniu, filtr nie jest już ponownie wywoływany w tym żądaniu: ponowne otwieranie tej decyzji w trakcie renderowania było właśnie tym, co wcześniej pozwalało stronie wyświetlać ceny bazowe, podczas gdy jej kasa obsługiwana przez AJAX pobierała przeliczoną kwotę.

### Wyszukiwarki i roboty indeksujące widzą twoje ceny bazowe

Gdy tryb jest włączony, strona pobierana przez robota nie przechodzi przez przeglądarkę, więc zawiera ceny w walucie bazowej — podobnie jak zawarte w niej dane produktów przeznaczone do odczytu maszynowego. Zobacz powiązane pytanie w [FAQ](/docs/faq); ta rozbieżność jest zamierzona.

### Przeliczone ceny zastępują bazowe chwilę po wyświetleniu strony

Strona dociera z cenami w walucie bazowej już widocznymi na ekranie — nic nie jest ukrywane w oczekiwaniu na JavaScript — a przeglądarka podmienia je na przeliczone, gdy tylko wróci odpowiedź na jej żądanie, przy czym każda cena zmienia się z efektem przenikania trwającym 200 ms. Przy wolnym połączeniu cena bazowa jest widoczna dłużej przed podmianą. Odwiedzający, którzy w ustawieniach systemu włączyli ograniczenie ruchu, widzą podmianę bez efektu przenikania.

### Przy wyłączonym JavaScripcie lub niedostępnym punkcie końcowym pozostają ceny bazowe

Nic się nie psuje i odwiedzający nie widzi żadnego błędu — strona po prostu zachowuje ceny w walucie bazowej, z którymi została wyrenderowana, a przyczyna jest zapisywana w konsoli przeglądarki. Nie ma to wpływu na koszyk ani kasę, ponieważ od początku nie zależały one od przeglądarki.

### Produkty z wariantami wysyłają jedno dodatkowe żądanie, a niektóre wtyczki próbników tracą cenę

Na stronie, która może być zapisana w pamięci podręcznej, wtyczka wymusza na WooCommerce pobieranie cen wariantów przez AJAX, ponieważ dane JSON wariantów, które WooCommerce w przeciwnym razie osadziłby na stronie, zawierają ceny w walucie bazowej, a jego własne skrypty wpisują je bezpośrednio na stronę. Kosztem jest jedno żądanie, gdy odwiedzający wybiera wariant, oraz to, że `data-product_variations` ma wartość `false`: zewnętrzne wtyczki próbników kolorów lub rozmiarów, które odczytują ceny z tych danych JSON zamiast pytać o nie WooCommerce, mogą przestać wyświetlać cenę. Jeśli używasz takiej wtyczki, sprawdź produkt z wariantami przed uruchomieniem sklepu.

### Mini-koszyk opiera się na fragmentach koszyka WooCommerce

Mini-koszyk jest renderowany na każdej stronie, więc nie da się go sklasyfikować dla pojedynczego żądania. Jest renderowany w walucie bazowej, a następnie korygowany przez własne odświeżanie fragmentów koszyka WooCommerce, które jest przeliczeniem po stronie serwera. Jeśli fragmenty koszyka są w twojej witrynie wyłączone — niektóre motywy i wtyczki optymalizacyjne usuwają je z kolejki — suma w mini-koszyku zapisanym w pamięci podręcznej pozostaje w walucie bazowej, podczas gdy reszta strony jest przeliczana. Wtyczka monitoruje tę sytuację i informuje o niej w panelu administracyjnym, gdy wystąpi; witryna bez mini-koszyka nigdy nie otrzymuje takiego ostrzeżenia.

### Koszyk lub kasa na stronie, o której WooCommerce nie wie, muszą być wykluczone z pamięci podręcznej

Mechanizmy pamięci podręcznej stron automatycznie wykluczają koszyk i kasę, ponieważ rozpoznają strony przypisane przez WooCommerce. Jeśli umieścisz shortcode lub blok koszyka bądź kasy na innej stronie, wyklucz tę stronę samodzielnie. W przeciwnym razie pojawiają się dwa problemy: decyzja o przeliczaniu zmienia się na „przeliczaj” w trakcie renderowania, więc reszta strony jest generowana z już przeliczonymi cenami i bez znaczników, których szuka przeglądarka, a koszyk i kasa oparte na blokach osadzają podczas renderowania swoje kwoty na stronie w postaci JSON. W obu przypadkach pamięć podręczna serwuje potem wszystkim walutę pierwszego odwiedzającego. Zawartość koszyka i tak jest osobista; taka strona nie powinna trafiać do pamięci podręcznej.

### `?currency=` mnoży wpisy w pamięci podręcznej

Walutę można wskazać w adresie URL, a pamięć podręczna traktuje każdy odrębny adres URL jako osobny wpis, więc linkowanie do `?currency=EUR` i `?currency=GBP` zapisuje tę samą stronę więcej niż raz. Sam przełącznik walut nie tworzy takich adresów URL — zapisuje plik cookie i nie zmienia adresu. Na stronie z pamięci podręcznej przelicza ceny na miejscu; na stronie koszyka, w przypadku zalogowanego odwiedzającego lub przy wyłączonej zgodności z pamięcią podręczną zamiast tego przeładowuje stronę. W obu przypadkach adres URL pozostaje tym, na którym odwiedzający już się znajdował, więc nie powstaje żaden dodatkowy wpis w pamięci podręcznej.

Link z `?currency=` działa też tylko dla tego jednego wyświetlenia strony: celowo nie ustawia pliku cookie, więc kolejna strona otwarta przez odwiedzającego wraca do waluty bazowej, chyba że użyje on przełącznika walut. To nie jest przeoczenie — link, który po cichu przypinałby walutę, mógłby pokazywać jedną walutę w katalogu, podczas gdy koszyk, odczytujący plik cookie, pobierałby opłatę w innej. Jeśli chcesz, aby link kampanii był trwały, kieruj odwiedzających na stronę z przełącznikiem walut zamiast polegać na parametrze.

### WooCommerce Analytics sumuje różne waluty

Zamówienie jest zapisywane w walucie, w której klient zapłacił, a WooCommerce Analytics raportuje kwoty każdego zamówienia w walucie sklepu bez przeliczania ich z powrotem. Zamówienie na 4,38 USD jest liczone jako 4,38 w twojej walucie bazowej, więc gdy przyjmujesz zamówienia w więcej niż jednej walucie, przychody w Analytics oraz sumy w panelu klienta na ekranie zamówienia są sumami nieporównywalnych kwot. Same zamówienia są poprawne — każde zachowuje własną walutę, sumę i kurs wymiany, po jakim zostało złożone, a ta wtyczka zapisuje ten kurs w zamówieniu. To raporty zbiorcze nie mogą być odczytywane jako kwoty pieniężne. Ta wtyczka nie jest w stanie naprawić tego z zewnątrz; jeśli potrzebujesz dokładnych raportów wielowalutowych, wyeksportuj zamówienia i przelicz je, korzystając z kursu zapisanego w każdym z nich.

### Ceny dla zalogowanych odwiedzających są przeliczane na serwerze

Zalogowani odwiedzający korzystają ze ścieżki po stronie serwera, co jest poprawne, dopóki twoja pamięć podręczna robi to, co niemal wszystkie, czyli nigdy nie serwuje zalogowanym użytkownikom stron z pamięci podręcznej. Wyjątkiem jest pamięć podręczna na brzegu sieci lub CDN skonfigurowane tak, aby zapisywać strony bez sprawdzania plików cookie — wtedy przeliczona strona zalogowanego odwiedzającego może zostać zapisana i serwowana dalej. Jeśli korzystasz z pamięci podręcznej na brzegu sieci, upewnij się, że rozróżnia ona wpisy według pliku cookie logowania.

## Zmiana waluty bazowej sklepu

Od wersji 2.4.1 waluta, której kurs odnosi się do poprzedniej waluty bazowej, jest ukryta do czasu aktualizacji kursu; zobacz [Gdy zmienia się waluta bazowa sklepu](/docs/managing-currencies#base-currency-change). Dwa przypadki umykają tej kontroli. Po każdym z nich sprawdź kursy samodzielnie.

### Zmiana dokonana, gdy wtyczka nie mogła jej zauważyć

Wtyczka dowiaduje się o zmianie, obserwując ustawienie WooCommerce i porównując każdy kurs z walutą bazową, względem której został wprowadzony lub zsynchronizowany. Jeśli waluta bazowa została zmieniona, gdy wtyczka była nieaktywna, lub w wyniku importu bazy danych, a wtyczka nigdy wcześniej nie zapisała listy walut, nie ma z czym porównać i kursy są traktowane jako aktualne.

### Kursy ręczne wprowadzone przed wersją 2.4.1 {/* #manual-rates-before-241 */}

Kurs ręczny nie przechowuje informacji o swojej walucie bazowej, chyba że wtyczka zauważyła zmianę. Jeśli zmieniłeś walutę bazową, korzystając z wersji 2.4.0, a od tego czasu była przeprowadzona synchronizacja, twoje kursy ręczne wyglądają na aktualne, choć zostały wprowadzone względem poprzedniej waluty bazowej. Otwórz **Zarządzaj walutami** i sprawdź je.
