# 7 — Sharding

Fonte: DDIA, 2ª ed., pp. 251–276. Escolha uma distribuição que equilibre **dados e trabalho**, mantendo operações relevantes localizadas.

## Quando dividir

Sharding divide o dataset entre nós; replicação mantém cópias. As duas técnicas podem ser combinadas. Adicionar réplicas não distribui automaticamente writes de um único líder, e dividir em shards não oferece redundância sozinho.

Antes de dividir, identifique o limite atual: espaço, CPU, I/O, throughput, isolamento ou geografia. Considere custo de consultas distribuídas, operações cross-shard, rebalancing, roteamento e suporte operacional. Quando a carga cabe em um nó, esse custo pode não se justificar.

## Range, hash e chaves compostas

| Escolha | Favorece | Risco |
|---|---|---|
| Key range | Range scans e localidade por ordem | Intervalos populares ou inserções sequenciais concentram writes |
| Hash da chave | Distribuição mais uniforme de muitas chaves | Perde ordenação global; ranges podem consultar muitos shards |
| Prefixo particionado + sufixo ordenado | Consultas locais por entidade/tenant e intervalo | Prefixo muito popular permanece hot |

Hash não divide o trabalho de uma única chave. Um post viral, conta enorme ou tenant dominante continua concentrado se todos os acessos chegam à mesma partição lógica. Compare medir carga por shard com medir distribuição de bytes: ambas importam.

Salting pode distribuir uma hot key de forma deliberada, por exemplo em contadores. Isso transfere custo para leitura/agregação e pode comprometer a atomicidade necessária ao negócio. Não aplique salting a uma invariante indivisível sem um protocolo que preserve seu significado.

## Multitenancy e cells

Particionar por tenant favorece isolamento de recursos, backup/restore individual, localização e migração progressiva. Uma cell agrupa serviços e storage de um conjunto de tenants para limitar o alcance de falhas.

Separação física reduz algumas classes de risco, mas não substitui autorização. Tenants muito grandes podem exigir shards próprios ou subdivisão, enquanto pequenos podem compartilhar um shard. Registre como mover um tenant sem perder writes nem encaminhar leituras para uma versão errada.

Não prometa conformidade regulatória apenas porque a chave contém uma região. Cópias, logs, backups e derivações precisam seguir o requisito aplicável.

## Rebalancing e roteamento

Evite vincular diretamente `hash(key) mod número de nós` à topologia se adicionar um nó causar movimentação ampla. Prefira um mapeamento de partições lógicas a nós que permita mover subconjuntos, ou um esquema de consistent hashing apropriado. A estratégia deve especificar custos e limites de movimentação.

Shards podem ser criados em quantidade fixa, divididos dinamicamente ou redistribuídos conforme a implantação. Escolha com base em crescimento, overhead por shard e frequência de alterações. Durante a movimentação, proteja a fonte de saturação e preserve um protocolo claro de ownership.

Clientes podem conhecer o mapa, consultar um router ou aceitar encaminhamento entre nós. Informação de roteamento pode ficar velha. Defina atualização de mapa, retry, detecção de owner antigo e comportamento de operações em trânsito; um coordinator não elimina essas corridas.

## Índices secundários

- **Local:** acompanha os registros do shard primário. Writes do índice permanecem locais; consultas sem a partition key podem exigir scatter/gather.
- **Global:** particionado pelo valor indexado independentemente dos registros primários. Localizar IDs pode exigir poucos shards, mas buscar os registros ainda pode envolver vários. Writes podem atualizar vários shards.

Para global index, escolha atomicidade coordenada ou propagação assíncrona e especifique freshness. A busca por um valor único pode ter baixo fan-out de índice sem ter baixo fan-out no fetch de documentos.

## Exemplo reconstruído: pedidos por tenant e horário

Considere consultas frequentes por tenant e intervalo temporal. Uma chave lógica `(tenant_id, created_at, order_id)` pode manter os pedidos de um tenant ordenados.

1. Se o tenant determina o shard, o intervalo de tempo pode ser atendido localmente.
2. Um tenant dominante ainda pode ultrapassar a capacidade desse shard.
3. Dividir também por bucket temporal distribui dados históricos, mas o bucket atual ainda recebe o pico de writes.
4. Um sufixo de distribuição adicional pode aliviar o pico ao custo de consultar e mesclar vários grupos.
5. Uma consulta global por status exige outro caminho: scatter/gather, índice global ou projeção analítica.

Escolha conforme o workload; não anuncie uma chave “balanceada” sem medir a cauda por tenant, tempo e operação.

## Evidência e conexões

Compare distribuição de bytes, operações, CPU e p99 por shard. Simule hot key e movimentação concorrente com escrita. Demonstre roteamento correto e recuperação de movimento interrompido. Para garantias cross-shard, leia [cap. 8](ch08-transactions.md); para propriedade do owner, [cap. 9](ch09-distributed-failures.md); para shuffle e joins, [cap. 11](ch11-batch-processing.md).
