# Domain Storytelling

Use para descobrir como pessoas e sistemas colaboram em um cenário concreto, antes de propor fronteiras ou automação. Referência complementar: https://domainstorytelling.org/.

## Facilitação
1. Defina propósito, escopo, granularidade e perspectiva (AS-IS ou TO-BE). Não misture os dois.
2. Convide especialistas e peça uma ocorrência real, não uma descrição idealizada do processo.
3. Identifique atores (pessoas, grupos ou sistemas) e objetos de trabalho (documentos, pedidos, informações, bens).
4. Registre atividades numeradas: ator + verbo + objeto, indicando destinatário quando aplicável. Leia a história em voz alta e permita correções.
5. Modele alternativas e exceções em histórias separadas; anote dúvidas e desacordos, sem preencher lacunas por conta própria.
6. Valide vocabulário, sequência, responsabilidades e regras com especialistas. Registre fonte, data e status da validação.

## Exemplo fictício — devolução de compra
| Nº | Ator | Atividade | Objeto / destinatário |
|---|---|---|---|
| 1 | Cliente | Solicita | Devolução ao atendimento |
| 2 | Atendimento | Consulta | Pedido |
| 3 | Atendimento | Encaminha | Solicitação à logística |
| 4 | Logística | Confirma | Recebimento do item ao atendimento |

Hipóteses: quem decide elegibilidade? Quem autoriza reembolso? Não inferir que recebimento implica reembolso.

## Saída
Identificador da história, propósito, perspectiva, atores, objetos, atividades ordenadas, variantes, termos, hotspots e evidência de validação. Em texto, tabela ou diagrama; não exigir uma ferramenta específica. IA pode facilitar e sintetizar, mas não declarar consenso sem confirmação humana.

Use a história para alimentar EventStorming ou análise de regras quando necessário. Uma atividade não é automaticamente um comando, evento, aggregate ou microservice.
