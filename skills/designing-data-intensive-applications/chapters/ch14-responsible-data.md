# 14 — Doing the Right Thing

Fonte: DDIA, 2ª ed., pp. 585–602. Amplie o modelo do sistema para incluir as pessoas afetadas por coleta, inferência e decisões automatizadas.

Este capítulo é mais curto e conceitual que os de mecanismos distribuídos. Use-o para decisões de dados sobre pessoas; não como uma checklist genérica para qualquer mudança de código. As aplicações técnicas abaixo são sínteses operacionais, não parecer jurídico ou instruções normativas dos autores.

## Pergunte que decisão os dados permitem tomar

Uma arquitetura pode ser eficiente, consistente e causar dano. Antes de conservar ou correlacionar informação, identifique finalidade, benefício ao usuário, destinatários, possíveis usos secundários e quem suporta o custo de erro.

Não trate métricas preditivas como fatos naturais sobre uma pessoa. Dados refletem decisões e desigualdades anteriores; correlação pode reproduzir discriminação, inclusive por proxies. Um score com boa performance média pode impor erros concentrados em um grupo.

Distinga erro de medição, erro do modelo e escolha de política. Ajustar precisão estatística não responde sozinho se aquela decisão deveria ser automatizada ou se o uso da informação é adequado à finalidade.

## Responsibility e accountability

Determine quem consegue explicar, corrigir e revisar uma decisão. Para resultados que afetam acesso a oportunidades ou serviços, considere mecanismos de contestação e revisão humana apropriados. Não transfira toda responsabilidade para “o algoritmo” ou para quem forneceu os dados.

Torne rastreável qual versão de dados/modelo/política produziu uma decisão, sem conservar indiscriminadamente todo dado sensível. Há um trade-off real entre explicabilidade, investigação, minimização e retenção; registre o necessário para o caso e controle acesso.

## Feedback loops

Um modelo muda o ambiente que produzirá os próximos dados de treino. Por exemplo, excluir alguém de oportunidades por um score pode piorar justamente as condições que determinam o score. Em recomendações, mostrar apenas um subconjunto de opções altera o comportamento observado e pode reforçar esse subconjunto.

Analise a cadeia completa:

```text
observação → predição → intervenção → comportamento/oportunidade → nova observação
```

Identifique loops que amplificam desigualdade, reduzem alternativas ou transformam o viés da seleção em “evidência” para a próxima versão. Use comparação e acompanhamento apropriados ao caso; métricas de clique isoladas não representam todos os impactos.

## Privacy é agência

Privacidade inclui poder decidir o que revelar, a quem e para qual finalidade. Publicar uma informação em um contexto não significa aceitar qualquer agregação, inferência ou redistribuição em outro.

Tracking pode servir uma funcionalidade útil e também ampliar vigilância e assimetria de poder. Considere se a pessoa tem escolha real e compreensível, e se o uso secundário corresponde à expectativa que justificou a coleta.

Pergunte se a finalidade pode ser atendida com menos precisão, agregação, processamento local ou menor retenção. Dados que não foram coletados não podem vazar daquele sistema. “Pode ser útil depois” não define uma finalidade limitada nem um horizonte de retenção.

## Exemplo reconstruído: um score que bloqueia oportunidades

O capítulo discute feedback em decisões baseadas em score. Considere um serviço que usa um indicador financeiro para filtrar candidatos a trabalho.

1. Uma dificuldade temporária piora o indicador.
2. O filtro reduz acesso a trabalho.
3. A falta de trabalho piora a situação financeira, retroalimentando o indicador.
4. O sistema registra resultados sem oportunidades como se provassem a incapacidade original.

Uma revisão útil questiona a finalidade do score, o fundamento para esse uso, proxies, mecanismo de contestação e efeitos do feedback. Aumentar a acurácia do predictor sem mudar essa cadeia não elimina o problema descrito.

## Conecte retenção à arquitetura

A preferência técnica por logs imutáveis e replay precisa ser compatibilizada com finalidade e ciclo de vida do dado. Mapeie fonte, projeções, índices, logs operacionais, backups, exports e dados de treinamento quando existirem. Remover um registro da interface não demonstra que ele deixou de ser processado.

Defina como exclusões/correções chegam a derivações e como impedir que um replay ou restore reintroduza dados que não deveriam voltar ao serving. Se for necessário reter uma cópia para finalidade específica, determine acesso, prazo e limites dessa exceção com a autoridade responsável.

Não prometa anonimização absoluta com a simples remoção de nomes. Combinações de atributos podem reidentificar pessoas; o risco depende de contexto, acesso e dados auxiliares.

## Evidência e conexões

Entregue um mapa de finalidade e fluxo, dados estritamente necessários, política de retenção, propagação de correção/exclusão, destinatários e forma de contestar decisões quando relevante. Teste o percurso de um dado corrigido/excluído por projeções e reconstruções. Separe recomendações de engenharia de exigências legais, que precisam ser verificadas na jurisdição e data aplicáveis.

Relacione com [cap. 1](ch01-architecture-trade-offs.md) para autoridade e atores, [cap. 3](ch03-data-models.md) para representação e [cap. 13](ch13-streaming-systems.md) para lineage, replay e auditoria.
