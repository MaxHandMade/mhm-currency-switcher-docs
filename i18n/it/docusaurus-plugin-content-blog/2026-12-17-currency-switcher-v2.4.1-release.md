---
slug: currency-switcher-v2.4.1-release
title: "Currency Switcher 2.4.1 — nessun prezzo errato dopo un cambio della valuta di base"
authors: [maxhandmade]
tags: [release, currency-switcher]
date: 2026-12-17T12:00
---

La 2.4.1 protegge i tuoi prezzi quando cambia la valuta di base del negozio: una valuta il cui tasso appartiene ancora alla vecchia valuta di base viene nascosta finché quel tasso non viene aggiornato. Il plugin è inoltre testato con WordPress 7.2.

{/* truncate */}

## Una valuta con un tasso obsoleto viene nascosta, non mostrata con un prezzo errato

Ogni tasso di cambio si basa sulla valuta di base del tuo negozio. Se cambiavi la valuta di base in WooCommerce, i vecchi tassi restavano in uso finché non venivano aggiornati e, nel frattempo, i prezzi convertiti erano errati. Ora ogni tasso ricorda la propria valuta di base. Quando la valuta di base cambia, il plugin nasconde ogni valuta il cui tasso appartiene a quella vecchia e i visitatori vedono i prezzi nella nuova valuta di base. Gli ordini esistenti non vengono modificati.

I tassi automatici tornano disponibili con una sincronizzazione che parte da sola poco dopo il cambio, oppure subito quando fai clic su **Sincronizza i tassi ora**. I tassi manuali tornano disponibili quando inserisci il nuovo tasso, oppure quando confermi con un clic che il valore è già corretto. Un avviso nell'area di amministrazione e la scheda **Gestisci valute** mostrano cosa è in attesa. I passaggi si trovano in [Quando cambia la valuta di base del tuo negozio](/docs/managing-currencies#base-currency-change).

## Prima di aggiornare

- **Se in passato hai cambiato la valuta di base e da allora non è stata eseguita alcuna sincronizzazione,** le tue valute automatiche vengono nascoste subito dopo l'aggiornamento. I loro prezzi erano già errati. Fai clic su **Sincronizza i tassi ora** per farle tornare disponibili.
- **Se l'hai cambiata mentre usavi la 2.4.0 e da allora è stata eseguita una sincronizzazione,** controlla tu stesso i tassi manuali. Il plugin non può sapere che sono stati inseriti rispetto alla vecchia valuta di base. Consulta [Limiti noti](/docs/known-limits#manual-rates-before-241).

Se non hai mai cambiato la valuta di base, non cambia nulla.

## Per gli sviluppatori

L'[API di conversione](/docs/developers) segnala una valuta di questo tipo come non disponibile con il nuovo motivo `stale_base`. Se il tuo plugin tratta già un motivo sconosciuto come "impossibile convertire", non devi modificare nulla.

[2.4.1 su GitHub](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.4.1)
