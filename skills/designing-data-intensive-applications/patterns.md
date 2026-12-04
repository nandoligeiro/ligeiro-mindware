# DDIA — mecanismos e critérios de aplicação

Sínteses operacionais dos princípios da 2ª edição. Exemplos e sequências são reconstruídos; não são configurações prontas de produto.

## 1. Fonte canônica e projeções especializadas

**Quando:** consultas diferentes justificam representações diferentes do mesmo fato.
**Como:** nomeie autoridade por dataset; derive busca/cache/analytics por um fluxo rastreável; versione transformação e mantenha método de reconstrução.
**Trade-offs:** leitura especializada e isolamento de carga contra propagação, atraso, retenção e reparo.
**Falha a testar:** mudança confirmada na fonte que ainda não chegou à projeção; perda do destino e rebuild. Consulte caps. 1 e 13.

## 2. Materialização seletiva de fan-out

**Quando:** calcular toda consulta custa demais, mas materializar toda escrita também explode para chaves populares.
**Como:** meça distribuição; materialize o caminho comum e trate a cauda com composição na leitura ou outra estratégia específica.
**Trade-offs:** menor trabalho repetido contra write amplification, merge e caminhos extras.
**Falha a testar:** autor/tenant dominante, atraso da materialização e duplicação no merge. Cap. 2.

## 3. Evolução por coexistência de versões

**Quando:** writers, readers e dados históricos mudam em momentos diferentes.
**Como:** defina compatibilidade em cada direção; prepare leitores conforme o plano, habilite writers e remova o suporte antigo apenas depois de validar dados e consumidores remanescentes. Preserve rollback possível.
**Trade-offs:** mudança gradual contra código e contratos temporariamente múltiplos.
**Falha a testar:** writer novo com reader antigo, replay histórico e intermediário antigo regravando campos desconhecidos. Cap. 5.

## 4. Read-your-writes por progresso

**Quando:** usuário deve observar sua mudança enquanto outras leituras podem aceitar followers atrasados.
**Como:** carregue posição/versão do write e escolha uma réplica que já o inclua, espere progresso com limite ou use rota com a garantia exigida.
**Trade-offs:** contrato localizado contra espera, roteamento e disponibilidade.
**Falha a testar:** lag variável, failover e alternância de réplicas. Não substitua progresso por um sleep fixo. Cap. 6.

## 5. Merge orientado ao domínio

**Quando:** múltiplos líderes/dispositivos aceitam edições concorrentes.
**Como:** identifique concorrência por metadados apropriados; escolha CRDT, merge de domínio, resolução explícita ou prevenção por ownership.
**Trade-offs:** disponibilidade/localidade contra complexidade e limites das invariantes preservadas.
**Falha a testar:** delete concorrente com update, writes que chegam fora de ordem e dois campos que dependem um do outro. Cap. 6.

## 6. Partição por acesso e invariante

**Quando:** capacidade, geografia ou isolamento exigem dividir dados.
**Como:** escolha range/hash/prefixo conforme consultas; tente localizar invariantes; mantenha mapa de shards e protocolo de movimento.
**Trade-offs:** paralelismo e isolamento contra scatter/gather, cross-shard writes e rebalance.
**Falha a testar:** hot key, shard grande e write em trânsito durante migração. Salting não elimina a necessidade de coordenar uma invariante indivisível. Cap. 7.

## 7. Controle de concorrência pela anomalia

**Quando:** operações paralelas podem invalidar estado.
**Como:** construa o interleaving; use operação atômica para mudança local, CAS/lock para conflitos correspondentes e serializable/coordenação equivalente para decisões que o exigem. Trate aborts.
**Trade-offs:** bloqueio ou retries, contenção e custo de coordenação.
**Falha a testar:** lost update e write skew separadamente. Lock apenas na linha escrita não cobre necessariamente o predicado. Cap. 8.

## 8. Efeito idempotente com registro transacional

**Quando:** mensagem ou request pode reaparecer e o efeito está em um banco transacional.
**Como:** use ID estável; registre sua unicidade e aplique o efeito na mesma transação apenas se ainda não processado; persista resultado quando necessário; confirme transporte após commit.
**Trade-offs:** índice/retention de IDs e contenção contra supressão de efeitos duplicados naquela fronteira.
**Falha a testar:** commit seguido de resposta/ACK perdido. Um ID salvo separadamente do efeito deixa janela de falha. Não estenda a garantia a REST externo sem protocolo. Caps. 8 e 13.

## 9. Lease com fencing no destino

**Quando:** owner temporário pode pausar, perder ownership e voltar.
**Como:** emita geração crescente e faça o recurso aplicar atomicamente a validação do token junto da escrita, rejeitando geração ultrapassada.
**Trade-offs:** suporte no destino e garantia na emissão de tokens; não protege por si só concorrência dentro da mesma geração.
**Falha a testar:** write atrasado do owner anterior chega depois do write do novo owner. Cap. 9.

## 10. Batch reexecutável e publicação por versão

**Quando:** entrada finita permite recomputar resultado e publicar datasets.
**Como:** fixe entrada/código; isole outputs por tentativa/versão; publique apenas um resultado completo por protocolo compatível com o storage.
**Trade-offs:** espaço temporário e custo de recomputação contra recovery simples e rollback.
**Falha a testar:** task falha após output parcial e antes de commit. Não assuma rename atômico em qualquer object store. Cap. 11.

## 11. Progresso e estado recuperáveis de stream

**Quando:** agregações, joins e projeções processam entradas contínuas.
**Como:** relacione offsets, estado e saída por checkpoint/transação ou idempotência; explicite janela, event time e late data; dimensione restore.
**Trade-offs:** estado, snapshots, retenção e limite de atraso contra continuidade e replay.
**Falha a testar:** efeito antes do checkpoint, duplicata, late event e estado maior que a capacidade de restore. Cap. 12.

## 12. Rebuild paralelo com catch-up

**Quando:** lógica/schema de uma projeção precisa mudar com serving contínuo.
**Como:** construa uma versão separada; conecte snapshot e mudanças; alcance a posição exigida; compare invariantes; desloque leituras gradualmente com possibilidade real de reversão.
**Trade-offs:** duas versões e processamento extra contra mudança verificável e menor risco de destruição.
**Falha a testar:** gap snapshot/log, overlap reaplicado e delete ressuscitado no replay. Caps. 12–14.

## 13. Reconciliação de integridade

**Quando:** efeitos atravessam fronteiras ou falhas podem escapar às garantias locais.
**Como:** escolha invariantes verificáveis, compare fonte e derivados por fronteira consistente, registre discrepâncias e execute reparo com identidade e rastreabilidade.
**Trade-offs:** custo de auditoria e tempo de reparo; não substitui prevenção quando corrupção é intolerável.
**Falha a testar:** evento perdido, efeito duplicado e código de derivação incorreto. Lag baixo não prova integridade. Cap. 13.

## 14. Ciclo de vida propagado

**Quando:** datasets contêm dados pessoais ou sujeitos a finalidade/retention definida.
**Como:** mapeie cópias e consumidores; propague correção/exclusão conforme o contrato; impeça reintrodução por replay/restore; valide responsabilidades e prazo.
**Trade-offs:** limita histórico e recomputação; exige desenho explícito em logs, backups e derivados.
**Falha a testar:** dado removido da fonte reaparece após rebuild. Requisitos legais precisam de validação própria. Cap. 14.
