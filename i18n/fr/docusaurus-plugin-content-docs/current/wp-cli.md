---
sidebar_position: 8
title: "Commandes WP-CLI"
---

# Commandes WP-CLI

Si vous gérez le site depuis un terminal, cinq commandes `wp mhmcs <subcommand>` couvrent tout ce que fait l’écran d’administration pour les taux et l’état de l’extension.

*Renommé dans la version 2.1.0.* L’espace de noms des commandes était `wp mhm-cs` avant cette version. L’écriture avec trait d’union n’existe plus : un script ou une tâche cron qui appelle encore `wp mhm-cs rates-sync` échoue désormais avec une erreur de commande inconnue — supprimez le trait d’union.

### Synchroniser les taux

```bash
wp mhmcs rates-sync
```

Récupère les taux actuels pour votre devise de base et n’enregistre que ceux qui ont réellement changé.

```
Fetching rates for base currency: TRY...
Success: Synced 3 exchange rates successfully.
```

### Consulter un taux

```bash
wp mhmcs rates-get EUR
```

Affiche le taux brut et le taux effectif ajusté de la majoration pour une seule devise.

```
Currency:       EUR
Raw rate:       0.0267
Effective rate: 0.0274
Success: Rate retrieved for EUR.
```

### Vider le cache des taux

```bash
wp mhmcs cache-flush
```

Efface les taux mis en cache pour votre devise de base, afin que la prochaine synchronisation récupère des valeurs à jour depuis l’API au lieu de renvoyer celles du cache.

### Lister les devises

```bash
wp mhmcs currencies-list
```

```
Base currency: TRY

+------+--------+---------+--------+
| Code | Rate   | Enabled | Symbol |
+------+--------+---------+--------+
| EUR  | 0.0267 | Yes     | €      |
| USD  | 0.0293 | Yes     | $      |
| GBP  | 0.0230 | Yes     | £      |
+------+--------+---------+--------+
```

### Vérifier l’état de l’extension

```bash
wp mhmcs status
```

```
MHM Currency Switcher v1.2.0
Base currency:      TRY
Total currencies:   3
Enabled currencies: 3
Success: Status check complete.
```

La ligne de version reflète toujours la version que vous avez installée — `1.2.0` ci-dessus n’est qu’un exemple de sortie, pas une version minimale.

Ces cinq commandes sont les seules sous-commandes `wp mhmcs` que l’extension enregistre.
