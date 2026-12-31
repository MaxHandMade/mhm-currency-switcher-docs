---
sidebar_position: 14
title: "Limitações conhecidas"
slug: /known-limits
---

# Limitações conhecidas

Estas são consequências de como o plugin funciona, não defeitos. Elas estão listadas aqui para que você possa decidir com conhecimento de causa.

## Modo de compatibilidade com cache

### Desativar o modo não restaura exatamente o comportamento da versão 1.0.0

Três correções ficam acima da configuração e permanecem ativas com o modo ligado ou desligado: os preços não são mais convertidos nas telas do painel administrativo nem no AJAX do painel (o que antes gravava um preço convertido em um item de linha do pedido), as leituras REST de `wc/v3` ficam fixadas na moeda base, e as tarefas agendadas e o WP-CLI não convertem mais. Desativar o modo restaura o comportamento de *exibição* da versão 1.0.0 — preços convertidos no servidor — e nada mais.

*Desde a versão 1.1.0.* Se uma dessas regras estiver errada para um contexto de terceiros que o plugin não consegue enxergar, o filtro `mhmcs_should_convert` é a saída. Ele recebe a decisão e o ramo que a produziu — um de `force`, `admin`, `rest`, `cron_cli`, `cache_compat_off`, `money`, `logged_in`, `pre_wp`, `display` — e retornar `true` converte, enquanto `false` mantém a moeda base. Depois que uma requisição se decide pela conversão, o filtro não é consultado novamente para essa requisição: reabrir a resposta no meio da renderização era o que antes permitia que uma página exibisse preços na moeda base enquanto o checkout via AJAX cobrava o valor convertido.

### Mecanismos de busca e rastreadores veem seus preços na moeda base

Com o modo ativado, a página que um rastreador obtém não passou pelo navegador, então ela contém preços na moeda base, assim como os dados de produto legíveis por máquina contidos nela. Veja a pergunta relacionada nas [Perguntas frequentes](/docs/faq); a divergência é intencional.

### Os preços convertidos substituem os da moeda base um instante depois que a página aparece

A página chega com seus preços na moeda base já na tela — nada fica oculto esperando o JavaScript — e o navegador troca pelos convertidos assim que sua requisição retorna, com cada preço fazendo uma transição suave de 200ms ao mudar. Em uma conexão lenta, o preço na moeda base fica legível por mais tempo antes da troca. Visitantes que pediram ao sistema movimento reduzido recebem a troca sem a transição.

### Com o JavaScript desativado, ou o endpoint inacessível, os preços na moeda base permanecem

Nada quebra e nenhum erro é exibido ao visitante — a página simplesmente mantém os preços na moeda base com que foi renderizada, e o motivo é registrado no console do navegador. O carrinho e o checkout não são afetados, porque nunca dependeram do navegador.

### Produtos variáveis fazem uma requisição extra, e alguns plugins de amostras perdem o preço

Em uma página que pode ser armazenada em cache, o plugin força o WooCommerce a buscar os preços das variações via AJAX, porque o JSON de variações que o WooCommerce incorporaria à página contém preços na moeda base que os próprios scripts dele escrevem diretamente na página. O custo é uma requisição quando um visitante escolhe uma variação, além de `data-product_variations` ficar como `false`: plugins de terceiros de amostras de cor ou tamanho que leem os preços desse JSON em vez de consultar o WooCommerce podem deixar de exibir um preço. Se você usa um plugin desse tipo, verifique um produto variável antes de colocar o site no ar.

### O minicarrinho depende dos fragmentos de carrinho do WooCommerce

Um minicarrinho é renderizado em todas as páginas, então não pode ser classificado por requisição. Ele é renderizado na moeda base e depois corrigido pela própria atualização de fragmentos de carrinho do WooCommerce, que é uma conversão feita no servidor. Se os fragmentos de carrinho estiverem desativados no seu site — alguns temas e plugins de otimização os removem da fila — o total do minicarrinho em cache permanece na moeda base enquanto o restante da página é convertido. O plugin monitora isso e avisa no painel administrativo quando acontece; um site sem minicarrinho nunca recebe esse aviso.

### Um carrinho ou checkout em uma página que o WooCommerce não conhece precisa ser excluído do seu cache

Os caches de página excluem automaticamente o carrinho e o checkout porque reconhecem as páginas que o WooCommerce atribuiu. Se você colocou um shortcode ou bloco de carrinho ou checkout em alguma outra página, exclua essa página você mesmo. Caso contrário, duas coisas dão errado: a decisão de conversão muda para "converter" no meio da renderização, então o restante da página é impresso já convertido e sem os marcadores que o navegador procura, e o carrinho e o checkout baseados em blocos incorporam seus valores na página como JSON durante a renderização. De qualquer forma, a moeda do primeiro visitante é o que o cache passa a entregar a todos. O conteúdo do carrinho é pessoal de qualquer maneira; uma página assim não deve ser armazenada em cache.

### `?currency=` multiplica as entradas do seu cache

Uma moeda pode ser solicitada na URL, e um cache trata cada URL distinta como uma entrada separada, então criar links para `?currency=EUR` e `?currency=GBP` armazena a mesma página mais de uma vez. O próprio seletor de moeda não gera essas URLs — ele grava um cookie e deixa o endereço como está. Em uma página em cache, ele converte os preços no lugar; na página do carrinho, para um visitante conectado ou com a compatibilidade com cache desativada, ele recarrega a página. De qualquer forma, a URL é aquela em que o visitante já estava, então nenhuma entrada extra de cache é criada.

Um link com `?currency=` também se aplica somente àquela visualização de página: ele propositalmente não define nenhum cookie, então a próxima página que o visitante abrir volta à sua moeda base, a menos que ele use o seletor de moeda. Isso não é um descuido — um link que fixasse uma moeda silenciosamente poderia exibir uma moeda no catálogo enquanto o carrinho, que lê o cookie, cobraria em outra. Se você quiser um link de campanha que persista, envie os visitantes para uma página que tenha o seletor de moeda em vez de depender do parâmetro.

### O WooCommerce Analytics soma moedas diferentes

Um pedido é armazenado na moeda em que o cliente pagou, e o WooCommerce Analytics exibe os valores de cada pedido na moeda da sua loja sem convertê-los de volta. Um pedido de 4.38 USD é contabilizado como 4.38 na sua moeda base, então, assim que você recebe pedidos em mais de uma moeda, os valores de receita no Analytics e os totais no painel do cliente na tela do pedido são somas de valores incompatíveis. Os pedidos em si estão corretos — cada um mantém sua própria moeda, seu total e a taxa de câmbio em que foi feito, e este plugin armazena essa taxa no pedido. São os relatórios agregados que não podem ser lidos como valores monetários. Nada neste plugin pode corrigir isso de fora; se você precisa de relatórios precisos em várias moedas, exporte os pedidos e converta-os usando a taxa registrada em cada um.

### Visitantes conectados são convertidos no servidor

Visitantes conectados seguem o caminho do servidor, o que está correto desde que seu cache faça o que quase todos fazem e nunca entregue páginas em cache a usuários conectados. Um cache de borda ou CDN configurado para armazenar em cache sem considerar cookies é a exceção, e nesse caso a página convertida de um visitante conectado pode ser armazenada e entregue a outros. Se você usa cache de borda, confirme que ele varia de acordo com o cookie de login.

## Alterar a moeda base da loja

Desde a versão 2.4.1, uma moeda cuja taxa pertence à moeda base anterior fica oculta até que sua taxa seja atualizada; veja [Quando a moeda base da sua loja muda](/docs/managing-currencies#base-currency-change). Dois casos escapam dessa verificação. Confira suas taxas você mesmo depois de qualquer um deles.

### Uma alteração feita quando o plugin não conseguia percebê-la

O plugin fica sabendo de uma alteração monitorando a configuração do WooCommerce e comparando cada taxa com a moeda base em relação à qual ela foi inserida ou sincronizada. Se a moeda base foi alterada enquanto o plugin estava inativo, ou por uma importação de banco de dados, e o plugin nunca havia salvo uma lista de moedas antes, não há com o que comparar e as taxas são tratadas como atuais.

### Taxas manuais inseridas antes da versão 2.4.1 {/* #manual-rates-before-241 */}

Uma taxa manual não guarda registro de sua moeda base, a menos que o plugin tenha visto a alteração. Se você alterou a moeda base enquanto usava a versão 2.4.0 e uma sincronização foi executada desde então, suas taxas manuais parecem atualizadas, embora tenham sido inseridas em relação à moeda base antiga. Abra **Gerenciar moedas** e verifique-as.
