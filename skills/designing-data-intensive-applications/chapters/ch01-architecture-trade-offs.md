# 1 — Trade-Offs in Data Systems Architecture

Fonte: DDIA, 2ª ed., pp. 1–32. Foco: distinguir workload, autoridade e modelo de implantação antes de selecionar ferramentas.

## Modelo de decisão

Não busque um banco universal. Liste as operações e as propriedades importantes para cada uma: leitura pontual, escrita de poucos registros, agregação histórica, busca, disponibilidade, custo e controle operacional. Uma ferramenta pode servir bem a mais de um workload; essa possibilidade precisa ser demonstrada, não presumida.

Separe duas classificações independentes:

| Pergunta | Distinção | Consequência |
|---|---|---|
| Que trabalho é feito? | OLTP versus OLAP | Muda padrões de I/O, concorrência, formato e isolamento de recursos |
| Qual dado decide uma divergência? | System of record versus derived data | Define recuperação, direção de propagação e quem pode aceitar writes |

OLTP não significa exclusivamente operações financeiras: são operações interativas sobre poucos registros. OLAP trabalha com conjuntos maiores para análise, relatórios e exploração, frequentemente varrendo muitas linhas e poucas colunas. Analytics de baixa latência continua sendo analytics; “tempo real” não o transforma em OLTP.

## Autoridade e derivações

Use **system of record** para o dataset canônico: se cache e fonte divergem, qual deve prevalecer? Use **derived data** para índices, caches, agregações, projeções e outros resultados de transformações.

Para cada derivação, registre:

1. fonte e identificação dos registros;
2. transformação e versão de código;
3. canal de propagação e atraso aceitável;
4. retenção da fonte e possibilidade real de reconstrução;
5. procedimento de troca para uma reconstrução nova;
6. responsável pela correção quando houver divergência.

Um índice só é reconstruível se a informação necessária ainda existir e o custo de recomputação couber nos objetivos de recuperação. A classificação é arquitetural: um banco relacional pode ser fonte ou projeção; um log pode ser dado canônico ou apenas transporte temporário.

## Cloud e self-hosting

Compare responsabilidade e custo total, não apenas preço de máquina. Managed services deslocam trabalho de provisionamento, atualização e falhas para um fornecedor, mas o cliente continua responsável por modelo, configuração, uso e resultado de negócio. Self-hosting oferece controle e pode ser economicamente adequado, ao custo de capacidade operacional própria.

A separação de storage e compute permite escalar ou substituir processamento sem mover toda a persistência. Ela também coloca a rede no caminho de acesso e cria dependências de serviço e de custo. “Cloud native” descreve escolhas de arquitetura; executar um processo em uma VM não prova elasticidade nem tolerância a falhas.

Pergunte qual capacidade diferencia o negócio. Operar um sistema próprio pode ser justificável por essa diferença, por requisitos de controle ou por escala econômica; nenhuma dessas razões dispensa contabilizar operação, segurança, migração e recuperação.

## Single-node e distribuição

Distribua quando capacidade, disponibilidade, geografia ou isolamento exigirem. Antes, verifique se uma máquina e um storage adequado conseguem atender ao workload. Em um nó, transações e diagnóstico tendem a ser mais simples; múltiplos nós acrescentam coordenação, falhas parciais e estados intermediários.

Distribuir código em microservices não implica que o dado esteja corretamente particionado. Serverless altera provisionamento e execução, mas mantém limites de concorrência, estado e efeitos remotos. Analise separadamente fronteiras de implantação, propriedade de dados e fronteiras transacionais.

## Exemplo reconstruído: catálogo e busca

Um catálogo recebe alterações de preço e serve duas leituras: compra por ID e busca textual. Considere um banco transacional como fonte e um índice de busca como derivação.

1. A atualização confirma no banco; a busca recebe a mudança depois.
2. Uma busca pode mostrar preço antigo. Se a tolerância de freshness permitir, isso é atraso de projeção.
3. Na compra, revalide preço e disponibilidade na fonte apropriada antes de confirmar o pedido.
4. Se o índice perder registros, reconstrua a partir do catálogo e de mudanças ocorridas durante a reconstrução.
5. Não permita editar o preço independentemente no índice: isso cria duas autoridades para o mesmo fato.

O desenho troca freshness imediata da busca por especialização e isolamento do workload. Se o negócio exigir que busca e compra vejam a mesma versão, será necessário adicionar uma política de versão, espera ou leitura que preserve esse contrato; apenas instalar um broker não resolve.

## Sinais de erro

- Escolher storage por popularidade sem operações representativas.
- Confundir réplica com derivação: réplica acompanha o mesmo dado; uma derivação pode mudar forma e finalidade.
- Designar “fonte de verdade” sem dizer como resolver conflito ou recuperar dados.
- Somar ferramentas sem desenhar a propagação entre elas.
- Distribuir por antecipação sem hipótese de carga e benefício verificável.

## Evidência e conexões

Produza um mapa `dado → autoridade → consumidores → derivações → reconstrução` e compare alternativas com workload explícito. Use [cap. 2](ch02-nonfunctional-requirements.md) para requisitos mensuráveis, [cap. 4](ch04-storage-retrieval.md) para organização física e [cap. 13](ch13-streaming-systems.md) para integrar sistemas com correção.
