# 5. MoLIC — Modelagem da Interação como Conversa

**MoLIC** (*Modeling Language for Interaction as Conversation*) é uma linguagem de modelagem da interação fundamentada na Engenharia Semiótica. Ela representa a interação como conversas entre a pessoa usuária e o preposto do designer (o sistema), mapeando cenas, falas, transições e caminhos alternativos, inclusive a recuperação de rupturas. É complementar aos demais artefatos de design, não um desenho de telas. [1][2]

![Diagrama de interação MoLIC](imagens/molic-diagrama.svg)

## 5.1 Escopo da conversa

A conversa modelada cobre a entrada no Conecta UFAM, a exploração de avisos, a leitura dos detalhes, a escolha de uma ação (salvar lembrete, abrir fonte ou seguir para guia de serviço), o acesso ao calendário e a busca de ajuda. Também inclui ruptura quando uma fonte institucional não abre.

## 5.2 Cenas e diálogos

| Cena | Fala da pessoa usuária (U) | Fala do preposto/sistema (D) | Signos principais |
|---|---|---|---|
| C1 — Início | “Quero encontrar uma informação acadêmica.” | “Você pode explorar avisos, agenda, oportunidades ou serviços.” | Categoria, busca, papel do usuário |
| C2 — Explorar avisos | “Mostre comunicados por assunto e data.” | “Aqui estão os avisos disponíveis, com origem e atualização.” | Aviso, categoria, curso, data, estado |
| C3 — Detalhe do aviso | “De onde vem? Qual é o prazo?” | “Esta é a fonte indicada; veja publicação, validade e próxima ação.” | Fonte, publicação, atualização, prazo, público |
| C4 — Ação | “Quero salvar ou consultar a fonte.” | “Você pode criar um lembrete ou abrir o canal institucional.” | Lembrete, link, ação |
| C5 — Calendário | “Quero acompanhar esse prazo.” | “O lembrete foi salvo no dispositivo; isso não conclui sua inscrição.” | Evento, antecedência, estado do lembrete |
| C6 — Guia de serviços | “Preciso entender matrícula ou ACC.” | “Veja o resumo, os passos e o setor que confirma as regras.” | Serviço, requisito, documento, setor |
| C7 — Ajuda/contato | “Preciso falar com o setor certo.” | “Confira o canal e horário disponíveis.” | Setor, canal, horário, protocolo |

## 5.3 Processamentos e rupturas

**P1 — validação de fonte e validade:** ao abrir um comunicado, o sistema verifica (na implementação futura) se há metadados de origem e estado atual. Se não houver validação, não usa selo de oficial.

**R1 — link indisponível:** o sistema explica que não conseguiu abrir a fonte, não declara que a operação foi concluída, mostra o resumo previamente salvo (quando disponível), indica a última atualização e oferece tentar novamente ou consultar outro canal validado.

**Conexão limitada:** itens salvos podem ser consultados localmente, acompanhados de data de atualização. O usuário deve saber que o conteúdo offline pode não refletir mudanças recentes.

## 5.4 Ontologia de signos (vocabulário do domínio)

| Signo | Significado no sistema | Origem / propriedades relevantes |
|---|---|---|
| Comunicado | Informação publicada para um público. | Setor de origem, categoria, curso/público, publicação, atualização e validade. |
| Fonte | Página, edital ou setor que sustenta o comunicado. | URL ou identificação do órgão; estado de validação. |
| Prazo | Data/horário para uma ação. | Deve ser transcrito da fonte, com fuso/local quando aplicável. |
| Oportunidade | Projeto, bolsa, pesquisa, extensão, monitoria ou pós-graduação. | Edital, responsável, requisitos e período de inscrição. |
| Serviço | Procedimento como matrícula, ACC, colação ou documento. | Setor responsável, pré-requisitos, documentos e versão da orientação. |
| Lembrete | Registro pessoal de uma data. | Configuração do usuário; não equivale a inscrição ou protocolo. |
| Contato | Canal de atendimento do setor responsável. | Horário e última verificação do canal. |
| Estado de conexão | Situação online/offline do conteúdo. | Última sincronização; alerta de conteúdo possivelmente desatualizado. |

## 5.5 Caminhos alternativos

- **Busca direta:** a pessoa pode iniciar por busca ou categoria.
- **Atalho ubíquo:** Avisos, Agenda, Oportunidades e Ajuda permanecem acessíveis pela navegação principal.
- **Sem resultado:** limpar filtros, sugerir categoria próxima e explicar que não foi encontrado conteúdo; não inventar aviso.
- **Link quebrado:** tentar novamente, abrir conteúdo salvo ou selecionar canal alternativo validado.
- **Dúvida não resolvida:** ir do guia do serviço para o setor responsável.

## 5.6 Relação com os HTAs

Os HTAs descrevem como a pessoa executa uma tarefa. A MoLIC complementa esse detalhamento mostrando sobre quais assuntos a pessoa e o sistema conversam, quais signos são trocados e como a conversa pode mudar ou se recuperar de uma ruptura. O fluxo abrange os objetivos dos HTAs 01, 02, 04 e 05; o catálogo de oportunidades do HTA 03 é uma cena/área de consulta a ser detalhada no mesmo padrão de conversa.

## Referências

[1] de Paula, M. G.; Barbosa, S. D. J. **MoLIC: A Modeling Language for Interaction as Conversation.** CLIHC, 2005. [PDF](https://www-di.inf.puc-rio.br/~simone/publications/p109-de_paula_CLIHC_2005.pdf).

[2] Sociedade Brasileira de Computação. **Livro dos Tutoriais — Design da Interação Humano-Computador com MoLIC.** XIII Simpósio Brasileiro sobre Fatores Humanos em Sistemas Computacionais, 2014. [PDF](https://comissoes.sbc.org.br/ce-ihc/wp-content/uploads/2018/04/Livro_Tutoriais_IHC2014.pdf).
