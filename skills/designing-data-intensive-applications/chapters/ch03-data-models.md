# 3 — Data Models and Query Languages

Fonte: DDIA, 2ª ed., pp. 65–114. Escolha a representação pelas relações, operações e mudanças esperadas, não pelo formato do objeto em memória.

## Como comparar modelos

Liste três elementos: quais entidades existem, como se relacionam e quais perguntas a aplicação precisa responder. Depois compare custo de representação, consultas, atualização e evolução. O mesmo fato pode ser representado em diferentes modelos; a questão é qual torna as operações necessárias claras e eficientes.

| Modelo | Favorece | Pressão que muda a escolha |
|---|---|---|
| Relacional | Relações many-to-one/many-to-many, joins e constraints | Árvores inteiras podem exigir vários joins ou montagem |
| Documento | Agregado semelhante a árvore, lido como unidade | Referências cruzadas, atualizações independentes e documentos grandes |
| Grafo | Travessias de múltiplos hops, relações heterogêneas | Travessias amplas e distribuição podem ser caras |
| DataFrame/array | Análise tabular, transformações e computação numérica | Semântica de tipos, ordem e execução varia entre ferramentas |
| Event sourcing | Histórico de decisões/eventos como autoridade | Evolução de eventos, projeções, retenção e replay |

Não confunda modelo lógico com motor físico. Um banco relacional pode oferecer JSON ou consultas recursivas; um documento não implica ausência de transações. Confirme capacidades e garantias da implementação quando a decisão chegar a um produto.

## Normalização e localidade

Normalize quando fatos compartilhados mudam e múltiplos consumidores precisam de identidade e atualização coerentes. IDs estáveis evitam que o nome de uma organização ou categoria seja copiado como se fosse identidade.

Desnormalize quando o custo de joins/leitura justificar a redundância e existir um mecanismo explícito para manter cópias atualizadas. Desnormalizar desloca custo para escrita, propagação e reparo; não é eliminar o problema de consistência.

Localidade de documentos ajuda quando quase tudo é lido junto. Pode prejudicar quando é necessário alterar um pequeno fragmento de um agregado muito grande ou referenciar itens internos individualmente. Dados “sem schema” continuam sujeitos às suposições dos leitores: **schema-on-read** apenas muda onde o contrato é aplicado.

Para analytics, modele o **grão** de uma tabela de fatos antes das dimensões. Star schema favorece joins de fatos com dimensões; snowflake normaliza dimensões adicionais. Misturar grãos pode multiplicar resultados de joins e produzir totais incorretos, mesmo com execução rápida.

## Linguagens de consulta

Use uma linguagem declarativa para expressar o resultado e permitir que o mecanismo escolha acessos e paralelismo. SQL cobre dados relacionais e extensões; Cypher expressa padrões em property graphs; SPARQL consulta triples; Datalog descreve relações por regras e recursão.

**GraphQL** é uma linguagem de consulta de APIs. O nome não indica que exista um graph database por baixo. É necessário verificar como resolvers acessam dados e se geram fan-out ou N+1.

Distinga expressividade de custo: conseguir escrever uma consulta recursiva não garante desempenho adequado. Compare os caminhos e cardinalidades que o executor precisará explorar.

## Event sourcing e CQRS

Em event sourcing, preserve eventos de domínio como registro canônico e derive o estado. Um comando pede uma ação e pode ser rejeitado; um evento registra um fato ocorrido. CDC registra mudanças na representação do banco; não constitui automaticamente um histórico de intenção de domínio.

CQRS separa modelos de escrita e leitura. Pode ser usado sem event sourcing. Também pode ser implementado sem implantar dois serviços separados. Escolha essa separação quando necessidades de consulta e atualização divergirem o suficiente para compensar materialização, atraso e operação adicional.

## Exemplo reconstruído: perfil e organização

Um perfil contém nome, experiências e contato. Guardar a árvore de experiências em um documento permite carregar o perfil em uma leitura. Agora surge a consulta: “encontre colegas que trabalharam na mesma organização, apesar de ela ter mudado de nome”.

1. Armazenar apenas o nome da organização em cada experiência não preserva identidade ao renomear.
2. Dê à organização um ID estável; experiências passam a referenciá-lo.
3. Use relações/joins, referências em documentos ou arestas conforme consultas e frequência de travessia.
4. Se copiar o nome para acelerar exibição, declare-o como projeção e defina atualização.
5. Se precisar navegar vários níveis de relações, compare uma consulta recursiva e um modelo de grafo com dados representativos.

Esse exemplo não impõe migração de banco: ele revela qual mudança do workload deve orientar uma comparação.

## Anti-padrões e verificação

- Escolher documentos para evitar pensar em schema.
- Tratar grafo como solução automática para qualquer relacionamento.
- Adotar event sourcing apenas porque existe um broker.
- Confundir CQRS com requisito de consistência eventual em toda operação.
- Fazer joins de fatos em grãos diferentes sem conferir cardinalidade.

Entregue exemplos de escrita, leitura, alteração de relacionamento e evolução. Verifique duplicação, constraints e número de operações. Continue no [cap. 4](ch04-storage-retrieval.md) para acessos físicos, [cap. 5](ch05-encoding-evolution.md) para evolução e [cap. 12](ch12-stream-processing.md) para projeções.
