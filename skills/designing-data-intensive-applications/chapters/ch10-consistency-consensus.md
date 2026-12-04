# 10 — Consistency and Consensus

Fonte: DDIA, 2ª ed., pp. 401–450. Escolha a ordem e a coordenação exigidas pela operação, distinguindo-as da ordem sugerida por timestamps.

## Linearizability e serializability

Uma operação linearizable parece produzir seu efeito em um único ponto entre invocação e resposta. Operações que não se sobrepõem respeitam a ordem de tempo real: se W terminou antes de R começar, R não pode agir como se estivesse antes de W sobre o mesmo objeto lógico, salvo writes intervenientes.

Serializability trata de transações equivalentes a alguma execução serial. Não exige, por definição, que essa ordem respeite o tempo real. Strict serializability combina serializability com esse respeito ao tempo real. Eventual consistency, por sua vez, não estabelece imediatamente uma única visão atual compartilhada.

Use linearizability para decisões como compare-and-set, atribuir um nome único ou eleger um owner quando a aplicação depende de uma decisão atual e exclusiva. Não a imponha a todo cache ou service discovery se uma visão atrasada for suficiente.

## Teste uma história, não o rótulo do produto

Registre invocação, resposta, valor e identidade de cada operação. Procure uma ordem que satisfaça a especificação sequencial e as relações de tempo real. Reads de follower e failover com perda podem tornar essa ordem impossível.

O custo de obter uma visão atual e tolerante a falhas pode incluir comunicação entre nós/regiões e perda de disponibilidade em determinadas partições. Mesmo uma rede normalmente rápida não elimina a coordenação exigida pela propriedade.

**CAP:** se há uma partição, uma operação não pode simultaneamente garantir a leitura/escrita linearizable exigida e a disponibilidade formal para todos os nós não falhos. Explicite o que fica bloqueado ou rejeitado e o que pode continuar em modo mais fraco. Não use “consistency, availability, partition tolerance: escolha dois” como classificação atemporal de todo o sistema.

## IDs e clocks lógicos

Pergunte o que significa “ordenado”: unicidade, ordem de geração local, causalidade ou respeito ao tempo real entre clientes. São contratos diferentes.

- **Lamport clock:** um contador atualizado com eventos locais e recepção de mensagens preserva `a happened-before b ⇒ L(a) < L(b)`. O inverso não vale. Um desempate pode dar ordem total, mas não revelar se dois eventos eram concorrentes.
- **Version vectors:** podem representar relações causais e detectar concorrência, com custo de metadados.
- **Hybrid logical clocks:** combinam informação lógica e tempo físico. A utilidade depende do protocolo; não transformam um gerador em fonte universal de ordem real linearizable.
- **Geradores baseados em timestamp:** podem fornecer IDs úteis e aproximadamente ordenados, mas precisam tratar skew, colisões e reinícios. Não substituem um protocolo de commit.

Se é necessário saber que não aparecerá depois uma operação que deveria estar antes, ordenar IDs disponíveis não resolve sozinho. A decisão sobre quais operações já foram estabelecidas exige coordenação apropriada.

## Consenso e coordenação

Consenso faz participantes concordarem com decisões válidas, preservando acordo mesmo sob as falhas previstas. Total order broadcast/shared log estabelece uma sequência comum, base para replicar uma state machine determinística.

Protocolos como Raft e Paxos fornecem mecanismos para propostas, quóruns e mudança de liderança. Use implementações consolidadas quando precisar dessa capacidade, em vez de construir eleição com um timestamp ou lock improvisado.

Um quorum de consenso não é apenas “metade dos nós respondeu”: termos/épocas, regras de voto, persistência e relação entre logs são essenciais. Safety deve resistir aos atrasos previstos; progresso exige as condições de comunicação e número de participantes saudáveis que o algoritmo assume. Partições podem impedir progresso de parte do sistema sem permitir decisões conflitantes.

Coordination services oferecem building blocks como CAS, leases, registros e notificações. Não são, por padrão, o melhor caminho para todo write de alto volume; mantenha o escopo de coordenação proporcional à propriedade requerida. Leituras cacheadas de service discovery podem ser mais apropriadas que exigir linearizability em cada lookup.

## Exemplo reconstruído: reivindicar um username

Dois clientes querem `ana`.

1. Ambos leem “livre” de réplicas eventualmente consistentes.
2. Cada um escreve em uma região diferente. LWW pode escolher um vencedor depois, mas ambos já receberam sucesso.
3. Se o contrato exige um único sucesso definitivo, direcione a decisão a uma constraint/CAS com coordenação suficiente para unicidade sob failover.
4. Particione por username para localizar a decisão, preservando coordenação dentro do shard.
5. Se preferir aceitar pedidos assíncronos, responda como pendente e publique a decisão final depois; não declare que ambos adquiriram definitivamente o nome.

Isso separa aceitação do pedido de aprovação de negócio. Um log ordenado por chave pode serializar a decisão, mas continua dependendo das garantias do próprio log e do processamento.

## Armadilhas e saída

Evite equiparar `r + w > n`, um líder ou relógios sincronizados a linearizability. Não confunda 2PC com consenso sem analisar bloqueio, falhas e participantes. Não tente validar uma propriedade de ordem apenas comparando timestamps de máquinas diferentes.

Entregue operação e objeto protegidos, história que deve ser impedida, caminho de coordenação e comportamento sem quorum. Para atomicidade transacional, [cap. 8](ch08-transactions.md); para falhas e fencing, [cap. 9](ch09-distributed-failures.md); para constraints em dataflow, [cap. 13](ch13-streaming-systems.md).
