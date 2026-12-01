# 4. HTAs — Hierarchical Task Analysis

## Orientação

O TP2 exige no mínimo cinco HTAs, cada um ligado a um objetivo do mapa. O mapa correspondente e o HTA devem aparecer lado a lado, com consistência conceitual. O repositório também precisa descrever propósito, tarefas, subtarefas, decisões e contribuição para o fluxo.

> **Status:** modelos iniciais para uma proposta de interface. Revisar depois de validar os objetivos com usuários e confirmar as fontes oficiais de informação.

## Convenção de leitura

- `0` representa a tarefa principal.
- `1`, `2`, `3` representam subtarefas.
- `1.1`, `1.2` representam decomposições.
- O plano informa a ordem e as condições de execução.

---

## HTA 01 — Consultar datas e prazos acadêmicos

**Objetivo relacionado:** O1.1 — Consultar datas e prazos acadêmicos (mapa P1/P2).  
**Propósito:** permitir que o usuário localize e compreenda datas acadêmicas apresentadas na proposta.

| Mapa de objetivos (lado esquerdo) | HTA (lado direito) |
|---|---|
| O1.1 — Consultar datas e prazos acadêmicos | 0. Consultar calendário. 1. Acessar a seção Calendário. 2. Escolher período ou categoria, se houver filtro. 3. Visualizar os eventos apresentados. 4. Abrir um evento para ler detalhes. 5. Conferir fonte/data de atualização, quando disponíveis. |

```mermaid
flowchart TD
  T0[0. Consultar calendário]
  T0 --> T1[1. Abrir Calendário]
  T0 --> T2[2. Selecionar período/categoria]
  T0 --> T3[3. Visualizar eventos]
  T0 --> T4[4. Abrir detalhe]
  T0 --> T5[5. Conferir fonte e atualização]
```

**Plano:** 1 → 2 (opcional) → 3 → 4 (se precisar de detalhes) → 5. Se não houver eventos, apresentar mensagem clara e informar o período consultado.

**Decisões:** filtro opcional; evento sem detalhes; informação sem data de atualização. Não exibir como oficial informação cuja fonte não foi confirmada.

**Contribuição para a interação:** dá ao usuário uma visão organizada do calendário e permite avaliar a confiabilidade temporal do conteúdo.

---

## HTA 02 — Localizar comunicado

**Objetivo relacionado:** O1.2 — Localizar comunicados relevantes (mapa P1/P2).  
**Propósito:** ajudar o usuário a encontrar avisos e compreender seu conteúdo.

| Mapa de objetivos (lado esquerdo) | HTA (lado direito) |
|---|---|
| O1.2 — Localizar comunicados relevantes | 0. Consultar comunicados. 1. Acessar Avisos. 2. Percorrer a lista ou usar busca/filtro, se disponível. 3. Selecionar comunicado. 4. Ler conteúdo e data. 5. Identificar fonte e ação indicada. |

```mermaid
flowchart TD
  T0[0. Consultar comunicados]
  T0 --> T1[1. Abrir Avisos]
  T0 --> T2[2. Buscar ou filtrar]
  T0 --> T3[3. Selecionar comunicado]
  T0 --> T4[4. Ler conteúdo e data]
  T0 --> T5[5. Ver fonte e orientação]
```

**Plano:** 1 → (2 opcional) → 3 → 4 → 5. Se nenhum resultado aparecer, oferecer limpeza dos filtros e retorno à lista.

**Decisões:** busca sem resultado; aviso arquivado; conteúdo com anexo/link externo; fonte indisponível.

**Contribuição para a interação:** organiza a descoberta e reduz ambiguidade sobre origem e validade do comunicado.

---

## HTA 03 — Encontrar orientação sobre serviço acadêmico

**Objetivo relacionado:** O1.3 — Encontrar orientação de um serviço (mapa P1/P2).  
**Propósito:** apresentar caminhos para que o estudante descubra onde consultar requisitos e procedimentos de serviços.

| Mapa de objetivos (lado esquerdo) | HTA (lado direito) |
|---|---|
| O1.3 — Encontrar orientação de serviço | 0. Encontrar orientação. 1. Acessar Serviços. 2. Escolher categoria. 3. Selecionar serviço. 4. Ler descrição, requisitos e documentos informados. 5. Seguir o canal oficial indicado. |

```mermaid
flowchart TD
  T0[0. Encontrar orientação]
  T0 --> T1[1. Abrir Serviços]
  T0 --> T2[2. Escolher categoria]
  T0 --> T3[3. Selecionar serviço]
  T0 --> T4[4. Ler requisitos e orientações]
  T0 --> T5[5. Acessar canal oficial indicado]
```

**Plano:** 1 → 2 → 3 → 4 → 5. Se a orientação estiver incompleta ou desatualizada, não simular protocolo; informar que é necessário confirmar no canal oficial.

**Decisões:** categoria desconhecida; requisitos ausentes; link indisponível; procedimento sujeito a atualização.

**Contribuição para a interação:** diferencia orientação informativa de realização efetiva de um serviço, evitando prometer transações que a proposta não oferece.

---

## HTA 04 — Acompanhar informação importante

**Objetivo relacionado:** O1.4 — Acompanhar informação importante (mapa P2).  
**Propósito:** permitir que o usuário marque ou mantenha à vista uma informação, se a pesquisa confirmar essa necessidade e se a solução conceitual incluir esse recurso.

| Mapa de objetivos (lado esquerdo) | HTA (lado direito) |
|---|---|
| O1.4 — Acompanhar informação importante | 0. Acompanhar informação. 1. Abrir calendário ou comunicado. 2. Escolher opção de salvar/lembrete (recurso proposto, sujeito à validação). 3. Definir preferência disponível. 4. Confirmar. 5. Consultar itens salvos. |

```mermaid
flowchart TD
  T0[0. Acompanhar informação]
  T0 --> T1[1. Abrir evento/comunicado]
  T0 --> T2[2. Escolher salvar/lembrete]
  T0 --> T3[3. Definir preferência]
  T0 --> T4[4. Confirmar]
  T0 --> T5[5. Consultar itens salvos]
```

**Plano:** recurso opcional e sujeito à validação. Caso não seja confirmado como necessidade, remover este HTA e substituí-lo por outro objetivo demonstrado na pesquisa.

**Decisões:** permissão de notificação; lembrete indisponível; item já salvo; usuário desativa notificações.

**Contribuição para a interação:** oferece continuidade entre consulta e acompanhamento sem presumir que notificações sejam desejadas por todos.

---

## HTA 05 — Ajustar a experiência de acessibilidade

**Objetivo relacionado:** O1.5 — Ajustar a experiência de acesso (mapa P3).  
**Propósito:** representar como uma pessoa pode localizar e utilizar opções de apresentação acessível, que deverão ser definidas a partir das necessidades pesquisadas.

| Mapa de objetivos (lado esquerdo) | HTA (lado direito) |
|---|---|
| O1.5 — Ajustar a experiência de acesso | 0. Ajustar acesso. 1. Abrir Acessibilidade/Configurações. 2. Identificar opções disponíveis. 3. Escolher ajuste (ex.: tamanho do texto/contraste, se validado). 4. Visualizar a alteração. 5. Manter ou desfazer ajuste. |

```mermaid
flowchart TD
  T0[0. Ajustar acesso]
  T0 --> T1[1. Abrir Acessibilidade]
  T0 --> T2[2. Consultar opções]
  T0 --> T3[3. Selecionar ajuste]
  T0 --> T4[4. Visualizar alteração]
  T0 --> T5[5. Manter ou desfazer]
```

**Plano:** 1 → 2 → 3 → 4 → 5. As opções devem ser testadas com usuários; não presumir que um único ajuste atende a todas as necessidades.

**Decisões:** opção incompatível; preferência não aplicada; necessidade de tecnologia assistiva; alternativa para retornar à configuração anterior.

**Contribuição para a interação:** torna a personalização perceptível e reversível e orienta a equipe a considerar diferentes formas de acesso.

---

## Tabela de consistência entre objetivos e HTAs

| Objetivo do mapa | HTA | Relação |
|---|---|---|
| O1.1 Consultar datas e prazos | HTA 01 | O objetivo é decomposto na consulta do calendário. |
| O1.2 Localizar comunicados | HTA 02 | O objetivo é decomposto na busca e leitura de avisos. |
| O1.3 Encontrar orientação de serviço | HTA 03 | O objetivo é decomposto na descoberta de serviços e encaminhamento. |
| O1.4 Acompanhar informação | HTA 04 | O objetivo é decomposto em salvar/acompanhar, se validado. |
| O1.5 Ajustar experiência de acesso | HTA 05 | O objetivo é decomposto na configuração de acessibilidade. |

## Revisões necessárias após a pesquisa

- Confirmar se os cinco objetivos são relevantes para usuários reais.
- Substituir ou remover objetivo não sustentado por evidência.
- Confirmar se os fluxos são compatíveis com a realidade institucional.
- Incluir fonte e atualização dos dados nos fluxos em que isso for necessário.
- Atualizar os mapas para que cada HTA permaneça diretamente associado ao objetivo correspondente.
