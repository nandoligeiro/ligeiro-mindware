# 6 — Replication

Fonte: DDIA, 2ª ed., pp. 197–250. Explique onde uma escrita foi aceita, quando outras cópias a observam e o que acontece durante failover.

## Escolha a topologia pela garantia

Replicação pode melhorar disponibilidade, durabilidade, latência de leitura, read scaling e operação desconectada. Essas finalidades não são equivalentes: múltiplas cópias assíncronas próximas aos usuários não garantem ausência de perda após failover.

| Topologia | Escrita | Principal obrigação |
|---|---|---|
| Single-leader | Um líder recebe writes e propaga | Failover seguro e contrato das leituras em followers |
| Multi-leader | Vários líderes aceitam writes | Detectar/mesclar concorrência e preservar causalidade |
| Leaderless | Cliente/coordenador consulta e escreve réplicas | Quóruns, versões, reparo e resolução de conflitos |

Single-leader simplifica ordering da escrita, mas não prova por si só linearizability: leitura de follower, promoção insegura e confirmação antes de persistência suficiente podem quebrar a propriedade desejada.

## Síncrono, assíncrono e bootstrap

Declare quais nós precisam confirmar antes de responder ao cliente. Esperar réplicas pode acrescentar RTT, reduzir disponibilidade de writes e aumentar durabilidade contra determinadas falhas. Assíncrono desacopla o ACK, mas deixa uma janela de perda e atraso.

Ao criar follower, combine snapshot consistente com posição correta no log. Copiar arquivos enquanto writes continuam, sem um protocolo de snapshot e continuidade, pode criar lacunas ou mistura de estados.

No failover, pergunte: qual réplica tem os writes confirmados? Como um antigo líder perde a capacidade de aceitar writes? Como evitar promover dados incompletos? Como clientes descobrem o novo líder? A resposta precisa incluir split brain e retorno do nó antigo.

## Efeitos de replication lag

- **Read-after-write/read-your-writes:** o usuário deve conseguir observar sua própria alteração confirmada.
- **Monotonic reads:** depois de observar uma versão, não voltar a uma anterior.
- **Consistent prefix reads:** observar efeitos em uma ordem coerente com suas dependências causais.

Escolha o contrato necessário por operação. Ler do líder pode resolver alguns casos; affinity, tokens de posição/versão ou esperar que follower alcance uma posição são outras estratégias. Um tempo fixo de espera não prova que a réplica já alcançou o write.

Exponha o atraso em unidades relevantes: posição do log e/ou tempo, com interpretação clara. Um relógio local pode produzir uma falsa medida de atraso se houver clock skew.

## Conflitos e causalidade

Writes são concorrentes quando nenhum depende causalmente do outro. Não use o horário de parede como prova dessa relação. Version vectors e mecanismos afins registram relações causais e permitem detectar versões concorrentes; não escolhem automaticamente qual conteúdo é correto para o negócio.

**LWW** converge escolhendo um valor e descartando os demais. Se updates perdidos forem inaceitáveis, convergência não basta. Clock skew pode agravar a escolha. Considere merge explícito, resolução por usuário, CRDTs ou evitar concorrência por ownership.

**CRDTs** convergem sob condições próprias do tipo e de sua disseminação. Escolha a estrutura e semântica de merge adequadas. Um merge de conjuntos pode preservar adições, mas uma invariante como “não vender mais do que o estoque” exige análise adicional.

## Quóruns sem atalhos

Com `n` réplicas definidas, `w` confirmações de escrita e `r` respostas de leitura, `r + w > n` cria interseção entre conjuntos escolhidos sob as hipóteses do protocolo. Ainda é preciso determinar a versão correta e tratar concorrência, writes parciais, falhas e mudança de membros.

Sloppy quorums podem usar nós fora do conjunto habitual; a interseção esperada pode desaparecer. Hinted handoff, read repair e anti-entropy ajudam réplicas a convergir, mas não equivalem automaticamente a um protocolo linearizable.

## Exemplo reconstruído: editar um calendário offline

Celular e laptop começam com o mesmo compromisso. Ambos editam offline: um altera o horário, outro a descrição.

1. Cada dispositivo aceitou write local: eles atuam como líderes, mesmo que o produto tenha um servidor central de sync.
2. Ao reconectar, um LWW do documento inteiro pode apagar uma das alterações.
3. Merge por campo pode preservar esse par de edições, mas dois horários diferentes ainda exigem uma política.
4. Escolha CRDT, resolução explícita ou restrição de edição com base no significado do compromisso.
5. Teste atraso prolongado, edições concorrentes e exclusão concorrente com atualização; reenviar dados sem política não resolve conflito.

## Evidência e conexões

Desenhe ACK, propagação, leitura e promoção em uma linha de eventos. Injete lag e interrompa o líder após ACK; verifique as garantias declaradas, incluindo read-your-writes. Para dividir o dataset, use [cap. 7](ch07-sharding.md); para clocks e ownership, [cap. 9](ch09-distributed-failures.md); para consenso, [cap. 10](ch10-consistency-consensus.md).
