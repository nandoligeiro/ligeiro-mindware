# 9 — The Trouble with Distributed Systems

Fonte: DDIA, 2ª ed., pp. 345–400. Modele informação incompleta e falhas parciais antes de escolher timeout, lease ou retry.

## Resultado desconhecido é um estado real

Uma requisição sem resposta pode não ter chegado, estar em execução ou ter concluído com resposta perdida. TCP entrega um fluxo confiável enquanto a conexão permite progresso; não fornece um commit de negócio compartilhado entre cliente e servidor.

Não traduza automaticamente timeout em “a operação falhou”. Separe falha confirmada, sucesso confirmado e resultado desconhecido. Para este último, escolha consulta pelo ID da operação, retry idempotente ou reconciliação. Uma nova identidade em cada tentativa destrói a capacidade de reconhecer que as duas chamadas são a mesma intenção.

Falhas parciais diferem de um programa que para inteiramente: uma parte pode continuar produzindo efeitos enquanto outra a considera morta. Esse é o caso relevante para bancos remotos, storage, brokers, workers e coordenação.

## Detecção de falha e tempos

Timeout é um detector de suspeita, não uma prova de crash. Curto demais pode provocar falsos failovers e retries; longo demais aumenta tempo de recuperação. Redes, filas e processos podem atrasar de maneira variável; escolha o timeout com dados de latência, custo de suspeita errada e objetivos de serviço.

Não assuma que uma mensagem atrasada desapareceu. Ela pode chegar após o retry ou a troca de owner. Também não assuma que um nó lento deixa de ser perigoso por estar respondendo ocasionalmente: pode consumir recursos e bloquear progresso sem falhar por completo.

## Clocks e pausas

| Mecanismo | Uso adequado | Inferência inválida |
|---|---|---|
| Time-of-day clock | Timestamp civil, observabilidade | Provar ordem causal/commit em máquinas distintas |
| Monotonic clock local | Medir duração no mesmo contexto de execução | Comparar timestamps entre máquinas como tempo global |
| Sincronização por NTP | Reduzir erro de relógio | Eliminar skew, saltos ou incerteza |
| Lease | Ownership temporário sob um protocolo | Impedir sozinho todos os writes de um owner antigo |

Um processo pode pausar por GC, scheduling, paginação, virtualização ou outras causas. Ao voltar, sua memória ainda contém a crença de que era owner. Verificar o lease antes de enviar uma escrita não basta: a pausa pode ocorrer logo depois, ou a própria mensagem pode atrasar.

## Fencing no recurso protegido

Ao conceder ownership, um serviço pode emitir um fencing token crescente. Cada write inclui esse token. O recurso protegido registra o maior token aceito para aquele recurso e rejeita writes com token inferior. A comparação e a escrita precisam ser aplicadas de forma confiável pelo recurso; apenas registrar o token em log não protege nada.

Tokens de gerações diferentes precisam ser ordenáveis de forma apropriada. Um valor aleatório pode identificar um lease, mas não substitui sozinho a ordenação exigida por esse protocolo. A emissão de tokens e a troca de owner também precisam das garantias adequadas, frequentemente fornecidas por coordenação baseada em consenso.

## Exemplo reconstruído: zombie e mensagem atrasada

```text
A recebe token 71 e envia W1; a rede atrasa W1
lease de A expira
B recebe token 72 e grava W2; storage aceita 72
W1 chega com 71; storage rejeita porque já observou 72
```

O mesmo mecanismo cobre um A que pausou e voltou a executar. A proteção funciona porque o destino aplica a ordem, não porque A soube que perdeu o lease. Writes adicionais do owner atual podem usar o mesmo token, conforme o protocolo do recurso; fencing entre owners não substitui ordenação ou controle de concorrência dentro de uma mesma geração.

Se o vendor final não oferece fencing nem uma precondição equivalente, não declare o problema resolvido com um lock externo. Reavalie a arquitetura, idempotência, serialização do acesso ou reconciliação conforme a invariante e os recursos disponíveis.

## Safety, liveness e modelo de sistema

**Safety** é a proibição de algo ruim, como dois owners autorizados produzirem efeitos incompatíveis. **Liveness** é a promessa de progresso sob hipóteses específicas. Não sacrifique safety silenciosamente para “destravar” um sistema quando a invariante proíbe corrupção.

Declare se o modelo admite crash/recovery, perda de mensagens, armazenamento persistente e eventual melhora da rede. Byzantine faults incluem comportamento arbitrário ou malicioso; adicionar um algoritmo para esse modelo não corrige automaticamente bugs da aplicação ou da integração.

## Como obter evidência

Combine análise com execução: property-based testing, fuzzing, fault injection e deterministic simulation testing exploram interleavings difíceis de reproduzir manualmente. Controle clocks, rede, scheduling e seeds quando precisar repetir uma simulação.

Model checking explora uma especificação e um espaço/modelo delimitado; não comprova que todo o código real está correto. Uma prova do algoritmo depende das hipóteses, e a implementação pode violá-las. Registre limites, invariantes e história que causou a falha.

Evite concluir correção após apenas desligar um worker de forma limpa. Inclua respostas perdidas, pausas longas, mensagens antigas, reinício e corrupção de configuração quando relevantes. Conecte com [cap. 6](ch06-replication.md) para failover, [cap. 10](ch10-consistency-consensus.md) para coordenação e [cap. 13](ch13-streaming-systems.md) para request IDs ponta a ponta.
