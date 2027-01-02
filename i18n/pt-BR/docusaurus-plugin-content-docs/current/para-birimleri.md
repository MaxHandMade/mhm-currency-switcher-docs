---
sidebar_position: 3
title: "Gerenciando moedas"
slug: /managing-currencies
---

# Gerenciando moedas

**WooCommerce > MHM Currency > Gerenciar moedas**

É aqui que você configura quais moedas sua loja oferece.

## A tabela de moedas

| Coluna | O que faz |
|---|---|
| **Ativado** | Ativa ou desativa uma moeda. Moedas desativadas não aparecem no seletor. |
| **Código** | O código ISO 4217, a bandeira e o nome completo da moeda. |
| **Taxa** | Tipo de taxa (Auto / Manual) e o valor da taxa. |
| **Acréscimo** | Um acréscimo extra sobre a taxa (Nenhum / Percentual / Fixo). |
| **Arredondamento** | A regra de arredondamento aplicada ao valor convertido. |
| **Ordem** | Setas para cima/para baixo para reordenar a lista suspensa do seletor. |
| **Ações** | Remove a moeda da lista. |

A moeda base **não** é uma linha aqui — ela é indicada acima da tabela e vem de
**WooCommerce > Configurações > Geral**. Na loja, ela é a primeira entrada do seletor.

## O que o cliente verá

*Desde a 1.3.0.*

Abaixo de cada linha há uma linha de pré-visualização: `O cliente vê: 100.00 <base> → …`. Ela é calculada no
servidor pelo próprio formatador de preços da loja, e não estimada no navegador, portanto aplica a mesma
taxa, acréscimo, arredondamento e formato numérico que a loja aplicará — **inclusive alterações que você
ainda não salvou**. Uma linha cuja taxa não consegue gerar um preço mostra um traço em vez disso.

## Formato numérico por moeda

*Desde a 1.3.0.*

**Editar formato** em uma linha abre cinco campos apenas para aquela moeda:

| Campo | O que faz |
|---|---|
| **Símbolo** | O símbolo exibido com o valor |
| **Posição** | Esquerda, Direita, "Esquerda, com espaço" ou "Direita, com espaço" |
| **Casas decimais** | Quantas casas decimais, de 0 a 4 |
| **Separador decimal** | Um caractere |
| **Separador de milhar** | Um caractere |

O WooCommerce armazena exatamente um conjunto desses valores para a loja inteira, porque presume que uma loja tem
uma única moeda. Estes valores são por moeda e se aplicam somente àquela moeda.

Entradas inválidas são corrigidas em vez de aceitas silenciosamente — um separador com mais de um caractere, um
número de casas decimais fora de 0–4 ou um separador de milhar idêntico ao separador decimal. Quando ocorre uma
correção, a tela a informa, em vez de alterar o que você digitou sem avisar.

## A taxa está atualizada?

*Desde a 1.3.0.*

Cada linha traz uma linha de status, e o cabeçalho da aba traz um indicador de resumo:

| Linha | Significado |
|---|---|
| **inserida manualmente** | A taxa é um valor **Manual**; nenhuma sincronização a gerou |
| **Ainda sem taxa — esta moeda não é exibida na loja** | A taxa é 0 ou está ausente, então a loja deixa esta moeda de fora |
| **taxa salva, nenhuma sincronização registrada** | Existe uma taxa, mas não há registro de horário de sincronização para esta linha |
| **atualizada há N** | Uma sincronização gerou este valor há N |

"Nenhuma sincronização registrada ainda" significa exatamente isso — não há registro. Não afirma que uma sincronização nunca foi executada,
que é a leitura honesta em uma loja que está sendo atualizada a partir de uma versão que não guardava esse horário.

## Quando a moeda base da sua loja muda {/* #base-currency-change */}

*Desde a 2.4.1.*

Cada taxa pertence à moeda base em relação à qual foi inserida ou sincronizada. Se você alterar a moeda base em **WooCommerce > Configurações > Geral**, as taxas que você já tem gerariam preços errados. Por isso, o plugin oculta todas as moedas cuja taxa ainda se baseia na moeda base antiga: o seletor não as lista e os visitantes veem os preços na nova moeda base. Os pedidos que você já tem não são afetados.

Enquanto houver algo pendente, um aviso aparece nas telas do painel e **Gerenciar moedas** indica as moedas que estão ocultas. Para trazê-las de volta:

- Taxas **Auto**: uma sincronização é executada automaticamente pouco depois da alteração. Para não esperar, clique em **Sincronizar taxas agora**. Se a fonte não retornar uma taxa para uma moeda, a linha dela oferece **Tente novamente**, ou você pode defini-la como **Manual** e inserir a taxa você mesmo.
- Taxas **Manual**: a sincronização não as altera. Insira a nova taxa e salve ou, se o número já estiver correto para a nova moeda base, clique em **Esta taxa está correta para …** nessa linha.

O aviso não pode ser dispensado. Ele desaparece quando nenhuma moeda ativada estiver pendente.

## Adicionar uma moeda

1. Clique em **+ Nova moeda**.
2. Escolha uma moeda na lista suspensa (a moeda base e as que você já adicionou ficam de fora).
3. Clique em **Adicionar**.
4. Defina a taxa, o acréscimo e o arredondamento.
5. Clique em **Salvar alterações**.

Uma moeda recém-adicionada começa assim: ativada, tipo de taxa **Auto**, acréscimo **Nenhum**, arredondamento **Nenhum**.

## Tipos de taxa

- **Auto** — o campo da taxa é somente leitura; o valor vem de uma sincronização.
- **Manual** — você mesmo digita a taxa, com até 6 casas decimais.

A sincronização atualiza apenas as taxas **Auto**. Uma taxa **Manual** mantém o valor que você digitou até que você mesmo o altere.

## Acréscimos

Três formas de adicionar um acréscimo sobre a taxa de câmbio:

| Tipo | Efeito | Exemplo (taxa 0.92) |
|---|---|---|
| **Nenhum** | Sem acréscimo | Taxa efetiva 0.92 |
| **Percentual** | A taxa é aumentada em uma porcentagem | 2.5% → 0.92 × 1.025 = 0.943 |
| **Fixo** | Um valor fixo é somado à taxa | 0.03 → 0.92 + 0.03 = 0.95 |

Um acréscimo **Fixo** é somado à taxa, não ao preço, então o mesmo número pesa mais quando a taxa é pequena: 1 sobre uma taxa de 0.0193 multiplica os preços por cerca de 53. *Desde a versão 2.5.0*, a linha mostra a soma abaixo de um acréscimo fixo maior que zero e um aviso quando os preços são multiplicados por pelo menos um e meio.

## Arredondamento

O arredondamento é feito **depois** que a taxa e o acréscimo são aplicados, e não se limita aos preços dos produtos — desde a 1.1.0, ele também arredonda frete, taxas e descontos de cupons da mesma forma.

| Tipo | Efeito |
|---|---|
| **Nenhum** | Sem arredondamento |
| **Mais próximo** | Arredonda para o múltiplo mais próximo do passo |
| **Arredondar para cima** | Arredonda para cima até o próximo múltiplo do passo |
| **Arredondar para baixo** | Arredonda para baixo até o múltiplo anterior do passo |

Escolher qualquer opção diferente de **Nenhum** abre dois campos extras:

- **Passo** — o valor para o qual arredondar (por exemplo, `1`, `5`, `0.5`)
- **Subtrair** — um valor deduzido após o arredondamento, útil para preços psicológicos

**Exemplo:** um preço convertido de 47.30, Arredondar para cima, passo 1, subtrair 0.01 → **47.99**.

Um passo de `0` desativa o arredondamento.

## Sincronizar taxas

**Sincronizar taxas** busca as taxas atuais imediatamente e as grava na tabela. É necessário que seu servidor tenha acesso HTTP de saída — não funciona offline.

As taxas vêm, nesta ordem, de:

1. **ExchangeRate-API** (principal) — `api.exchangerate-api.com`
2. **Banco Central Europeu** (alternativa) — o feed diário de referência em `www.ecb.europa.eu`

Ambas são gratuitas e não exigem chave de API. O plugin tenta uma após a outra e para
na primeira que responder; se nenhuma responder, suas taxas atuais são mantidas.
As taxas obtidas ficam em cache por 1 dia, e é esse cache que sustenta a exibição
de preços mostrada aos compradores. **Sincronizar taxas** — seja clicando no botão, executando
`wp mhmcs rates-sync` ou deixando a tarefa agendada ser executada — sempre ignora o cache
e vai direto à API.

*Desde a versão 2.5.0.* Quando sua moeda base não é USD, o plugin envia à ExchangeRate-API uma segunda solicitação, para obter a tabela em USD, e a usa para calcular taxas pequenas com mais exatidão. Se essa solicitação falhar, as taxas são usadas como a fonte as forneceu.

*Alterado na 2.1.0.* A cadeia tinha duas alternativas, Currency API e depois
Frankfurter, e agora tem uma. A cobertura não mudou — o feed do BCE já era
a etapa final da cadeia antiga, com cerca de trinta moedas — apenas a
etapa intermediária foi removida. Se sua loja restringe as requisições de saída a uma
lista de permissões, permita `www.ecb.europa.eu`.

Se você tiver acesso ao servidor, pode sincronizar as taxas ou limpar o cache pela linha de comando — consulte [Comandos WP-CLI](/docs/wp-cli).

As perguntas frequentes completas estão na página [Perguntas frequentes](/docs/faq); a lista completa de limitações conhecidas está
na página [Limitações conhecidas](/docs/known-limits).
