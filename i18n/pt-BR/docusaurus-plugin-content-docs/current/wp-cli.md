---
sidebar_position: 8
title: "Comandos WP-CLI"
---

# Comandos WP-CLI

Se você gerencia o site pelo terminal, cinco comandos `wp mhmcs <subcommand>` cobrem tudo o que a tela de administração faz em relação às taxas e ao status.

*Renomeado na versão 2.1.0.* O namespace dos comandos era `wp mhm-cs` antes desta versão. A grafia com hífen deixou de existir, então um script ou entrada de cron que ainda chame `wp mhm-cs rates-sync` agora falha com um erro de comando desconhecido — remova o hífen.

### Sincronizar as taxas

```bash
wp mhmcs rates-sync
```

Busca as taxas atuais para a sua moeda base e grava somente as que realmente mudaram.

```
Fetching rates for base currency: TRY...
Success: Synced 3 exchange rates successfully.
```

### Consultar uma taxa

```bash
wp mhmcs rates-get EUR
```

Mostra a taxa bruta e a taxa efetiva com o acréscimo aplicado para uma única moeda.

```
Currency:       EUR
Raw rate:       0.0267
Effective rate: 0.0274
Success: Rate retrieved for EUR.
```

### Limpar o cache de taxas

```bash
wp mhmcs cache-flush
```

Limpa as taxas em cache da sua moeda base, para que a próxima sincronização busque valores atualizados da API em vez de retornar os que estão em cache.

### Listar moedas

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

### Verificar o status do plugin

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

A linha da versão sempre reflete o que você tem instalado — `1.2.0` acima é apenas um exemplo de saída, não uma versão mínima.

Esses cinco são os únicos subcomandos `wp mhmcs` que o plugin registra.
