---
sidebar_position: 5
title: "Configurações avançadas"
slug: /advanced-settings
---

# Configurações avançadas

**WooCommerce > MHM Currency > Avançado**

Esta aba contém quatro configurações.

## Detecção por geolocalização

| Configuração | O que faz |
|---|---|
| **Ativar detecção de moeda por geolocalização** | Detecta o país do visitante e exibe a moeda correspondente |

A detecção do país tenta duas fontes, nesta ordem, e **nenhuma delas envia qualquer informação sobre o visitante para fora do seu servidor** (as taxas de câmbio são outra questão — veja Atualização automática das taxas abaixo):

1. **CloudFlare (principal)** — se o seu site estiver atrás do CloudFlare, o código do país é lido do cabeçalho `CF-IPCountry`. Não é necessária nenhuma configuração, e é rápido. Códigos de país desconhecido e de nós de saída do Tor são ignorados.
2. **Banco de dados MaxMind local (alternativa)** — se não houver cabeçalho do CloudFlare, o arquivo de banco de dados MaxMind GeoIP do WooCommerce, **armazenado no seu próprio servidor**, é consultado. Isso requer uma chave de licença gratuita informada em **WooCommerce > Configurações > Integração > MaxMind Geolocation**.

**Se nenhuma das duas estiver disponível:** a detecção não encontra nada, e o visitante vê a moeda base até escolher uma por conta própria. Nenhum serviço de terceiros é consultado. A aba Avançado informa isso logo abaixo da configuração, esteja ela ativada ou desativada.

> **Alterado na versão 2.2.0.** Versões anteriores chamavam o `geolocate_ip()` do WooCommerce com os argumentos padrão. Em uma loja sem banco de dados MaxMind, isso enviava o endereço IP de cada novo visitante para um serviço remoto de geolocalização. A versão 2.2.0 elimina essa alternativa. Se você dependia da geolocalização sem CloudFlare nem banco de dados MaxMind, ela agora não encontra nada — adicione uma chave de licença gratuita da MaxMind para restaurá-la. O WooCommerce baixa o arquivo de banco de dados da MaxMind e o atualiza periodicamente; essa requisição leva a sua chave de licença, nunca o endereço de um visitante, e todas as consultas posteriores acontecem no seu próprio servidor.

**Como configurar o banco de dados MaxMind (gratuito):**

1. Crie uma conta na MaxMind e conclua o cadastro do **GeoLite2**.
2. Gere uma chave de licença em **Manage License Keys**.
3. Cole a chave em **WooCommerce > Configurações > Integração > MaxMind Geolocation** e salve.
4. O WooCommerce baixa o banco de dados para uma pasta `woocommerce_uploads/` dentro do diretório de uploads do seu site — em um site único padrão, é `wp-content/uploads/woocommerce_uploads/`; em um subsite de multisite, ou quando o local de uploads foi personalizado, é o diretório de uploads desse próprio site. O nome do arquivo começa propositalmente com um prefixo imprevisível, para que o endereço não possa ser adivinhado de fora — não o procure na raiz do diretório de uploads.

**Como funciona:**

1. A detecção só é executada quando o visitante ainda não tem um cookie de moeda.
2. O código do país é associado a uma moeda.
3. Se essa moeda não estiver **ativada** na sua loja, a detecção é tratada como falha e a moeda base é usada.
4. Quando a detecção é bem-sucedida, um cookie é gravado para que ela não seja executada novamente nas páginas seguintes.
5. Se o visitante escolher outra moeda no seletor, essa escolha é salva no cookie e passa a ter prioridade sobre a geolocalização a partir de então.

## Atualização automática das taxas

As taxas podem ser atualizadas automaticamente pelo sistema de tarefas agendadas do WordPress (WP-Cron).

| Opção | Efeito |
|---|---|
| **Somente manual** | Sem atualizações automáticas; a tarefa agendada é removida |
| **A cada hora** | Atualiza uma vez por hora |
| **Duas vezes ao dia** | Atualiza duas vezes por dia |
| **Diariamente** | Atualiza uma vez por dia |

Alterar o intervalo apaga a tarefa agendada existente e a agenda novamente. Desativar o plugin remove a tarefa por completo.

O WP-Cron não é um cron real do sistema — ele só é disparado quando há tráfego. Em um site com pouco tráfego, aponte o crontab do seu servidor para `wp-cron.php` para que as atualizações continuem ocorrendo no horário previsto.

As fontes de taxas não exigem chave de API, por isso esta aba não tem seletor de provedor nem campo de chave.

## Modo de compatibilidade com cache

*Desde a versão 1.1.0.*

Um cache de página armazena o HTML que o seu servidor gerou para quem fez a primeira solicitação. Quando os preços são convertidos no servidor, isso significa que a moeda do primeiro visitante é a que todos os visitantes seguintes recebem.

O **modo de compatibilidade com cache**, ativado por padrão, evita isso: para visitantes não conectados, todas as páginas do front-end, exceto as de carrinho, finalização de compra e conta — incluindo as páginas da loja, de categoria e de produto —, são sempre renderizadas na sua **moeda base**, de modo que a mesma página em cache fica correta para todos. Em seguida, o navegador converte os preços exibidos, após o carregamento da página, por meio de uma requisição a este plugin. Se um tema ou plugin definir a constante de carrinho do WooCommerce em todas as páginas, isso deixa de se aplicar — o plugin avisa você no painel; consulte as [Perguntas frequentes](/docs/faq).

Essa divisão é proposital: apenas os preços *exibidos* são convertidos no navegador. Carrinho, finalização de compra, totais de pedidos, e-mails de pedidos e a API REST do WooCommerce são sempre calculados no servidor, na moeda que o cliente realmente escolheu — assim, o valor cobrado não pode ser alterado a partir do navegador.

| Configuração | O que faz |
|---|---|
| **Armazenar páginas em cache na moeda base** | Desativar esta opção faz os preços voltarem a ser convertidos no servidor, como antes da versão 1.1.0 — o que não funciona bem com um plugin de cache de página. Carrinho, finalização de compra e totais de pedidos são sempre convertidos no servidor em qualquer caso. |

Desativar o modo não restaura exatamente o comportamento da versão 1.0.0 — as correções do painel, da API REST e das tarefas agendadas continuam ativas nos dois modos.

## O que acontece quando o plugin é removido

*Desde a versão 1.3.0.*

| Configuração | O que faz |
|---|---|
| **Excluir todos os dados quando o plugin for removido** | Desativada por padrão. Se continuar desativada, suas configurações e a moeda e a taxa de câmbio registradas em cada pedido permanecem intactas quando o plugin é excluído. |

Esses registros por pedido são a única base do histórico de vendas em várias moedas e não podem ser
reconstruídos depois, e é por isso que a opção destrutiva é aquela que você precisa escolher
conscientemente, e não a que acontece por padrão. Desativar o plugin nunca exclui
nada; somente excluí-lo faz isso, e apenas com esta opção ativada.

Em uma rede multisite, a opção apaga os dados do site do qual o plugin é removido.

As perguntas frequentes completas estão na página [Perguntas frequentes](/docs/faq); a lista completa de limitações conhecidas está
na página [Limitações conhecidas](/docs/known-limits).
