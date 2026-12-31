---
slug: currency-switcher-v2.3.2-release
title: "Currency Switcher 2.3.2 — intestazioni delle colonne più ordinate, testato con WooCommerce 11.3"
authors: [maxhandmade]
tags: [release, currency-switcher]
date: 2026-11-28T12:00
---

La 2.3.2 è una piccola release di manutenzione. Le intestazioni lunghe delle colonne nella scheda Gestisci valute ora vanno a capo tra le sillabe e il plugin è testato con WooCommerce 11.3. Non c'è nulla da configurare.

{/* truncate */}

## Le intestazioni delle colonne vanno a capo tra le sillabe

Quando un'intestazione di colonna nella scheda **Gestisci valute** è troppo lunga per la sua colonna, va a capo su una seconda riga. Finora si spezzava in corrispondenza di qualsiasi lettera raggiungesse il bordo: ad esempio, il tedesco "Reihenfolge" (Ordinamento) veniva diviso in "Reihenf / olge". Ora va a capo tra le sillabe e aggiunge un trattino: "Reihen- / folge". Le intestazioni in inglese e in turco stanno su una sola riga, come prima.

## Testato con WooCommerce 11.3

I test automatici sono stati eseguiti su WooCommerce 11.3.1 con WordPress 7.1.5, con e senza HPOS, e sono stati superati. L'intestazione "WC tested up to" del plugin ora indica 11.3.

[La 2.3.2 su GitHub](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.3.2)
