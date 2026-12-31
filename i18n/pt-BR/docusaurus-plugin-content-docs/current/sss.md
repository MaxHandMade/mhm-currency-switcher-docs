---
sidebar_position: 13
title: "Perguntas frequentes"
slug: /faq
---

# Perguntas frequentes

Esta página reúne as perguntas frequentes do readme.txt do plugin com algumas perguntas específicas para os leitores deste guia. Quando uma pergunta aparece nos dois lugares, a resposta do readme é a usada aqui — o readme.txt é a fonte oficial.

### Quantas moedas posso adicionar?

Quantas a sua loja precisar — todas as moedas que o WooCommerce oferece podem ser ativadas, e nada é reservado para uma versão paga. A API REST recusa uma requisição que traga mais de 500 linhas de moedas; isso é uma proteção contra cargas grandes demais e fica bem acima da quantidade de códigos que o próprio WooCommerce oferece, então o painel não consegue alcançar esse número. O único lugar em que um limite fica visível para o usuário é o widget de preço do produto: a aba **Opções de exibição** permite mostrar no máximo 5 moedas ali ao mesmo tempo.

### Como as taxas de câmbio são obtidas?

As taxas de câmbio são obtidas da ExchangeRate-API em tempo real, sob demanda ou em um agendamento que você configura (a cada hora, duas vezes ao dia, diariamente ou somente manual), para que suas taxas fiquem atualizadas sem intervenção manual.

Se essa fonte não puder ser acessada, o plugin tenta uma alternativa — o feed diário de referência do Banco Central Europeu — antes de desistir e manter as taxas que você já tem. As duas fontes, com seus termos, são indicadas na página [Gerenciando moedas](/docs/managing-currencies). Se a sua rede bloquear a alternativa, o filtro `mhmcs_fallback_rates_url` pode apontá-la para outro lugar; desde a versão 2.1.0, o argumento de origem do filtro é sempre `ecb`, porque a cadeia tem uma única alternativa.

As taxas obtidas ficam em cache por 1 dia, e esse cache serve apenas para a exibição de preços que os clientes veem — uma sincronização sempre o ignora e vai direto à fonte, seja quando você clica em **Sincronizar taxas**, executa o comando do WP-CLI ou deixa a tarefa agendada ser executada.

### Quais são os shortcodes?

`[mhmcs_currency_switcher]` exibe o menu suspenso de moedas. Ele aceita um atributo, `size`, que pode ser `small`, `medium` ou `large`; omita-o para usar o tamanho salvo em Opções de exibição.

`[mhmcs_currency_prices]` exibe o mesmo preço do produto em várias moedas. Todos os seus atributos são opcionais:

- `currencies` — códigos separados por vírgula, por exemplo `currencies="USD,EUR"`. Sem ele, são usadas as moedas escolhidas em Opções de exibição. Códigos que você não configurou como moedas são ignorados.
- `product_id` — mostra o preço de um produto específico em vez do produto que está sendo visualizado.
- `price` — mostra o preço de um valor específico em vez do valor de um produto.
- `show_flags` — `true` ou `false`, substituindo a configuração salva em Opções de exibição.

Os dois também estão disponíveis como widgets do Elementor. Consulte [Posicionando o seletor](/docs/placing-the-switcher) para ver o histórico de renomeação dos shortcodes e todas as formas de adicioná-los ao seu site.

### Posso definir um preço fixo para um produto específico?

Sim. Use a aba **Preços em moedas** na tela de edição do produto — consulte [Preços fixos por produto](/docs/fixed-prices) para mais detalhes. Uma coisa que vale saber: um preço fixo é armazenado por produto e moeda, não por tipo de preço, então o mesmo valor é usado para o preço normal e para o preço promocional. Um produto que está em promoção na sua moeda base aparece como fora de promoção em uma moeda à qual você atribuiu um preço fixo. Se quiser que a promoção valha também nessa moeda, deixe-a seguir a taxa de câmbio em vez de fixar o preço.

### O plugin é compatível com o HPOS do WooCommerce?

Sim. O MHM Currency Switcher oferece suporte completo ao High-Performance Order Storage (HPOS / Custom Order Tables) do WooCommerce.

### Em qual moeda os pedidos são registrados?

Na moeda que o cliente estava usando quando fez o pedido. O pedido armazena o código da moeda, a taxa de câmbio aplicada e a moeda base da sua loja naquele momento. É esse registro que permite exportar os pedidos e recalculá-los corretamente com suas próprias taxas, mesmo que o WooCommerce Analytics some pedidos feitos em moedas diferentes em um único total enganoso.

### Remover uma moeda exclui os dados dela?

Não. Tirar uma moeda da lista apenas a remove da sua configuração. Pedidos já feitos nessa moeda, e a taxa de câmbio registrada neles, não são afetados.

### Existe um limite de quantas vezes o endpoint de conversão pode ser chamado?

Sim. Quando o modo de compatibilidade com cache está ativado, os preços em páginas em cache são convertidos por meio de um endpoint REST público, e um mesmo endereço pode chamá-lo 120 vezes por minuto por padrão. A navegação comum fica muito longe disso — uma página faz uma requisição. Se a sua loja estiver atrás de um proxy reverso ou de uma CDN que faz todos os visitantes parecerem o mesmo endereço, aumente ou desative o limite com o filtro `mhmcs_convert_rate_limit`. Observe que o endereço é lido dos cabeçalhos de proxy repassados pelo WooCommerce, nos quais ele confia incondicionalmente e que podem ser falsificados; o limite contém excessos acidentais, não um atacante determinado.

### Vejo um aviso de que a compatibilidade com cache não está sendo aplicada. O que é isso?

Alguns temas e plugins definem a constante de carrinho do WooCommerce em todas as páginas, geralmente para mostrar o total do carrinho no cabeçalho. Quando isso acontece, o plugin trata todas as páginas como finalização de compra — o dinheiro do cliente está em jogo — e converte os preços no servidor, que é exatamente o que o modo de compatibilidade com cache existe para evitar. Nada parece errado no site: os preços continuam corretos para quem carrega a página primeiro, e então um cache de página pode servir a moeda dessa pessoa para todos os outros. Como não há sintoma visível, o plugin avisa no painel administrativo.

**Qual página ele indica.** O aviso indica a primeira página em que o problema foi detectado (apenas o caminho, sem query string) e continua indicando essa página enquanto o problema persistir, mesmo quando outras páginas apresentam o mesmo problema. Uma visita à página real do carrinho ou de finalização de compra não conta em nenhum sentido: lá a constante é definida legitimamente.

**Quando ele desaparece.** Quando essa mesma página voltar a ser renderizada normalmente, quando essa página deixar de existir (uma requisição para ela retornar "não encontrado") ou assim que você salvar com a compatibilidade com cache desativada. Uma cópia servida pelo seu cache de página nunca chega à verificação do plugin no servidor, então limpe o cache depois de corrigir o tema.

**Quem o vê e onde.** Ele é mostrado apenas para usuários que podem gerenciar o WooCommerce, e somente em três telas: a página de configurações deste plugin, **WooCommerce > Configurações** e **WooCommerce > Status**.

**Adiando o aviso.** **Adiar até que isso mude** oculta o aviso apenas para você — outros usuários que podem gerenciar o WooCommerce continuam vendo — até que o aviso desapareça. Se o problema voltar depois disso, o aviso é exibido novamente, mesmo na mesma página.

### Vejo um aviso de que o minicarrinho está preso na moeda base. O que é isso?

Em uma página que é armazenada em cache, o minicarrinho é gerado na sua moeda base e depois atualizado pelo script `wc-cart-fragments` do WooCommerce. Essa atualização passa pelo servidor, que é onde a conversão acontece. Temas e plugins de otimização costumam remover o script para ganhar velocidade e, quando fazem isso, todos os outros preços da página são convertidos no navegador enquanto o total do minicarrinho fica na sua moeda base.

O aviso só aparece quando as quatro condições são verdadeiras: a compatibilidade com cache está ativada, a página é do tipo que é armazenado em cache (um visitante desconectado em uma página que não é a do carrinho, de finalização de compra ou da conta), um minicarrinho foi de fato renderizado e o WordPress não incluiu o script nessa página. Uma loja sem minicarrinho nunca o vê, mesmo que o script seja removido. Para corrigir, deixe o script carregar novamente ou remova o minicarrinho das páginas em cache.

Ele indica uma página, é mostrado às mesmas pessoas nas mesmas telas e é adiado da mesma forma que o aviso de compatibilidade com cache acima. Ele desaparece sozinho quando essa mesma página é renderizada para um visitante desconectado com o script carregado — ou, se você removeu o minicarrinho, para um visitante desconectado que tenha algo no carrinho — ou assim que você salvar com a compatibilidade com cache desativada. Navegar pela sua própria loja enquanto está conectado nunca o faz desaparecer, porque essa visualização não é a que um cache armazena; e em qualquer página em que a constante de carrinho esteja definida — o problema relatado pelo aviso acima — nenhuma renderização conta como armazenável em cache, então corrija esse primeiro. Assim como no outro aviso, limpe o cache de página depois da correção.

### Por que os dados estruturados mostram uma moeda diferente do preço na página?

Com a compatibilidade com cache ativada, a página é gerada na sua moeda base e o navegador converte os preços depois, então os dados do produto legíveis por máquina que um rastreador lê permanecem na moeda base. Isso é intencional e não é corrigido: fixar o contrário deixaria os dados em desacordo com a página justamente no caso em que hoje os dois concordam — com a compatibilidade com cache desativada, quando a página e os dados estruturados são ambos convertidos no servidor.

### A API REST do WooCommerce retorna preços convertidos?

Somente quando a requisição pede uma moeda: `?currency=EUR` em uma requisição de produto `wc/v3` converte `price`, `regular_price` e `sale_price` e adiciona um campo `currency_code`. Sem o parâmetro, a resposta fica fixada na sua moeda base, então o resultado nunca depende dos cookies de quem faz a chamada. Um preço fixo por produto tem prioridade sobre a taxa de câmbio aqui, exatamente como na página da loja.

Uma limitação conhecida: o campo `price_html` não é fixado da mesma forma. Ele não pode ser alcançado nesse estado por um cliente `wc/v3` comum — apenas por código que dispara uma requisição REST interna durante a renderização de uma página —, então nenhuma integração o vê, mas ele não é consistente com os três campos numéricos e fica registrado aqui em vez de omitido.

### Os preços não estão mudando — o que devo verificar?

1. Verifique se a moeda está **Ativa**.
2. Confirme que a taxa não é zero — com uma taxa zero, os preços não são convertidos.
3. Obtenha uma taxa atualizada com o botão **Sincronizar taxas**.
4. Limpe o cache do navegador (Ctrl+Shift+R).
5. Se você usa um plugin de cache de página, limpe o cache dele — a moeda selecionada é guardada em um cookie, então uma página em cache pode continuar mostrando uma moeda antiga.

### O que acontece com meus dados se eu excluir o plugin?

Por padrão, excluir o plugin mantém suas configurações, a configuração das moedas e a moeda e a taxa de câmbio registradas em cada pedido — a exclusão apenas limpa o que nunca deveria permanecer, como taxas em cache, tarefas agendadas e segredos armazenados por configurações que já foram removidas. Para que o plugin remova tudo, incluindo os dados de moeda dos pedidos (tanto nos metadados clássicos de pedidos quanto nas tabelas de pedidos de lojas que usam HPOS), ative **Excluir todos os dados quando o plugin for removido** em [Configurações avançadas](/docs/advanced-settings) antes de excluí-lo. Com essa opção desativada, seu histórico de vendas em várias moedas permanece mesmo depois que o plugin for removido.

Alguma dúvida não respondida aqui? Abra uma issue no
[GitHub](https://github.com/MaxHandMade/mhm-currency-switcher/issues).
