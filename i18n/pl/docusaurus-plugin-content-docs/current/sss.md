---
sidebar_position: 13
title: "FAQ"
slug: /faq
---

# FAQ

Ta strona łączy sekcję FAQ z pliku readme.txt wtyczki z kilkoma pytaniami typowymi dla czytelników tego przewodnika. Jeśli pytanie występuje w obu miejscach, użyto tu odpowiedzi z readme — to readme.txt jest źródłem rozstrzygającym.

### Ile walut mogę dodać?

Tyle, ile potrzebuje twój sklep — możesz włączyć każdą walutę oferowaną przez WooCommerce i nic nie jest zarezerwowane dla wersji płatnej. REST API odrzuca żądanie zawierające ponad 500 wierszy walut; to zabezpieczenie przed zbyt dużymi danymi, a limit znacznie przekracza liczbę kodów oferowanych przez samo WooCommerce, więc z poziomu panelu nie da się go osiągnąć. Jedynym miejscem, w którym limit jest widoczny dla użytkownika, jest widżet cen produktu: karta **Opcje wyświetlania** pozwala pokazać w nim jednocześnie najwyżej 5 walut.

### Jak pobierane są kursy wymiany?

Kursy wymiany są pobierane z ExchangeRate-API w czasie rzeczywistym — na żądanie albo według ustawionego harmonogramu (co godzinę, dwa razy dziennie, codziennie lub tylko ręcznie), dzięki czemu kursy pozostają aktualne bez twojej ingerencji.

Jeśli to źródło jest nieosiągalne, wtyczka próbuje jednego źródła zapasowego — dziennego kursu referencyjnego Europejskiego Banku Centralnego — zanim się podda i pozostawi twoje dotychczasowe kursy bez zmian. Oba źródła, wraz z ich warunkami, są wymienione na stronie [Zarządzanie walutami](/docs/managing-currencies). Jeśli twoja sieć blokuje źródło zapasowe, filtr `mhmcs_fallback_rates_url` może wskazać inne; od wersji 2.1.0 argument źródła tego filtra ma zawsze wartość `ecb`, ponieważ łańcuch zawiera tylko jedno źródło zapasowe.

Pobrane kursy są przechowywane w pamięci podręcznej przez 1 dzień, a ta pamięć podręczna obsługuje wyłącznie wyświetlanie cen klientom — synchronizacja zawsze ją pomija i sięga bezpośrednio do źródła, niezależnie od tego, czy klikniesz **Synchronizuj kursy**, uruchomisz polecenie WP-CLI, czy pozwolisz wykonać się zaplanowanemu zadaniu.

### Jakie są shortcode'y?

`[mhmcs_currency_switcher]` wyświetla rozwijaną listę walut. Przyjmuje jeden atrybut, `size`, który może mieć wartość `small`, `medium` lub `large`; pomiń go, aby użyć rozmiaru zapisanego w opcjach wyświetlania.

`[mhmcs_currency_prices]` wyświetla tę samą cenę produktu w kilku walutach. Wszystkie jego atrybuty są opcjonalne:

- `currencies` — kody rozdzielone przecinkami, np. `currencies="USD,EUR"`. Bez tego atrybutu używane są waluty wybrane w opcjach wyświetlania. Kody, których nie skonfigurowano jako waluty, są ignorowane.
- `product_id` — wycena konkretnego produktu zamiast aktualnie oglądanego.
- `price` — wycena konkretnej kwoty zamiast ceny produktu.
- `show_flags` — `true` lub `false`, zastępuje ustawienie zapisane w opcjach wyświetlania.

Oba są też dostępne jako widżety Elementora. Historię zmian nazw shortcode'ów i wszystkie sposoby dodania ich do witryny znajdziesz w sekcji [Umieszczanie przełącznika](/docs/placing-the-switcher).

### Czy mogę ustawić stałą cenę dla konkretnego produktu?

Tak. Użyj karty **Ceny w walutach** na ekranie edycji produktu — szczegóły znajdziesz w sekcji [Stałe ceny dla produktu](/docs/fixed-prices). Warto wiedzieć jedno: stała cena jest zapisywana dla produktu i waluty, a nie dla typu ceny, więc ta sama kwota jest używana jako cena regularna i cena promocyjna. Produkt objęty promocją w walucie bazowej będzie widoczny jako nieprzeceniony w walucie, dla której ustawiono stałą cenę. Jeśli chcesz, aby promocja obowiązywała również tam, pozostaw tę walutę przeliczaną według kursu wymiany zamiast ustalać dla niej stałą cenę.

### Czy wtyczka jest zgodna z HPOS w WooCommerce?

Tak. MHM Currency Switcher w pełni obsługuje wydajne przechowywanie zamówień WooCommerce (HPOS / niestandardowe tabele zamówień).

### W jakiej walucie zapisywane są zamówienia?

W tej walucie, której klient używał w chwili składania zamówienia. Zamówienie przechowuje kod waluty, zastosowany kurs wymiany oraz walutę bazową sklepu w tamtym momencie. Dzięki temu możesz eksportować zamówienia i poprawnie je przeliczać według ich własnych kursów, mimo że WooCommerce Analytics sumuje zamówienia złożone w różnych walutach w jedną, wprowadzającą w błąd łączną kwotę.

### Czy usunięcie waluty usuwa jej dane?

Nie. Usunięcie waluty z listy usuwa ją tylko z konfiguracji. Zamówienia złożone już w tej walucie oraz zapisany w nich kurs wymiany pozostają nienaruszone.

### Czy istnieje limit częstotliwości wywołań punktu końcowego przeliczania?

Tak. Gdy tryb zgodności z pamięcią podręczną jest włączony, ceny na stronach z pamięci podręcznej są przeliczane przez publiczny punkt końcowy REST, a jeden adres może go domyślnie wywołać 120 razy na minutę. Zwykłe przeglądanie jest bardzo daleko od tej wartości — strona wysyła jedno żądanie. Jeśli twój sklep działa za odwrotnym proxy lub CDN, przez co każdy odwiedzający wygląda jak ten sam adres, zwiększ lub wyłącz limit za pomocą filtra `mhmcs_convert_rate_limit`. Pamiętaj, że adres jest odczytywany z nagłówków proxy przekazywanych przez WooCommerce, które ufa im bezwarunkowo i które można sfałszować; limit chroni przed przypadkowym zasypywaniem żądaniami, a nie przed zdeterminowanym atakującym.

### Widzę ostrzeżenie, że zgodność z pamięcią podręczną nie jest stosowana. Co to oznacza?

Niektóre motywy i wtyczki definiują stałą koszyka WooCommerce na każdej stronie, zwykle po to, by pokazać sumę koszyka w nagłówku. Gdy tak się dzieje, wtyczka traktuje każdą stronę jak stronę zamówienia — w grę wchodzą pieniądze klienta — i przelicza ceny na serwerze, a właśnie temu ma zapobiegać tryb zgodności z pamięcią podręczną. Na stronie nic nie wygląda źle: ceny są nadal poprawne dla osoby, która pierwsza wczyta stronę, a potem pamięć podręczna stron może serwować walutę tej osoby wszystkim pozostałym. Ponieważ nie ma widocznego objawu, wtyczka informuje o tym w panelu administracyjnym.

**Którą stronę wskazuje.** Ostrzeżenie wskazuje pierwszą stronę, na której wykryto problem (tylko ścieżkę, bez parametrów zapytania), i wskazuje ją dalej, dopóki problem trwa, nawet jeśli inne strony mają ten sam problem. Wizyta na właściwej stronie koszyka lub zamówienia nie ma znaczenia w żadną stronę: tam stała jest definiowana zasadnie.

**Kiedy znika.** Gdy ta sama strona znów wyświetli się normalnie, gdy ta strona przestanie istnieć (żądanie zwraca „nie znaleziono”) albo od razu po zapisaniu wyłączonego trybu zgodności z pamięcią podręczną. Kopia serwowana z pamięci podręcznej stron nigdy nie dociera do sprawdzenia wykonywanego przez wtyczkę na serwerze, więc po poprawieniu motywu wyczyść pamięć podręczną.

**Kto je widzi i gdzie.** Jest wyświetlane tylko użytkownikom, którzy mogą zarządzać WooCommerce, i tylko na trzech ekranach: stronie ustawień tej wtyczki, **WooCommerce > Ustawienia** i **WooCommerce > Status**.

**Odkładanie.** **Ukryj do czasu zmiany** ukrywa ostrzeżenie tylko dla ciebie — inni użytkownicy zarządzający WooCommerce nadal je widzą — do czasu, aż ostrzeżenie zniknie. Jeśli później problem powróci, ostrzeżenie zostanie wyświetlone ponownie, nawet dla tej samej strony.

### Widzę ostrzeżenie, że mini-koszyk utknął w walucie bazowej. Co to oznacza?

Na stronie trafiającej do pamięci podręcznej mini-koszyk jest generowany w walucie bazowej, a następnie odświeżany przez skrypt WooCommerce `wc-cart-fragments`. To odświeżenie przechodzi przez serwer, gdzie odbywa się przeliczanie. Motywy i wtyczki optymalizacyjne często usuwają ten skrypt dla szybkości, a wtedy wszystkie pozostałe ceny na stronie są przeliczane w przeglądarce, podczas gdy suma mini-koszyka pozostaje w walucie bazowej.

Ostrzeżenie pojawia się tylko wtedy, gdy spełnione są wszystkie cztery warunki: tryb zgodności z pamięcią podręczną jest włączony, strona trafia do pamięci podręcznej (niezalogowany odwiedzający na stronie innej niż koszyk, zamówienie lub konto), mini-koszyk został faktycznie wygenerowany, a WordPress nie wstawił skryptu na tej stronie. Sklep bez mini-koszyka nigdy go nie zobaczy, nawet jeśli skrypt jest usunięty. Aby to naprawić, przywróć ładowanie skryptu lub usuń mini-koszyk ze stron z pamięci podręcznej.

Wskazuje stronę, jest wyświetlane tym samym osobom na tych samych ekranach i można je odłożyć w ten sam sposób co powyższe ostrzeżenie o zgodności z pamięcią podręczną. Znika samo, gdy ta sama strona wyświetli się niezalogowanemu odwiedzającemu z załadowanym skryptem — lub, jeśli usunięto mini-koszyk, niezalogowanemu odwiedzającemu, który ma coś w koszyku — albo od razu po zapisaniu wyłączonego trybu zgodności z pamięcią podręczną. Przeglądanie własnego sklepu po zalogowaniu nigdy go nie usuwa, ponieważ nie jest to widok zapisywany w pamięci podręcznej; a na każdej stronie, na której zdefiniowana jest stała koszyka — problem zgłaszany przez powyższe ostrzeżenie — żadne wyświetlenie również nie liczy się jako nadające się do pamięci podręcznej, więc najpierw napraw tamten problem. Podobnie jak przy drugim ostrzeżeniu, po naprawie wyczyść pamięć podręczną stron.

### Dlaczego dane strukturalne pokazują inną walutę niż cena na stronie?

Przy włączonym trybie zgodności z pamięcią podręczną strona jest generowana w walucie bazowej, a przeglądarka przelicza ceny później, więc odczytywane przez roboty dane produktu w formacie maszynowym pozostają w walucie bazowej. Jest to celowe i nie jest korygowane: przypięcie ich odwrotnie sprawiłoby, że dane byłyby niezgodne ze stroną w jedynym przypadku, w którym obecnie są zgodne — przy wyłączonym trybie zgodności z pamięcią podręczną, gdy zarówno strona, jak i dane strukturalne są przeliczane na serwerze.

### Czy REST API WooCommerce zwraca przeliczone ceny?

Tylko wtedy, gdy żądanie określa walutę: `?currency=EUR` w żądaniu produktu `wc/v3` przelicza `price`, `regular_price` i `sale_price` oraz dodaje pole `currency_code`. Bez tego parametru odpowiedź jest przypięta do waluty bazowej, więc wynik nigdy nie zależy od ciasteczek wywołującego. Stała cena produktu ma tu pierwszeństwo przed kursem wymiany, dokładnie tak jak na stronie sklepu.

Jedno znane ograniczenie: pole `price_html` nie jest przypinane w ten sam sposób. Zwykły klient `wc/v3` nie może do niego dotrzeć w tym stanie — może to zrobić tylko kod wysyłający wewnętrzne żądanie REST podczas generowania strony — więc żadna integracja tego nie zauważy, ale pole nie jest spójne z trzema polami liczbowymi i zostało tu odnotowane, zamiast je przemilczeć.

### Ceny się nie zmieniają — co sprawdzić?

1. Upewnij się, że waluta jest **aktywna**.
2. Sprawdź, czy kurs nie wynosi zero — przy zerowym kursie ceny nie są przeliczane.
3. Pobierz aktualny kurs przyciskiem **Synchronizuj kursy**.
4. Wyczyść pamięć podręczną przeglądarki (Ctrl+Shift+R).
5. Jeśli używasz wtyczki do pamięci podręcznej stron, wyczyść jej pamięć podręczną — wybrana waluta jest przechowywana w ciasteczku, więc strona z pamięci podręcznej może nadal pokazywać starą walutę.

### Co się stanie z moimi danymi, jeśli usunę wtyczkę?

Domyślnie usunięcie wtyczki zachowuje ustawienia, konfigurację walut oraz walutę i kurs wymiany zapisane w każdym zamówieniu — usuwane jest tylko to, co nigdy nie powinno pozostać, na przykład kursy w pamięci podręcznej, zaplanowane zadania i sekrety zapisane przez ustawienia, które zostały już usunięte. Jeśli chcesz, aby wtyczka usunęła wszystko, łącznie z danymi walut zamówień (zarówno w klasycznych metadanych zamówień, jak i w tabelach zamówień sklepów korzystających z HPOS), włącz opcję **Usuń wszystkie dane po usunięciu wtyczki** w [Ustawieniach zaawansowanych](/docs/advanced-settings) przed jej usunięciem. Gdy ten przełącznik pozostaje wyłączony, historia sprzedaży w wielu walutach przetrwa nawet po usunięciu wtyczki.

Nie znalazłeś tu odpowiedzi? Zgłoś problem na
[GitHubie](https://github.com/MaxHandMade/mhm-currency-switcher/issues).
