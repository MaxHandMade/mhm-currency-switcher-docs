---
slug: currency-switcher-v2.4.1-release
title: "Currency Switcher 2.4.1 — geen verkeerde prijzen na een wijziging van de basisvaluta"
authors: [maxhandmade]
tags: [release, currency-switcher]
date: 2026-12-17T12:00
---

2.4.1 beschermt je prijzen wanneer de basisvaluta van de winkel verandert: een valuta waarvan de koers nog bij de oude basis hoort, wordt verborgen tot die koers is bijgewerkt. De plugin is ook getest met WordPress 7.2.

{/* truncate */}

## Een valuta met een verouderde koers wordt verborgen, niet getoond met een verkeerde prijs

Elke wisselkoers is gebaseerd op de basisvaluta van je winkel. Als je de basisvaluta in WooCommerce wijzigde, bleven de oude koersen in gebruik tot ze werden bijgewerkt, en waren omgerekende prijzen in de tussentijd verkeerd. Nu onthoudt elke koers zijn basis. Wanneer de basis verandert, verbergt de plugin elke valuta waarvan de koers bij de oude basis hoort, en zien bezoekers prijzen in de nieuwe basisvaluta. Bestaande bestellingen worden niet beïnvloed.

Automatische koersen komen terug met een synchronisatie die kort na de wijziging vanzelf wordt uitgevoerd, of direct wanneer je op **Koersen nu synchroniseren** klikt. Handmatige koersen komen terug wanneer je de nieuwe koers invoert, of met één klik bevestigt dat het getal al klopt. Een melding in de beheeromgeving en het tabblad **Valuta's beheren** laten zien wat er nog wacht. De stappen staan onder [Wanneer de basisvaluta van je winkel verandert](/docs/managing-currencies#base-currency-change).

## Voordat je bijwerkt

- **Als je je basisvaluta eerder hebt gewijzigd en er sindsdien geen synchronisatie is uitgevoerd,** worden je automatische valuta's direct na de update verborgen. Hun prijzen waren al verkeerd. Klik op **Koersen nu synchroniseren** om ze terug te halen.
- **Als je hem hebt gewijzigd terwijl je 2.4.0 gebruikte en er sindsdien een synchronisatie is uitgevoerd,** controleer dan zelf je handmatige koersen. De plugin kan niet zien dat ze ten opzichte van de oude basis zijn ingevoerd. Zie [Bekende beperkingen](/docs/known-limits#manual-rates-before-241).

Als je je basisvaluta nooit hebt gewijzigd, ziet niets er anders uit.

## Voor ontwikkelaars

De [conversie-API](/docs/developers) meldt zo'n valuta als niet beschikbaar met de nieuwe reden `stale_base`. Als je plugin een onbekende reden al behandelt als 'kan niet omrekenen', hoef je niets te wijzigen.

[2.4.1 op GitHub](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.4.1)
