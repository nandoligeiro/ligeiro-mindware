# 11 — Batch Processing

Fonte: DDIA, 2ª ed., pp. 451–486. Use entradas delimitadas e transformações reproduzíveis para recomputar resultados com recuperação previsível.

## Modelo operacional

Um batch recebe um dataset finito e produz saídas. A propriedade útil não é apenas “rodar à noite”, mas poder identificar entrada, código e resultado. Uma consulta interativa, um serviço e um batch têm expectativas diferentes de resposta e conclusão.

Separe três camadas:

1. **Storage:** onde residem entradas, intermediários duráveis e saídas.
2. **Orquestração:** dependências, agendamento, recursos, tentativas e conclusão.
3. **Computação:** operações e distribuição do trabalho entre tasks.

Um workflow orchestrator pode coordenar jobs sem executar seu processamento interno. O engine de batch precisa decidir como particionar tarefas, transferir dados e recuperar execuções falhas.

## Composição, MapReduce e dataflow

A composição de ferramentas Unix ilustra uma interface simples entre etapas: registros fluem por operações de seleção, ordenação e agregação. Sorting pode permitir agregação com memória limitada, em vez de manter todos os grupos em um mapa que não cabe em RAM.

MapReduce organiza map, shuffle e reduce. Dataflow engines permitem grafos mais gerais de operadores e podem evitar materializações ou etapas desnecessárias. SQL e DataFrame APIs descrevem transformações em nível mais alto; o plano físico continua determinando shuffle, joins e recursos.

Uma API declarativa não garante um plano barato. Inspecione cardinalidade, seletividade, tamanho de cada lado do join e distribuição das chaves, além da sintaxe do programa.

## Shuffle e joins

**Shuffle** redistribui registros por chave para que grupos compatíveis cheguem ao mesmo operador. Pode envolver rede, buffers, disco, sort e coordenação. Uma única chave popular pode transformar um reducer em gargalo mesmo com muitos workers.

| Estratégia | Quando considerar | Custo/condição |
|---|---|---|
| Sort-merge/repartition join | Dois lados grandes sem localização compatível | Redistribuição e ordenação |
| Broadcast/hash join | Um lado suficientemente pequeno | Memória e transmissão do lado pequeno para tasks |
| Join com dados coparticionados | Mesma chave e particionamento compatível | Preparação e manutenção dessa organização |

“Pequeno” significa caber com margem no contexto de execução, não apenas ser menor que a outra tabela. Considere múltiplas tasks por worker e overhead da representação em memória. Lidar com skew pode exigir dividir chaves pesadas e recombinar resultados, com cuidado para não alterar a semântica do join.

## Storage e publicação

Distributed filesystems tradicionalmente combinam grandes arquivos, blocos, replicação e metadados. Object stores oferecem outra interface e arquitetura, frequentemente separando storage e compute. Confirme semântica de operações e integração do engine; não transplante pressupostos de rename e commit de um filesystem para qualquer object store.

Para recomputar com segurança:

- fixe a versão/snapshot das entradas;
- versione código e parâmetros, inclusive dependências externas;
- evite efeitos colaterais não idempotentes em tasks que podem ser repetidas;
- mantenha saídas de tentativas em preparação até escolher resultados válidos;
- publique um dataset completo por um mecanismo compatível com o destino;
- preserve uma versão anterior quando reversão for requisito.

Não faça consumidores lerem uma pasta em que metade das saídas já foi sobrescrita. A publicação precisa de um protocolo de commit, manifest, troca de versão ou mecanismo equivalente do sistema empregado.

## Exemplo reconstruído: enriquecer atividade com perfis

Uma tabela de eventos contém `user_id`; outra contém perfis.

1. Defina qual versão do perfil deve valer: estado de um snapshot ou estado no momento de cada evento. Um join simples com perfis atuais não resolve automaticamente a segunda opção.
2. Se perfis couberem em memória por task, compare broadcast join.
3. Se ambos forem grandes, particione por `user_id` e faça join após shuffle.
4. Meça usuários dominantes e registros de perfil duplicados: estes podem multiplicar resultados.
5. Faça uma task falhar após escrever parte da saída. A nova tentativa não deve duplicar dados publicados nem expor saída incompleta.
6. Compare contagens, chaves sem correspondência e invariantes do resultado antes de apontar consumidores à versão nova.

Evite um lookup remoto por evento como primeira opção: ele pode transferir a carga inteira para um serviço de perfis e tornar o batch dependente da sua disponibilidade e das mudanças do dado durante a execução.

## Usos e limites

Batch serve para ETL, analytics, preparação de dados de ML e construção de datasets para serving. Bulk-load de arquivos gerados pode ser mais eficiente que milhões de writes individuais, mas precisa respeitar o protocolo do destino e lidar com mudanças posteriores à captura da entrada.

Entregue fronteira da entrada, DAG, estratégia de join, custo dominante, comportamento de retries e publicação. Teste reexecução com a mesma entrada e recuperação de task, sem confundir reprodutibilidade do cálculo com determinismo de todos os serviços externos. Continue em [cap. 12](ch12-stream-processing.md) para entradas sem fim e [cap. 13](ch13-streaming-systems.md) para backfill e migração de views.
