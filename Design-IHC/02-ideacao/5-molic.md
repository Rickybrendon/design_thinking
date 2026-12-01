# 5. MoLIC — Modelo de Interação do Campus em Dia

## 1. Finalidade

Este arquivo apresenta uma proposta inicial de modelo de interação usando conceitos de conversação entre usuário e sistema: objetivos de interação, cenas, falas, transições e tratamento de rupturas. O PDF do TP2 inclui `5-molic.md` na árvore obrigatória, mas não detalha nessa apresentação a quantidade ou o formato exigido para a MoLIC. Portanto, esta é uma complementação técnica da equipe e deve ser ajustada às orientações dadas em aula.

> **Status:** modelo conceitual inicial, não protótipo funcional. Os rótulos e caminhos serão revisados com base na pesquisa.

## 2. Atores e objetivos

- **Usuário:** estudante do ICET/UFAM.
- **Sistema:** proposta Campus em Dia.
- **Objetivos:** consultar calendário, localizar comunicados, encontrar orientações de serviços e ajustar opções de acessibilidade.

## 3. Modelo geral de conversação

```mermaid
flowchart TD
  U((Usuário inicia)) --> S0[Entrada / apresentação]
  S0 -->|Quero acessar informações| H[Início]
  H -->|Quero consultar datas| C[Calendário]
  H -->|Quero consultar avisos| A[Avisos]
  H -->|Quero orientação de serviço| V[Serviços]
  H -->|Quero ajustar acesso| X[Acessibilidade]
  C -->|Seleciono um evento| CD[Detalhe do evento]
  A -->|Seleciono um aviso| AD[Detalhe do aviso]
  V -->|Seleciono um serviço| VD[Orientação do serviço]
  CD -->|Voltar| H
  AD -->|Voltar| H
  VD -->|Abrir canal indicado| EXT[Canal oficial externo]
  X -->|Salvar preferência| H
  C -->|Não encontro resultado| E[Mensagem de orientação]
  A -->|Não encontro resultado| E
  E -->|Rever busca ou voltar| H
```

## 4. Cenas e falas

| Cena | Objetivo do usuário | Fala do usuário | Resposta/fala do sistema | Saída/transição |
|---|---|---|---|---|
| Entrada | Iniciar a consulta | “Quero acessar informações acadêmicas.” | “Bem-vindo. Escolha o que deseja consultar.” | Início |
| Início | Escolher assunto | “Quero consultar datas/avisos/serviços.” | “Estas são as seções disponíveis.” | Calendário, Avisos, Serviços ou Acessibilidade |
| Calendário | Consultar datas | “Quero ver datas de um período.” | “Apresento os eventos disponíveis e sua referência.” | Detalhe ou retorno |
| Detalhe do evento | Compreender um evento | “Quero saber mais sobre esta data.” | “Exibo descrição, período, fonte e atualização, quando disponíveis.” | Voltar ao calendário/início |
| Avisos | Localizar comunicado | “Quero encontrar um aviso.” | “Apresento avisos e opções de busca, se disponíveis.” | Detalhe do aviso ou mensagem sem resultados |
| Serviços | Obter orientação | “Quero saber como buscar este serviço.” | “Apresento a orientação e o canal oficial indicado, se confirmado.” | Orientação/direcionamento externo |
| Acessibilidade | Ajustar acesso | “Quero alterar a apresentação.” | “Apresento as opções disponíveis.” | Aplicar, manter ou desfazer |
| Ruptura/sem resultado | Recuperar-se de problema | “Não encontrei o que procurava.” | “Não encontramos resultados. Revise os termos, limpe filtros ou consulte o canal indicado.” | Nova tentativa ou início |

## 5. Detalhamento de transições e rupturas

1. **Busca sem resultado:** explicar que não houve resultado e oferecer retorno/limpeza de filtro.
2. **Link externo indisponível:** informar que o conteúdo está fora do aplicativo e orientar a consultar o canal institucional, sem simular sucesso.
3. **Fonte não confirmada:** não apresentar dado como oficial; sinalizar que a equipe precisa confirmar a informação.
4. **Preferência de acessibilidade não aplicada:** informar o estado e oferecer tentativa alternativa ou restauração.
5. **Ausência de conteúdo:** apresentar explicação clara e caminho possível, em vez de tela vazia.

## 6. Relação com os HTAs

| HTA | Cena MoLIC principal |
|---|---|
| HTA 01 — Consultar calendário | Calendário / Detalhe do evento |
| HTA 02 — Localizar comunicado | Avisos / Detalhe do aviso |
| HTA 03 — Encontrar serviço | Serviços / Orientação do serviço |
| HTA 04 — Acompanhar informação | Detalhe / opção salvar ou acompanhar (a validar) |
| HTA 05 — Ajustar acessibilidade | Acessibilidade |

## 7. Questões para validação

- Os estudantes compreendem os nomes das cenas e opções?
- As transições correspondem às expectativas dos usuários?
- Há caminhos para voltar sem perder o contexto?
- As rupturas estão explicadas em linguagem simples?
- O encaminhamento externo deixa claro que a tarefa será concluída em outro canal?

