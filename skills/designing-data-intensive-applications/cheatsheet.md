# DDIA — decisões rápidas

Use como triagem; os capítulos contêm condições, exemplos e falhas residuais.

| Se o problema é… | Prefira investigar… | Porque / verificação decisiva |
|---|---|---|
| “Qual banco usar?” sem workload | Operações, invariantes e distribuição antes do produto | Uma escolha só faz sentido contra requisitos — caps. 1–4 |
| Carga cabe em um nó | Arquitetura local antes de distribuir | Reduz coordenação; valide capacidade e recovery — caps. 1, 9 |
| Reads pontuais versus grandes scans | OLTP versus representação analítica | Índices e colunar pagam custos diferentes — caps. 1, 4 |
| Agregado lido inteiro | Documento/localidade | Referências cruzadas e crescimento podem inverter a escolha — cap. 3 |
| Relações compartilhadas mudam | Identidade e normalização | Desnormalização exige propagação e reparo — cap. 3 |
| Writes intensos | Comparar LSM e B-tree com carga sustentada | Compaction/stalls podem aparecer depois do benchmark inicial — cap. 4 |
| Dados antigos e rollout gradual | Matriz writer/reader | Backward: reader novo lê antigo; forward: reader antigo lê novo — cap. 5 |
| Usuário não vê seu write | Read-your-writes por versão/posição ou rota | Dormir um tempo fixo não prova progresso do follower — cap. 6 |
| Failover deve perder zero writes confirmados | Fronteira do ACK e protocolo de promoção | Follower assíncrono pode estar incompleto — cap. 6 |
| Writes offline concorrentes | Semântica de merge, CRDT ou resolução | LWW converge descartando alternativas — cap. 6 |
| Um tenant/chave domina | Medir hot key; ownership ou subdivisão adequada | Hash não divide uma chave única — cap. 7 |
| Consultas por índice sem partition key | Local scatter/gather versus índice global | Reduzir fan-out de leitura pode ampliar writes — cap. 7 |
| Contador perde incremento | Update atômico/CAS ou proteção equivalente | Evita read-modify-write concorrente — cap. 8 |
| Duas decisões válidas juntas quebram regra | Interleaving de write skew | Snapshot sozinho não é serializable — cap. 8 |
| Timeout em efeito remoto | Resultado desconhecido e identidade estável | Retry cego pode repetir efeito — cap. 9 |
| Owner antigo volta após lease | Fencing validado pelo destino | TTL não cancela writes atrasados — cap. 9 |
| Unicidade definitiva entre regiões | Coordenação/CAS/constraint com garantia suficiente | Reparar conflitos depois não equivale a rejeitá-los antes — cap. 10 |
| Só é preciso descobrir endpoints | Cache e atualização apropriada | Linearizability por lookup pode acrescentar custo sem benefício — cap. 10 |
| Dataset finito e recomputável | Batch com entrada versionada e publicação completa | Retry não deve expor saídas parciais — cap. 11 |
| Stream precisa de replay | Log retido e capacidade de restore | Retenção curta invalida reconstrução prometida — cap. 12 |
| Janela recebe eventos atrasados | Event time + política de lateness/correção | Watermark não prova ausência de stragglers — cap. 12 |
| “Exactly-once” inclui REST externo | Identificar protocolo do sink | Transação do engine não cobre qualquer vendor — caps. 8, 12, 13 |
| Nova projeção em produção | Rebuild separado, catch-up, comparação, troca | Evita misturar versões e preserva reversão — cap. 13 |
| Dado está atrasado | Medir progresso/freshness | Waiting pode resolver timeliness — cap. 13 |
| Dado está duplicado/perdido | Reconciliação e reparo de integrity | Waiting sozinho não corrige corrupção — cap. 13 |
| Conservar dados pessoais para replay | Finalidade, retenção, exclusão em derivados | Histórico ilimitado entra em conflito com ciclo de vida — cap. 14 |

## Três perguntas que desfazem atalhos

- **ACID:** qual anomalia, qual transação, qual implementação?
- **Consistência forte:** qual operação, qual ordem de tempo real, qual falha?
- **Exactly-once:** qual intenção, qual estado, qual saída, qual fronteira de recuperação?

## Entrega mínima de uma decisão

`Workload + invariante → sequência problemática → mecanismo → garantia e limite → teste que pode refutar`.

Não adote números do livro como limites universais de configuração. Escolha percentis, timeouts, retenção e tamanho de shard com evidência do sistema analisado.
