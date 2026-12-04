# 5 — Encoding and Evolution

Fonte: DDIA, 2ª ed., pp. 161–196. Trate bytes persistidos e mensagens como contratos entre versões que coexistem.

## Nomeie writer e reader

Uma atualização de serviço não atualiza simultaneamente servidores, clientes, dados históricos e consumidores. Desenhe quem escreve cada formato e quem o lê, inclusive durante rollback e replay.

| Propriedade | Pergunta que precisa ter resposta |
|---|---|
| Backward compatibility | O reader novo lê dados escritos pelo writer antigo? |
| Forward compatibility | O reader antigo lê dados escritos pelo writer novo? |
| Preservação de informação | Um intermediário antigo consegue ler e regravar sem apagar campos novos? |
| Compatibilidade semântica | Os leitores atribuem o mesmo significado ao dado decodificado? |

Decodificar sem erro não prova equivalência. Alterar a unidade de um campo de centavos para reais preserva o tipo e pode corromper o significado.

## Escolha do formato

Serialização específica de linguagem pode acoplar dados a classes, versões e runtime, além de tornar decodificação de dados não confiáveis perigosa em algumas implementações. Use um contrato apropriado à fronteira, não o dump automático de um objeto como padrão universal.

JSON/XML oferecem legibilidade e interoperabilidade, mas tipos e representações numéricas exigem cuidado. Bytes, números grandes, ausência versus null e distinções de data/hora precisam de convenção explícita. “É JSON” não descreve um schema nem sua política de evolução.

**Protocol Buffers:** campos são identificados por tags numéricas. Preserve a identidade da tag ao evoluir e não reutilize a de um campo removido para outro significado. Campos novos devem ser compatíveis com a presença/ausência esperada pelos readers. Detalhes de unknown fields, enums e conversões JSON precisam ser confirmados no runtime usado.

**Avro:** a resolução compara o schema do writer com o do reader; o primeiro precisa ser conhecido exatamente para interpretar os bytes. Campos desconhecidos pelo reader podem ser ignorados. Campo esperado pelo reader e ausente no writer exige um default no schema do reader.

Para adicionar um campo e manter leitura dos registros antigos por leitores novos, o default precisa existir no schema novo. Para remover um campo e permitir que leitores antigos leiam dados novos, o reader antigo precisa já saber preencher a ausência. Um default não é uma substituição universal para null nem uma autorização para omitir qualquer campo na escrita.

Mantenha schemas históricos acessíveis pelo período de retenção/replay necessário. Um registry é uma opção de descoberta e validação, não prova de compatibilidade semântica de negócio.

## Modos de dataflow

- **Banco:** dados sobrevivem por mais tempo que o processo escritor. Versões concorrentes podem escrever no mesmo dataset; um serviço antigo pode sobrescrever campos que desconhece.
- **REST/RPC:** chamada remota tem rede, timeout e indisponibilidade. Não modele sua falha como chamada local. A evolução inclui request, response e comportamento.
- **Mensagens:** produtores e consumidores desacoplam tempo de execução, mas mensagens antigas permanecem; avalie schemas em replay, retenção e consumidores atrasados.
- **Durable execution/workflows:** o mecanismo persiste progresso e coordena tarefas para retomar execução. Isso muda a recuperação do fluxo, mas não remove a necessidade de tornar efeitos externos repetíveis ou reconciliáveis.

Não transforme a promessa “workflow durável” em “toda chamada externa executa uma vez”. Uma tarefa pode ter produzido efeito antes de a confirmação ser registrada; a fronteira da garantia continua importante.

## Exemplo reconstruído: adicionar moeda

Um evento antigo guarda `amount_minor`; o novo acrescenta `currency`.

1. Verifique se todo registro histórico tem a mesma moeda. Se não, inventar um default produz valores semanticamente incorretos.
2. Em Avro, um reader novo pode usar um default para ler writers antigos somente se esse default corresponder ao contrato histórico.
3. Um reader antigo pode ignorar o campo novo, mas isso só é seguro se continuar interpretando o valor corretamente. Aceitar múltiplas moedas enquanto ele pressupõe uma única moeda quebra semântica mesmo que o decode funcione.
4. Prepare leitores, depois writers, conforme a matriz necessária; mantenha rollback coerente com dados novos.
5. Teste um intermediário antigo que regrava o evento e o replay de eventos anteriores à migração.

O resultado é um plano de versões e significado, não só uma alteração de schema aprovada por ferramenta.

## Anti-padrões e evidência

Evite upgrade simultâneo obrigatório sem necessidade, reutilizar tags, apagar schemas históricos ou assumir que “optional” e “nullable” são sinônimos em todos os formatos. Evite migrar dados apenas em memória do reader e esquecer como serão regravados.

Entregue uma matriz `writer antigo/novo × reader antigo/novo`, exemplos codificados e decodificados, testes semânticos e caminho de rollback. Inclua dado histórico, campos desconhecidos e valores de fronteira. Continue no [cap. 6](ch06-replication.md) para versões propagadas e no [cap. 12](ch12-stream-processing.md) para replay e CDC.
