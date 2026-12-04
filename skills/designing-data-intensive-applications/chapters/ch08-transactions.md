# 8 — Transactions

Fonte: DDIA, 2ª ed., pp. 277–344. Selecione transações e isolamento a partir das anomalias que violam invariantes.

## Decomponha ACID

- **Atomicity:** agrupa efeitos em commit ou abort; não é sinônimo de acesso concorrente sem corrida.
- **Consistency:** no contexto ACID, é a preservação de invariantes da aplicação; banco e aplicação dividem a responsabilidade de expressá-las e mantê-las.
- **Isolation:** limita interferência entre operações concorrentes. O comportamento depende do nível e da implementação.
- **Durability:** define sobrevivência após commit dentro de um modelo de falha e configuração de persistência/replicação.

Não interprete o “C” de ACID como o mesmo conceito de consistência de réplicas ou de CAP. Uma transação local pode ser serializable e ainda ter o resultado observado tardiamente em uma projeção assíncrona.

## Identifique a anomalia por uma execução

| Anomalia | Interleaving relevante | Mecanismos a avaliar |
|---|---|---|
| Dirty read | Ler write que outra transação ainda pode abortar | Read committed ou garantia mais forte |
| Dirty write | Sobrescrever write de uma transação não concluída | Controle de conflito de escrita |
| Read skew | Ler partes de um estado em instantes incompatíveis | Snapshot consistente |
| Lost update | Dois read-modify-write; um apaga o efeito do outro | Update atômico, CAS, lock ou detecção/abort |
| Write skew | Decisões baseadas no mesmo predicado alteram linhas distintas | Serializable ou coordenação que cubra a invariante |
| Phantom | Outra transação muda o conjunto que satisfaz um predicado | Snapshot para leitura estável; proteção adicional para decisões de escrita |

Read committed impede dirty reads, mas não fornece um snapshot único para toda a transação. Snapshot isolation/MVCC permite leituras consistentes de versões anteriores; não transforma decisões sobre linhas distintas em uma execução serial. “Repeatable read” tem diferenças entre produtos; confirme a implementação antes de inferir proteção contra lost update.

Não confunda impedir um phantom visível na repetição de uma leitura com impedir write skew: o snapshot pode continuar mostrando o mesmo conjunto enquanto duas decisões incompatíveis são confirmadas.

## Escolha o mecanismo menos amplo que preserve a invariante

1. Se a alteração cabe em uma operação atômica, prefira expressá-la assim, em vez de ler e regravar na aplicação.
2. Para substituir estado, considere compare-and-set/versionamento com tratamento de conflito.
3. Para uma decisão em várias leituras, determine se locks cobrem todos os dados e predicados relevantes.
4. Se a propriedade exige equivalência a alguma ordem serial, use serializable ou demonstre uma coordenação equivalente.
5. Prepare retries da transação inteira após abort por conflito; não repita efeitos externos arbitrários junto dela.

SQL didático para a primeira opção, a verificar no banco usado:

```sql
UPDATE counters SET value = value + 1 WHERE counter_id = 42;
```

Isso evita o read-modify-write do contador na aplicação; não resolve automaticamente uma invariante que depende de outras linhas.

## Três caminhos para serializability

- **Execução serial real:** simplifica concorrência se transações forem curtas e o throughput couber, ou se puderem ser localizadas em partições.
- **Two-phase locking (2PL):** locks impedem interleavings perigosos; pode introduzir espera, deadlocks e impacto de uma transação lenta.
- **Serializable snapshot isolation (SSI):** permite execução otimista sobre snapshots e aborta execuções com dependências que ameaçam serializability. Exige tratar aborts, especialmente sob contenção.

Serializability não estabelece, por si só, respeito à ordem de tempo real entre transações. Quando isso for requisito, explicite strict serializability.

## Exemplo reconstruído: médicos de plantão

Há dois médicos ativos e a invariante “ao menos um permanece”. Duas transações usam o mesmo snapshot.

1. T1 lê dois ativos; T2 também lê dois.
2. T1 desativa A; T2 desativa B.
3. As linhas escritas são distintas. Ambas podem confirmar sob snapshot isolation.
4. Nenhum médico fica ativo: write skew, mesmo sem lost update.

Atualizar cada linha com CAS não basta se cada CAS protege apenas a própria linha. Alternativas incluem execução serializable com retry ou uma coordenação comum que proteja a decisão de escala. Um `FOR UPDATE` só sobre a linha do próprio médico tampouco cobre a invariante. Para predicados com linhas ainda inexistentes, bloquear apenas os resultados atuais pode deixar uma corrida por inserção.

Valide executando o interleaving concorrente e conferindo a invariante após os dois commits; não basta executar as transações uma depois da outra.

## Commit distribuído e mensagens

**2PC** coordena atomicidade entre participantes: prepare, depois decisão de commit/abort. Participantes preparados podem manter recursos e ficar bloqueados se não obtiverem a decisão do coordenador. 2PC não é 2PL; atomic commit não fornece isolamento automaticamente.

Distinga transações internas a um banco distribuído, com integração entre replicação, recovery e coordenação, de XA entre tecnologias independentes. Evite declarar ambas impossíveis ou equivalentes em custo e falhas. Consenso pode proteger decisões e eleição, mas não elimina todas as necessidades de coordenação transacional.

Para efeito idempotente de mensagem no banco, grave o message/request ID e o efeito na **mesma transação**, com unicidade e protocolo que só aplique o efeito quando o ID for novo. Só faça ack após commit; em redelivery, confirme a operação já registrada. Se o efeito é uma chamada externa, a transação do banco não cobre esse recurso.

## Saída e conexões

Entregue a invariante, a execução problemática, o mecanismo, o escopo de commit e a política de abort/retry. Continue em [cap. 9](ch09-distributed-failures.md) para resultado desconhecido, [cap. 10](ch10-consistency-consensus.md) para ordem de tempo real e [cap. 13](ch13-streaming-systems.md) para integridade ponta a ponta.
