# 2 — Defining Nonfunctional Requirements

Fonte: DDIA, 2ª ed., pp. 33–64. Transforme “rápido, confiável e escalável” em propriedades observáveis.

## Caracterize carga antes de capacidade

Descreva parâmetros que explicam trabalho: requests/s, tamanho dos objetos, relação reads/writes, fan-out, distribuição de seguidores ou tenants, conjunto ativo, cache hit rate e skew. Uma média de volume esconde a chave que concentra o trabalho.

Faça duas perguntas diferentes:

1. Se a carga aumentar e os recursos permanecerem fixos, o que acontecerá ao tempo de resposta e à taxa de erros?
2. Para manter o objetivo de serviço sob carga maior, quais recursos precisam crescer e a que custo?

Escalabilidade é a relação entre essas variáveis, não um selo binário. Compare scale-up e scale-out sem assumir que a segunda opção é sempre melhor. Shared-memory, shared-disk e shared-nothing permitem formas diferentes de coordenação e paralelismo; nomear a arquitetura não elimina seus gargalos.

## Performance: defina onde e como medir

**Response time** inclui serviço, filas e comunicação vistos pelo chamador. “Latency” pode ser usado de formas diferentes; declare o ponto de medição. **Throughput** é trabalho concluído por unidade de tempo; uma fila crescente pode esconder que a capacidade já foi excedida.

Use percentis para representar a distribuição. p50 descreve a mediana; p99 revela uma região da cauda. Escolha percentis e janela conforme o impacto no usuário. Não calcule um p99 global fazendo média dos p99 de máquinas ou intervalos. Agregue amostras ou histogramas de forma apropriada.

Em fan-out, uma pequena fração de chamadas lentas pode afetar muitas requisições completas. Também evite testes que deixam de emitir carga durante uma pausa: a medição pode subestimar a experiência de usuários que continuariam chegando. Declare o modelo de chegada e a política de timeouts no teste.

## Confiabilidade e manutenção

- **Fault:** componente ou comportamento que se desvia do esperado.
- **Failure:** sistema deixa de entregar o serviço acordado.
- **Fault tolerance:** impedir que determinadas faults causem failure, dentro de um modelo explícito.
- **Operability:** tornar estado, configuração, recuperação e mudanças compreensíveis para operação.
- **Simplicity:** reduzir complexidade acidental com abstrações que preservem o entendimento.
- **Evolvability:** permitir alterar comportamento e dados sem exigir mudanças simultâneas em todos os componentes.

Redundância ajuda contra falhas de hardware independentes, mas bugs, configurações erradas ou dependências comuns podem falhar de forma correlacionada. “Temos três instâncias” não demonstra tolerância a uma atualização defeituosa aplicada às três.

Inclua humanos no sistema: possibilidade de testar, desfazer mudanças e aprender com incidentes importa tanto quanto duplicar máquinas. Postmortems sem culpa ajudam a descobrir condições do sistema que tornaram um erro possível. Não trate treinamento como substituto de mecanismos de recuperação.

## Exemplo reconstruído: home timeline

O capítulo compara calcular a timeline na leitura com materializá-la na escrita. Use números didáticos, não uma estimativa de capacidade real:

- 1.000 posts/s e média de 200 seguidores geram aproximadamente 200.000 inserções/s em timelines se houver fan-out na escrita.
- 100.000 leituras/s consultando 200 autores podem exigir cerca de 20 milhões de lookups/s antes de cache e otimizações.
- Um autor com 10 milhões de seguidores produz um pico de fan-out muito diferente da média.

| Estratégia | Benefício | Custo e teste necessário |
|---|---|---|
| Fan-out na leitura | Publicação barata | Read amplification e merge; teste usuários que seguem muitas contas |
| Fan-out na escrita | Timeline pronta para ler | Write amplification e freshness; teste autores muito populares |
| Híbrida | Trata a cauda separadamente | Mais caminhos e merge; teste equivalência e duplicatas |

Uma solução híbrida pode materializar posts comuns e buscar autores de fan-out extremo na leitura. O limiar depende de workload, custo e objetivos; não derive um número universal do exemplo.

## Artefato operacional

Escreva um contrato como: “Para a operação X e carga Y, medir response time de ponta a ponta em percentis definidos, com limite de erro e atraso de materialização explícitos; verificar recuperação após perda de um componente.” Preencha os números com requisitos reais e registre os ausentes como hipóteses.

O teste deve variar distribuição, rajadas e falhas, além da média. Observe fila, throughput concluído, erros e saturação junto com percentis. Uma operação rápida porque rejeita metade das chamadas não atende ao mesmo contrato.

## Anti-padrões e conexões

Evite extrapolar benchmarks uniformes para workloads com skew, usar média como experiência de todos os usuários ou prometer linear scaling sem medir coordenação e dependências. Combine [cap. 7](ch07-sharding.md) para distribuição de chaves, [cap. 9](ch09-distributed-failures.md) para fault model e [cap. 13](ch13-streaming-systems.md) para freshness de projeções.
