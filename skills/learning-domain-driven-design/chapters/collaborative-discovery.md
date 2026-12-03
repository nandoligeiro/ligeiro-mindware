# Collaborative Discovery

Escolha a técnica pela pergunta, não pelo ritual.

| Pergunta | Técnica | Saída |
|---|---|---|
| Quem faz o quê com quais objetos? | Domain Storytelling | Histórias concretas |
| Quais fatos e decisões mudam o processo? | EventStorming | Eventos, comandos, políticas, hotspots |
| Quais regras e exceções definem o comportamento? | Example Mapping | Regras, exemplos e perguntas |
| Quem troca quais informações e por quê? | Domain Message Flow Modeling | Interações e responsabilidades candidatas |

## Example Mapping
Parta de uma história ou capacidade. Liste regras, exemplos concretos que confirmam ou desafiam cada regra e perguntas abertas. Separe exemplos positivos, negativos e limites. Use Given/When/Then quando ajudar na especificação, sem inventar valores ou regras. Referência: https://cucumber.io/blog/bdd/example-mapping-introduction/.

## Domain Message Flow Modeling
Identifique participantes e mensagens de negócio em um cenário. Para cada interação, registre emissor, receptor, intenção, informação necessária, resposta esperada e falhas observáveis. Diferencie comando (intenção), evento (fato ocorrido) e consulta (pedido de informação). Não escolha REST, Kafka ou filas nessa etapa sem necessidade comprovada. Marque dependências temporais e candidatos a ownership; contratos técnicos vêm depois.

## Segurança da descoberta
Use exemplos fictícios ou sanitizados; preserve conflitos de linguagem e registre divergências. Não confunda workshop com aprovação. Se faltar especialista, produza hipóteses explícitas e perguntas prioritárias, não decisões definitivas.
