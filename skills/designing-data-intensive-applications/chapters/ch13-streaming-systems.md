# 13 — A Philosophy of Streaming Systems

Fonte: DDIA, 2ª ed., pp. 539–584. Componha sistemas especializados por dataflow sem perder autoridade, capacidade de reconstrução ou integridade.

## Unbundling databases

Um banco mantém internamente índices, logs e materialized views. Quando a aplicação usa um banco, busca, cache e analytics especializados, parte desse trabalho de integração passa para a arquitetura da aplicação.

Não basta conectar ferramentas. Declare um dataset canônico, transformações e direção de fluxo. Evite writes independentes do mesmo fato em duas fontes que depois precisam adivinhar qual está certa. Derivações assíncronas podem desacoplar disponibilidade e permitir especialização, mas adicionam progresso, atraso, replay e reparo.

O foco é **derivar dados de outros dados**, não maximizar o número de componentes. Uma transação dentro de um banco adequado pode ser a solução mais simples quando atende ao workload e às invariantes.

## Batch e stream para evolução

Stream propaga mudanças recentes; batch reprocessa histórico para construir novas representações. São capacidades complementares. Um mesmo engine pode suportar as duas, mas isso não elimina as diferenças entre entrada delimitada e eventos atrasados sem fim.

Mantenha views antiga e nova lado a lado durante uma mudança relevante. Reconstrua a nova, faça-a alcançar mudanças recentes e direcione leituras gradualmente após validação. Versione código de transformação e destino. Um replay sobre o destino ativo pode reaplicar efeitos ou misturar semânticas de versões.

Antes de prometer rebuild, confira se existem fonte, schemas, eventos de exclusão, dependências históricas e capacidade computacional. Retenção curta ou compaction pode permitir reconstruir estado atual sem recuperar toda a história exigida por uma nova transformação.

## Timeliness e integrity

| Propriedade | Violação | Resposta adequada |
|---|---|---|
| Timeliness | Usuário observa estado antigo | Esperar progresso, expor pendência ou escolher leitura mais atual |
| Integrity | Perda, duplicação de efeito ou contradição persistente | Detectar, corrigir/reprocessar e impedir repetição |

Um saldo exibido com atraso é diferente de um saldo que não corresponde ao histórico de lançamentos. Não use consistência eventual como justificativa para corrupção. Derivações corretas podem preservar integridade com atraso; isso precisa de protocolo e condições explícitos.

## Correção ponta a ponta

Uma camada pode suprimir duplicatas dentro de sua fronteira e ainda repetir o efeito final. TCP não reconhece a mesma intenção após reconexão; transação de broker não identifica automaticamente duas submissões do usuário.

Carregue uma identidade estável da intenção até o recurso que materializa o efeito. Persista essa identidade com unicidade e decisão de resultado atomicamente com o efeito quando possível. Guarde o significado da operação: duas requisições diferentes não devem colidir numa chave de dedupe mal escolhida.

Se o efeito atravessa outro recurso, defina a estratégia daquele recurso: idempotência própria, protocolo transacional suportado ou reconciliação. Registrar “vou chamar” antes e “chamei” depois em um banco local não fecha sozinho a janela de crash durante a chamada externa.

## Constraints em processamento assíncrono

Unicidade forte exige decidir entre pedidos conflitantes. Um log por chave pode ordenar os pedidos e um processador decidir deterministicamente; o cliente deve distinguir “pedido aceito no log” de “reserva aprovada”. O log e o estado de decisão precisam sobreviver e recuperar conforme o contrato.

Se o negócio permite assumir um risco e compensar depois, modele isso explicitamente. Compensação é nova ação de negócio, não rollback mágico. Para estoque ou recurso escasso, não adote “apologize later” sem que essa seja a política aceita. Se é preciso rejeitar imediatamente toda violação, a coordenação correspondente não pode ser removida por terminologia.

## Exemplo reconstruído: nova view de saldo

Uma aplicação deriva saldos de eventos de transferência.

1. Fixe a versão e a fronteira da entrada para construir `balance_v2`.
2. Deduplicate pela identidade da transferência conforme a fronteira de efeitos; diferencie linhas de débito/crédito quando necessário ao modelo.
3. Capture e aplique mudanças posteriores à fronteira sem lacunas; controle overlap com o snapshot.
4. Compare invariantes, por exemplo conservação dos valores no conjunto fechado de contas e correspondência entre lançamentos e agregado.
5. Espere o progresso necessário, valide uma amostra e desloque consultas gradualmente.
6. Mantenha reversão para `balance_v1` enquanto o contrato exigir e enquanto ela ainda estiver sendo mantida corretamente.

Uma transformação rápida mas com eventos perdidos não pode ser validada apenas por lag baixo. E um evento aplicado duas vezes não se corrige simplesmente esperando o consumer alcançar o fim.

## Trust, but verify

Use auditoria, reconciliação e checagens de invariantes para detectar erros que atravessam camadas. Estruturas verificáveis ajudam a evidenciar alterações, mas não provam que a entrada original era verdadeira ou que a regra de negócio era correta.

Entregue lineage, identidade, fronteira de commit, método de rebuild, política de freshness e evidência de integridade. Para mecânica de batch/stream, [cap. 11](ch11-batch-processing.md) e [cap. 12](ch12-stream-processing.md); para atomicidade, [cap. 8](ch08-transactions.md); para implicações de conservar histórico pessoal, [cap. 14](ch14-responsible-data.md).
