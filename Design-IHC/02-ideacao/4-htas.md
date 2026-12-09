# HTAs — Hierarchical Task Analysis

O enunciado exige pelo menos cinco HTAs, cada um associado a um objetivo do mapa. Os pares visuais abaixo colocam **o objetivo à esquerda** e **a decomposição da tarefa à direita**, como solicitado. Cada plano define uma sequência principal e alternativas de recuperação.

## Visão geral de alinhamento

| HTA | Objetivo do mapa | Persona/papel principal | Resultado esperado |
|---|---|---|---|
| 01 | Acessar comunicados confiáveis | EC / EA / EG | Encontrar e interpretar um aviso com fonte e validade. |
| 02 | Acompanhar datas acadêmicas | EC / EA | Entender e acompanhar um prazo por lembrete. |
| 03 | Descobrir projetos e bolsas | EC / EA; EG para pós/oportunidades | Encontrar oportunidade e conferir critérios na fonte. |
| 04 | Entender e acessar serviços acadêmicos | EC / EA | Compreender orientação e próximo passo. |
| 05 | Identificar canal de atendimento confiável | EC / EA | Localizar setor e canal atualizado para dúvida. |

---

## HTA 01 — Consultar comunicado oficial

![Objetivo e HTA 01 lado a lado](imagens/hta-01-par.svg)

<img width="1600" height="327" alt="1" src="https://github.com/user-attachments/assets/12fa5248-a74d-42aa-8f8c-73076bab728d" />


**Propósito.** Ajudar a pessoa a localizar um comunicado e avaliar se ele é aplicável e atual. O detalhe deve expor fonte, data e validade, pois os relatos descrevem mensagens perdidas e links que podem falhar.

**Decomposição.**

- **1.0** Localizar um comunicado.
- **1.1** Abrir a área de avisos.
- **1.2** Escolher categoria ou usar a busca.
- **1.3** Analisar lista por data e relevância.
- **1.4** Abrir um comunicado.
- **1.5** Conferir fonte, publicação e validade.
- **1.6** Abrir a fonte institucional quando necessário.

**Plano 0.** Executar 1.1–1.5; opcionalmente executar 1.2 antes de 1.3. Se o comunicado estiver expirado, mostrar estado “encerrado” e não tratá-lo como atual. Se o link falhar, apresentar resumo salvo (quando existir), indicar a falha e oferecer nova tentativa.

**Decisões e exceções.** A pessoa pode navegar por categoria ou busca. Se nenhum resultado for encontrado, oferecer limpar filtros e consultar categorias relacionadas. Se a fonte não estiver validada, o aviso não deve receber selo de oficial.

## HTA 02 — Organizar prazo e lembrete

![Objetivo e HTA 02 lado a lado](imagens/hta-02-par.svg)

<img width="1600" height="370" alt="2" src="https://github.com/user-attachments/assets/a3d5e635-a30f-4cf5-b9aa-a8795cdd6cab" />


**Propósito.** Permitir que o estudante acompanhe datas acadêmicas sem depender apenas de mensagens repetidas no WhatsApp.

**Decomposição.**

- **2.0** Acompanhar um prazo acadêmico.
- **2.1** Abrir calendário ou comunicado.
- **2.2** Identificar data, horário e ação exigida.
- **2.3** Verificar se a data foi alterada.
- **2.4** Salvar lembrete pessoal.
- **2.5** Escolher antecedência e canal.
- **2.6** Revisar ou remover o lembrete.

**Plano 0.** Executar 2.1–2.4; se desejar, executar 2.5. Revisar ou remover com 2.6 quando necessário. Se a data oficial mudar, sinalizar atualização e solicitar confirmação do lembrete.

**Decisões e exceções.** O aplicativo diferencia “salvei um lembrete” de “realizei minha matrícula/inscrição”. O lembrete deve apontar sua fonte e registrar se a data mudou; qualquer notificação futura depende de integração técnica validada.

## HTA 03 — Descobrir projetos e bolsas

![Objetivo e HTA 03 lado a lado](imagens/hta-03-par.svg)

<img width="1600" height="311" alt="3" src="https://github.com/user-attachments/assets/0a0aded5-98a7-4d21-a3e3-cb0d0c2768c8" />


**Propósito.** Tornar mais fácil descobrir pesquisa, extensão, monitoria, bolsas e oportunidades que, segundo os participantes, podem não chegar a todos. Para egressos, o mesmo catálogo pode receber uma categoria de pós-graduação/oportunidades, após validação.

**Decomposição.**

- **3.0** Encontrar oportunidade adequada.
- **3.1** Abrir a área de oportunidades.
- **3.2** Selecionar tipo (pesquisa, extensão, monitoria, bolsa).
- **3.3** Filtrar por curso/área ou prazo.
- **3.4** Abrir detalhes da oportunidade.
- **3.5** Conferir requisitos, responsável e prazo.
- **3.6** Acessar instruções oficiais de inscrição.

**Plano 0.** Executar 3.1–3.4; então 3.5 e 3.6. A plataforma apenas organiza e encaminha para o canal responsável.

**Decisões e exceções.** Se não houver confirmação de elegibilidade, exibir “consulte o edital/responsável”. Não inferir critério de curso, coeficiente ou disponibilidade de vaga. O anúncio deve ter data de atualização e prazo de encerramento.

## HTA 04 — Entender serviço acadêmico

![Objetivo e HTA 04 lado a lado](imagens/hta-04-par.svg)

<img width="1600" height="293" alt="4" src="https://github.com/user-attachments/assets/d3ff46b9-923d-47b1-b114-7c15ca3c807a" />


**Propósito.** Apoiar estudantes que relataram dúvidas sobre matrícula, ACC, créditos, optativas, aproveitamento de estudos, colação e documentos.

**Decomposição.**

- **4.0** Resolver uma dúvida de serviço.
- **4.1** Abrir guia de serviços.
- **4.2** Selecionar serviço (matrícula, ACC, colação etc.).
- **4.3** Ler resumo e pré-requisitos.
- **4.4** Consultar passo a passo e documentos.
- **4.5** Identificar setor responsável.
- **4.6** Abrir canal institucional para concluir.

**Plano 0.** Executar 4.1–4.5; se a dúvida persistir, executar 4.6. Regras, documentos e prazos precisam ser confirmados na fonte oficial.

**Decisões e exceções.** Guias devem mostrar a data de revisão. Quando não houver conteúdo validado, informar que a orientação está pendente e encaminhar para o setor apropriado, sem inventar procedimentos.


# HTA 05 — Pedir orientação ao setor

**Objetivo e HTA 05 lado a lado**
![Diagrama HTA](./imagens/hta5.svg)


<img width="1600" height="371" alt="5" src="https://github.com/user-attachments/assets/8c8dc630-960f-4d31-be56-382652cd1c91" />


**Propósito.** Reduzir a dependência de números de contato desatualizados ou de a coordenação servir como intermediária. A pessoa precisa identificar quem responde pelo assunto e qual canal está vigente.

**Decomposição.**

- **5.0** Buscar orientação institucional.
- **5.1** Abrir contatos/ajuda.
- **5.2** Escolher assunto ou setor.
- **5.3** Verificar horário, canal e responsável.
- **5.4** Escolher contato disponível.
- **5.5** Preparar contexto e anexos necessários.
- **5.6** Registrar protocolo ou retorno, quando existir.

**Plano 0.** Executar 5.1–5.4 e então 5.5. Executar 5.6 somente se o canal externo disponibilizar protocolo ou confirmação.

**Decisões e exceções.** Se o contato estiver desatualizado ou não responder, oferecer alternativa previamente validada. Não simular envio de solicitação nem exibir dados pessoais de servidores.

## Como os HTAs orientam o protótipo

| Padrão que se repete | Decisão no protótipo |
|---|---|
| A pessoa precisa saber onde está e qual é o próximo passo. | Títulos descritivos e hierarquia visual constante. |
| A informação pode estar vencida ou ter sido alterada. | Fonte, publicação, atualização e validade em campos separados. |
| A rede pode falhar. | Mensagens de recuperação e proposta de cache identificada. |
| A tarefa pode terminar fora do aplicativo. | Rótulo claro de encaminhamento; não prometer operação externa. |
| A pessoa pode ter necessidades de acessibilidade. | Rótulos textuais, contraste, foco visível e não depender só de cor. |

## Nota de método

Os HTAs modelam tarefas pretendidas para o sistema proposto. Não significam que a plataforma exista ou que os fluxos tenham sido testados. As etapas dependentes de fontes, notificações, integração e canais institucionais continuam condicionadas à validação.

<img width="2432" height="1032" alt="hta-01-consultar-comunicado drawio" src="https://github.com/user-attachments/assets/cd77ef7a-e0aa-4301-af02-61078d332684" />

