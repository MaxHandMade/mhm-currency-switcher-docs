---
sidebar_position: 2
title: "Instalação"
slug: /installation
---

# Instalação e requisitos

## Requisitos

| Requisito | Versão mínima |
|---|---|
| WordPress | 7.0 |
| PHP | 8.2 |
| WooCommerce | 11.1 |

Com uma versão mais antiga do WordPress ou do PHP, o WordPress não instala a atualização e sua versão atual continua funcionando. Com uma versão mais antiga do WooCommerce, atualize o WooCommerce antes deste plugin.

Esta é a única página deste site que informa essas versões mínimas — consulte-as aqui, não em outro lugar.

## Instalar o plugin

1. Envie a pasta `mhm-currency-switcher` para `/wp-content/plugins/` ou instale o plugin diretamente pela tela de plugins do WordPress.
2. Ative-o no menu **Plugins**.
3. Verifique se o WooCommerce está instalado e ativo — sem ele o plugin não faz nada e exibe um aviso no painel informando isso.
4. Acesse **WooCommerce > MHM Currency**.

Você precisa da capacidade `manage_woocommerce` para ver a tela de configurações (as funções Gerente de loja e Administrador a têm por padrão).

## O que você encontra logo após a ativação

- **A lista de moedas começa vazia.** Nenhuma moeda vem pré-adicionada; você adiciona as que quiser.
- A detecção por geolocalização começa **desativada** (desde a 2.2.0). Descobrir o país de um visitante pelo endereço IP é tratamento de dados, por isso fica a seu critério ativá-la deliberadamente. Lojas que atualizam mantêm o que já haviam escolhido.
- A aparência do seletor começa com estes padrões: bandeira **ativada**, símbolo **ativado**, código **ativado**, nome da moeda **desativado**, tamanho **Médio**.
- O modo de compatibilidade com cache começa **ativado** — veja em [Configurações avançadas](/docs/advanced-settings) o que ele faz.

A moeda base da sua loja sempre vem das configurações do próprio WooCommerce (**WooCommerce > Configurações > Geral > Opções de moeda**). Não é possível adicionar a moeda base à lista de moedas do plugin — ela já é o ponto de partida da conversão.

## As cinco abas de configurações

| Aba | O que contém |
|---|---|
| **Gerenciar moedas** | A lista de moedas: taxa, acréscimo, arredondamento, ordenação |
| **Opções de exibição** | A aparência do seletor e o widget de preço do produto |
| **Avançado** | Geolocalização, o agendamento da atualização automática das taxas e a compatibilidade com cache |
| **Como usar** | Trechos prontos para copiar para cada lugar do site onde o seletor pode ser colocado |
| **Sobre** | A versão do plugin, com links para a documentação, o suporte e o código-fonte |

Alterações não salvas exibem uma barra no topo da tela. **Salvar alterações** aparece tanto nessa barra quanto no final da página e salva todas as abas em uma única requisição.

## Idiomas {/* #languages */}

O plugin vem em inglês, turco, alemão, espanhol, francês, italiano, português do Brasil, holandês e polonês e, em um site em um desses idiomas, todo o plugin aparece nesse idioma em todas as versões do WordPress compatíveis (7.0 e posteriores). Quando o WordPress.org tem um pacote de idioma para o seu idioma, o pacote tem prioridade, e a tradução do próprio plugin preenche qualquer texto que o pacote ainda não tenha. As traduções para outros idiomas são feitas em [translate.wordpress.org](https://translate.wordpress.org/projects/wp-plugins/mhm-currency-switcher/), onde qualquer pessoa com uma conta no WordPress.org pode contribuir.

As perguntas frequentes completas estão na página de [Perguntas frequentes](/docs/faq); a lista completa de limitações conhecidas está
na página [Limitações conhecidas](/docs/known-limits).
