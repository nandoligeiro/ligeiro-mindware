# 12 — Stream Processing

Fonte: DDIA, 2ª ed., pp. 487–538. Trate streams como entradas sem fim, com progresso, estado, tempo e recuperação explícitos.

## Fila e log

Uma fila com ACK por mensagem favorece distribuição de tarefas e remoção após processamento. Um log retido permite consumidores independentes, posição por offset e replay. Produtos podem oferecer modalidades híbridas; escolha pela semântica exigida.

Ordering costuma ser por partição, não global. Na atribuição usual de uma partição a um consumer de um grupo, um evento lento pode bloquear progresso dessa partição. Grupos independentes podem ler o mesmo log em ritmos diferentes. Dimensione retenção para o atraso máximo e a reconstrução prometida, não só para o consumo normal.

## Banco, CDC e event sourcing

**CDC** captura mudanças do banco para alimentar índices, caches e outras projeções. **Event sourcing** mantém eventos de domínio como autoridade. Ambos podem fornecer streams, mas não têm o mesmo significado: “linha atualizada” e “pedido aprovado” não são contratos intercambiáveis.

Para iniciar um consumidor novo, combine snapshot e log com uma fronteira consistente. Sem essa ligação, uma mudança durante o snapshot pode se perder ou ser aplicada duas vezes. Trate deletes e evolução de schema tanto quanto inserts.

**Log compaction** pode preservar o estado mais recente por chave para reconstruir uma tabela. Não é promessa de manter todo o histórico de eventos. Retenção, tombstones e política do produto determinam quais reconstruções permanecem possíveis.

## Event time e processing time

- **Event time:** tempo atribuído ao acontecimento no domínio/fonte, com qualidade de timestamp a avaliar.
- **Processing time:** tempo em que um operador processa o evento.
- **Window:** regra que limita o conjunto temporal de uma operação; pode ser fixa, deslizante ou baseada em sessão conforme o problema.
- **Watermark (vocabulário operacional complementar):** indicação de progresso de event time, baseada nas hipóteses do sistema sobre eventos ainda por chegar; não é prova de inexistência de atrasados. A discussão de stragglers do capítulo orienta essa decisão; não confunda esse uso com watermarking de snapshots de CDC.

Se o consumer parar e depois recuperar backlog, contar por processing time pode produzir um pico que nunca ocorreu na origem. Event time evita esse artefato, mas exige tratar atraso, fora de ordem e relógios da fonte.

Defina quando emitir resultados preliminares e finais, por quanto tempo manter estado e o que fazer com eventos além desse limite: corrigir/retratar, encaminhar para reparo ou descartar de forma explícita. “A janela fechou” só tem significado junto com essa política. Não prometa completude para atraso ilimitado mantendo estado limitado.

## Três joins e suas perguntas

| Join | Estado necessário | Pergunta decisiva |
|---|---|---|
| Stream–stream | Eventos de ambos os lados em uma janela | Quanto esperar por correspondência e como tratar ausências? |
| Stream–table | Tabela/projeção para enriquecer eventos | Valor atual no processamento ou valor histórico no event time? |
| Table–table | Estado de duas tabelas e updates do resultado | Como cada mudança produz insert/update/delete da view? |

Semântica temporal de joins é parte do resultado, não detalhe do engine. Usar o perfil atual em replay pode mudar um enriquecimento que originalmente foi calculado com o perfil antigo. Preserve versões ou escolha explicitamente essa nova interpretação.

## Recuperação e exactly-once

Um processador stateful precisa relacionar posição de entrada, estado dos operadores e efeitos de saída. Checkpoints, microbatches, transações ou writes idempotentes podem preservar essa relação em fronteiras diferentes.

Se o offset avança sem persistir o estado, pode haver perda de efeito. Se o efeito persiste e o offset não, haverá repetição. Se o sink está fora do protocolo, a garantia do engine não o cobre automaticamente. Registre request/event ID durável e aplique deduplicação atomicamente com o efeito quando essa for a estratégia escolhida.

Estado local com snapshots ou changelog pode recuperar rápido sem um lookup remoto para cada evento. Recomputar só pelo log pode ser viável para estado pequeno ou janelas curtas; para grandes estados, compare tempo de replay, restore e retenção. Um checkpoint só é útil se puder ser restaurado junto da entrada correspondente.

## Exemplo reconstruído: busca e clique

Para medir click-through rate, há eventos de busca e clique com uma identidade de correlação. Reconstrução didática do caso do capítulo:

1. Retenha buscas e cliques em estado indexado pela identidade e janela.
2. Aceite que o clique chegue antes da busca por atraso de rede.
3. Emita correspondência quando ambos existirem; após o horizonte escolhido, classifique buscas sem clique segundo a política.
4. Se chegar um clique tardio, corrija o agregado ou registre-o fora da janela, conforme contrato explícito.
5. Deduplique redelivery e recupere o estado após crash.

Enviar o conteúdo da busca apenas dentro do clique não permite contar buscas nunca clicadas; muda o denominador e produz uma métrica diferente.

## Evidência e conexões

Teste eventos duplicados, fora de ordem, atrasados, deletes, reinício entre efeito e checkpoint e replay com schema antigo. Compare resultado batch de referência para uma entrada delimitada quando as semânticas forem compatíveis. Observe consumer lag, atraso de event time, tamanho de estado e restore time separadamente. Continue em [cap. 5](ch05-encoding-evolution.md) para contratos e [cap. 13](ch13-streaming-systems.md) para correção ponta a ponta.
