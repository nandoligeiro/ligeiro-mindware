# 4 — Storage and Retrieval

Fonte: DDIA, 2ª ed., pp. 115–160. Relacione access paths ao trabalho físico de ler, escrever, compactar e recuperar.

## Comece pelo workload

Separe point lookup, range scan, atualização de registros e grandes agregações. Estime tamanho do conjunto ativo, seletividade, frequência de atualização, distribuição de chaves e memória disponível. Um índice acelera alguns acessos e adiciona escrita, espaço e manutenção; não é uma melhoria gratuita.

## LSM-trees e B-trees

No armazenamento log-structured, writes são acumulados em uma estrutura em memória e persistidos em segmentos ordenados, como SSTables. Compaction combina segmentos e remove versões obsoletas. Um WAL pode proteger dados ainda não descarregados; não confunda esse log de recuperação com a organização dos arquivos de dados.

B-trees organizam páginas de tamanho limitado, com caminhos ordenados até chaves e valores. Atualizações modificam páginas e podem exigir splits. Recuperação após crash depende de mecanismos como WAL, não apenas da existência da árvore.

| Dimensão | LSM | B-tree |
|---|---|---|
| Escrita | Favorece lotes e acessos sequenciais; compaction reescreve dados | Pode modificar páginas dispersas e registrar WAL |
| Leitura pontual | Pode consultar múltiplos segmentos; Bloom filters ajudam | Caminho pelas páginas da árvore, frequentemente cacheado |
| Range scan | Faz merge de segmentos ordenados | Usa ordenação da árvore/páginas |
| Espaço | Segmentos antigos convivem durante compaction | Ocupação das páginas e fragmentação importam |
| Latência de cauda | Flush/compaction e write stalls podem interferir | Splits, locks, cache misses e I/O podem interferir |

Use “LSM tende a favorecer writes; B-tree tende a favorecer reads” como hipótese inicial. Hardware, compressão, caching, compaction e workload podem alterar o resultado. Meça read amplification, write amplification e space amplification junto com percentis.

**Bloom filter** responde “definitivamente ausente” ou “talvez presente”. Reduz leituras desnecessárias em point lookups; não retorna o registro, não elimina falsos positivos e não resolve range scan genericamente. **Tombstones** representam exclusões e precisam sobreviver pelo tempo necessário para impedir ressurreição de valores antigos.

Índices multicoluna dependem da ordem e da consulta. Cobrir uma consulta no índice pode evitar buscar o registro base, aumentando tamanho e custo de atualização. Não conclua que dois índices simples equivalem a qualquer índice composto.

## Analytics e processamento vetorizado

Em varreduras grandes de poucas colunas, layout colunar reduz bytes lidos e facilita compressão. A ordenação e os padrões dos valores influenciam compressão e pruning. É diferente de apenas criar um índice sobre linhas.

Dois caminhos de execução reduzem overhead de CPU:

- **Query compilation:** gerar e compilar código especializado para uma consulta ou partes dela.
- **Vectorized execution:** operadores processam lotes de valores por vez, aproveitando localidade e, quando possível, SIMD.

Nenhum dos dois é a busca por embeddings. “Vector” em execução vetorizada descreve lotes de processamento; em semantic search descreve coordenadas num espaço aprendido.

Materialized views armazenam resultados precomputados. São úteis para padrões repetidos de consulta, ao custo de refresh, espaço, freshness e possibilidade de inconsistência. Uma virtual view apenas representa uma consulta; não implica resultado persistido.

## Full-text e busca vetorial

Use inverted indexes para mapear termos a documentos. Para similaridade de embeddings, compare:

- **Flat:** examina os vetores; referência útil para qualidade e custo de busca exata.
- **IVF:** limita busca a grupos; mais probes tende a aumentar recall e trabalho.
- **HNSW:** navega um grafo hierárquico de proximidade; aproxima resultados com trade-offs de busca, memória e construção.

Semântica é aproximada em dois níveis possíveis: o embedding representa similaridade aprendida, e o índice ANN pode deixar de encontrar o vizinho exato. Avalie qualidade com consultas relevantes e um baseline adequado; distância pequena não comprova verdade factual.

## Exemplo reconstruído: separar venda e relatório

Um sistema atualiza itens de pedido por ID e produz diariamente totais por produto e região.

1. Para alterar um pedido, point lookups e pequenas transações favorecem organização OLTP.
2. Para somar vendas, uma representação colunar pode ler somente produto, região e valor, evitando carregar descrições e outros campos.
3. Uma projeção analítica evita que grandes scans concorram com a operação interativa, mas introduz propagação e freshness.
4. Um agregado materializado reduz ainda mais consultas recorrentes, mas precisa tratar correções e atualizações dos pedidos de origem.
5. Antes de criar um segundo sistema, compare essa separação com o banco atual usando volume, plano e objetivos reais.

## Verificação e conexões

Teste carga sustentada que atravesse ciclos de compaction, dataset maior que o cache quando representativo e distribuição real de chaves. Observe bytes lidos/escritos, espaço temporário, stalls e cauda; não apenas throughput inicial em memória. Para evolução de dados, leia [cap. 5](ch05-encoding-evolution.md); para capacidade por shard, [cap. 7](ch07-sharding.md); para manutenção de views, [cap. 13](ch13-streaming-systems.md).
