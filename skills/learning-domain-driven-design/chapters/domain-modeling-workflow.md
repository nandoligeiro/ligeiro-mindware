# Domain Modeling Workflow

Fluxo adaptável, iterativo e orientado a evidência. Pule etapas cujo resultado já exista e seja confiável; retorne quando surgirem contradições.

| Etapa | Entrada | Saída / gate |
|---|---|---|
| Business discovery | Intent, contexto | Problema, resultado esperado, escopo, stakeholders |
| Histórias | Cenários concretos | Atores, objetos, atividades, termos e lacunas |
| Regras e eventos | Histórias e exemplos | Fatos, comandos, políticas, invariantes candidatas e exceções |
| Strategic design | Evidências de linguagem e ownership | Subdomínios classificados, contexts candidatos, context map e trade-offs |
| Tactical design | Regras e fronteiras | Modelo mínimo adequado, invariantes e consistência |
| Handoff | Modelo revisado | Contratos candidatos, decisões, riscos e critérios de aceite |

## Critérios de decisão
- Separe modelos quando significados, regras ou ownership divergem legitimamente; não por tabela, ator ou evento isolado.
- Use aggregate somente quando houver invariantes que justifiquem fronteira transacional.
- Não imponha CQRS, event sourcing ou microsserviços; compare alternativas mais simples.
- Registre cada decisão com evidência, alternativa, consequência e status (hipótese, validada, rejeitada).
- Diferencie evento de domínio de mensagem de integração; explicite consistência e falhas quando houver comunicação entre contextos.

## Contrato de saída portátil
Produza Markdown estruturado: objetivo e escopo; histórias; glossário contextual; regras e exemplos; eventos e mensagens; contexts e mapa candidatos; decisões e trade-offs; perguntas abertas; próximos passos e responsáveis quando conhecidos. Use IDs estáveis para rastrear história → regra → decisão → critério de aceite. O formato é utilizável em discovery de qualquer ferramenta, inclusive fluxos SDD; não depende de integração externa.

Gate de handoff: explicite o que foi confirmado por especialistas, o que é hipótese e quais dúvidas impedem decisões irreversíveis. Não declare o discovery concluído se uma regra crítica estiver sem validação.
