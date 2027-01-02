---
sidebar_position: 2
title: "Installatie"
slug: /installation
---

# Installatie en vereisten

## Vereisten

| Vereiste | Minimale versie |
|---|---|
| WordPress | 7.0 |
| PHP | 8.2 |
| WooCommerce | 11.1 |

Bij een oudere versie van WordPress of PHP installeert WordPress de update niet en blijft je huidige versie werken. Bij een oudere versie van WooCommerce werk je eerst WooCommerce bij en daarna deze plugin.

Dit is de enige pagina op deze site waar deze minimumversies staan — raadpleeg ze hier en niet elders.

## De plugin installeren

1. Upload de map `mhm-currency-switcher` naar `/wp-content/plugins/`, of installeer de plugin rechtstreeks via het pluginscherm van WordPress.
2. Activeer de plugin via het menu **Plugins**.
3. Zorg dat WooCommerce geïnstalleerd en actief is — zonder WooCommerce doet de plugin niets en toont hij een beheermelding die dat aangeeft.
4. Ga naar **WooCommerce > MHM Currency**.

Je hebt de capability `manage_woocommerce` nodig om het instellingenscherm te zien (de rollen Winkelmanager en Beheerder hebben deze standaard).

## Wat je direct na activering krijgt

- **De valutalijst is in het begin leeg.** Er zijn geen valuta's vooraf toegevoegd; je voegt zelf de valuta's toe die je wilt.
- Geolocatiedetectie staat in het begin **uit** (sinds 2.2.0). Het bepalen van het land van een bezoeker aan de hand van het IP-adres is gegevensverwerking, dus het is aan jou om dit bewust in te schakelen. Winkels die upgraden behouden de keuze die ze al hadden gemaakt.
- Het uiterlijk van de valutawisselaar begint met deze standaardwaarden: vlag **aan**, symbool **aan**, code **aan**, valutanaam **uit**, grootte **Medium**.
- De cachecompatibiliteitsmodus staat in het begin **aan** — zie [Geavanceerde instellingen](/docs/advanced-settings) voor wat deze doet.

De basisvaluta van je winkel komt altijd uit de eigen instellingen van WooCommerce (**WooCommerce > Instellingen > Algemeen > Valuta-opties**). Je kunt de basisvaluta niet aan de valutalijst van de plugin toevoegen — deze is al het vertrekpunt van de omrekening.

## De vijf instellingentabbladen

| Tabblad | Wat het bevat |
|---|---|
| **Valuta's beheren** | De valutalijst: koers, opslag, afronding, volgorde |
| **Weergave opties** | Het uiterlijk van de valutawisselaar en de productprijswidget |
| **Geavanceerd** | Geolocatie, het schema voor automatische koersupdates en cachecompatibiliteit |
| **Gebruiksaanwijzing** | Kopieerbare codefragmenten voor elke plek op je site waar de valutawisselaar geplaatst kan worden |
| **Over** | De pluginversie, met links naar de documentatie, ondersteuning en broncode |

Bij niet-opgeslagen wijzigingen verschijnt bovenaan het scherm een balk. **Wijzigingen opslaan** staat zowel in die balk als onderaan de pagina, en slaat alle tabbladen in één verzoek op.

## Talen {/* #languages */}

De plugin wordt geleverd in het Engels, Turks, Duits, Spaans, Frans, Italiaans, Braziliaans-Portugees, Nederlands en Pools, en op een site in een van deze talen verschijnt de hele plugin in die taal op elke ondersteunde WordPress-versie (7.0 en hoger). Als WordPress.org een taalpakket voor jouw taal heeft, krijgt dat pakket voorrang, en vult de eigen vertaling van de plugin alle teksten aan die het pakket nog niet heeft. Vertalingen naar andere talen worden gemaakt op [translate.wordpress.org](https://translate.wordpress.org/projects/wp-plugins/mhm-currency-switcher/), waar iedereen met een WordPress.org-account kan bijdragen.

De volledige FAQ staat op de pagina [FAQ](/docs/faq); de volledige lijst met bekende beperkingen staat
op de pagina [Bekende beperkingen](/docs/known-limits).
