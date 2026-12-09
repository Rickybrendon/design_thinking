# 5. MoLIC — Modelo de Interação como Conversa

Este documento descreve os diálogos centrais propostos para o portal universitário. O modelo organiza a interação como uma conversa entre usuário e sistema: o usuário expressa uma intenção por meio de uma fala/ação, o sistema responde com informação ou possibilidade de ação e a conversa pode prosseguir, retornar ou se recuperar de uma ruptura.

Os cinco fluxos correspondem aos cinco HTAs: Consultar comunicação, Lembretes, Oportunidades, Serviços e Contatos. Os diagramas editáveis estão no arquivo `diagramas/5-molic-fluxos.drawio`.

## Convenções adotadas

- **Cena:** contexto em que o usuário trata de um objetivo específico (ex.: lista de comunicados ou detalhe de oportunidade).
- **Fala do usuário (U):** intenção ou ação expressa na interface (selecionar, pesquisar, abrir, salvar, voltar).
- **Fala do sistema (S):** resposta da interface (apresentar lista, confirmar, validar, explicar, encaminhar).
- **Transição:** passagem entre cenas iniciada por uma ação do usuário ou por uma resposta do sistema.
- **Ruptura e recuperação:** situação em que a conversa não pode continuar como esperado e a interface explica o problema e oferece um caminho de correção/retorno.

## Cena de entrada compartilhada

**Página inicial do portal.** O sistema apresenta os principais pontos de navegação. O usuário seleciona Comunicação, Lembretes, Oportunidades, Serviços ou Contatos. Cada seleção inicia a conversa específica descrita a seguir. Não foi modelada uma autenticação obrigatória porque as evidências fornecidas não confirmam se todos os conteúdos exigem login; caso o projeto possua área restrita, a autenticação deve ser inserida como pré-condição ou cena adicional.

## Fluxo — Consultar comunicação

**Cena de entrada:** Página inicial do portal

**Transição de entrada:** Usuário seleciona “Comunicação” no menu ou atalho.

**Cena principal:** Comunicação — lista de avisos

**Resposta inicial do sistema:** O sistema apresenta avisos disponíveis, indicando assunto, data e unidade/curso relacionado quando essa informação estiver cadastrada.

**Diálogo principal:**

| Ordem | Fala/ação | Descrição da interação |
|---:|---|---|
| 1 | **U: localizar aviso** | O usuário percorre a lista ou informa palavra-chave/critério de filtro. |
| 2 | **S: apresentar resultados** | O sistema atualiza a lista e mantém os critérios de busca visíveis. |
| 3 | **U: abrir comunicado** | O usuário seleciona um aviso. |
| 4 | **S: apresentar detalhe** | O sistema exibe conteúdo, público-alvo, datas, orientações e anexos disponíveis. |
| 5 | **U: consultar anexo/retornar** | O usuário abre o anexo ou retorna à lista. |
| 6 | **S: confirmar contexto** | O sistema abre o arquivo ou retorna à lista preservando os filtros, quando possível. |

**Rupturas e recuperação:**
- Busca vazia: comunicar “nenhum comunicado encontrado” e permitir revisar os critérios.
- Conteúdo/anexo indisponível: informar a falha, manter o contexto e oferecer retorno ou nova tentativa.

**Relação com o HTA:** o fluxo cobre as subtarefas descritas no HTA correspondente e mantém os mesmos objetivos e nomes de funcionalidade.

---

## Fluxo — Lembretes

**Cena de entrada:** Página inicial do portal

**Transição de entrada:** Usuário seleciona “Lembretes”.

**Cena principal:** Lembretes — lista pessoal

**Resposta inicial do sistema:** O sistema apresenta os lembretes do usuário e suas situações, caso a funcionalidade de organização esteja habilitada.

**Diálogo principal:**

| Ordem | Fala/ação | Descrição da interação |
|---:|---|---|
| 1 | **U: consultar lembretes** | O usuário percorre os itens da lista. |
| 2 | **S: exibir detalhes resumidos** | O sistema mostra título, data/prazo e situação, quando cadastrados. |
| 3 | **U: criar ou editar lembrete** | O usuário escolhe adicionar ou alterar um item existente. |
| 4 | **S: apresentar formulário** | O sistema apresenta campos com rótulos e indicações de preenchimento. |
| 5 | **U: informar dados e salvar** | O usuário preenche as informações e solicita gravação. |
| 6 | **S: validar e responder** | O sistema valida os dados e informa sucesso ou destaca o que precisa ser corrigido. |
| 7 | **U: concluir/alterar/excluir** | O usuário solicita atualização do estado de um lembrete existente. |
| 8 | **S: confirmar alteração** | O sistema atualiza a lista; para exclusão, solicita confirmação antes da remoção. |

**Rupturas e recuperação:**
- Data inválida/campo obrigatório: mensagem associada ao campo, com preservação do que já foi digitado.
- Falha na gravação: informar que não foi salvo e permitir tentar novamente.
- Exclusão: confirmação explícita e opção de cancelar.

**Relação com o HTA:** o fluxo cobre as subtarefas descritas no HTA correspondente e mantém os mesmos objetivos e nomes de funcionalidade.

---

## Fluxo — Oportunidades

**Cena de entrada:** Página inicial do portal

**Transição de entrada:** Usuário seleciona “Oportunidades”.

**Cena principal:** Oportunidades — catálogo

**Resposta inicial do sistema:** O sistema apresenta oportunidades disponíveis e os critérios de busca que estiverem configurados.

**Diálogo principal:**

| Ordem | Fala/ação | Descrição da interação |
|---:|---|---|
| 1 | **U: definir interesse** | O usuário seleciona categoria ou informa termo de busca. |
| 2 | **S: apresentar resultados** | O sistema lista oportunidades e informações resumidas. |
| 3 | **U: escolher oportunidade** | O usuário abre o item desejado. |
| 4 | **S: apresentar detalhes** | O sistema mostra descrição, público-alvo, requisitos, documentos, prazo e canal oficial de participação, conforme cadastro. |
| 5 | **U: avaliar elegibilidade** | O usuário compara os requisitos com sua situação. |
| 6 | **S: oferecer próximo passo** | O sistema apresenta o link/canal de candidatura ou opção de retornar à lista. |
| 7 | **U: seguir para o canal ou voltar** | O usuário abre o destino informado ou continua explorando. |

**Rupturas e recuperação:**
- Sem resultados: orientar a remover filtros/alterar termo.
- Prazo encerrado: destacar a condição e evitar induzir candidatura.
- Link externo indisponível: informar falha e manter detalhes da oportunidade visíveis.

**Relação com o HTA:** o fluxo cobre as subtarefas descritas no HTA correspondente e mantém os mesmos objetivos e nomes de funcionalidade.

---

## Fluxo — Serviços

**Cena de entrada:** Página inicial do portal

**Transição de entrada:** Usuário seleciona “Serviços”.

**Cena principal:** Serviços — catálogo

**Resposta inicial do sistema:** O sistema apresenta categorias ou uma lista pesquisável de serviços institucionais.

**Diálogo principal:**

| Ordem | Fala/ação | Descrição da interação |
|---:|---|---|
| 1 | **U: localizar serviço** | O usuário percorre categorias ou pesquisa por nome/necessidade. |
| 2 | **S: apresentar catálogo** | O sistema exibe resultados com nome do serviço e unidade responsável, se disponível. |
| 3 | **U: abrir serviço** | O usuário escolhe um resultado. |
| 4 | **S: explicar procedimento** | O sistema apresenta finalidade, público, documentos, etapas, prazos e canal de atendimento cadastrados. |
| 5 | **U: escolher canal** | O usuário decide iniciar o procedimento ou procurar orientação. |
| 6 | **S: encaminhar** | O sistema abre formulário/sistema institucional ou informa o canal oficial. |
| 7 | **U: prosseguir ou retornar** | O usuário segue no canal indicado ou retorna ao catálogo. |
| 8 | **S: orientar continuidade** | O sistema apresenta confirmação ou instruções disponíveis, sem afirmar protocolo quando não houver integração. |

**Rupturas e recuperação:**
- Serviço não encontrado: permitir nova busca e oferecer acesso aos contatos.
- Canal externo fora do ar: apresentar aviso e preservar a descrição do serviço.
- Requisito não atendido: explicar a condição e indicar o setor responsável quando houver informação cadastrada.

**Relação com o HTA:** o fluxo cobre as subtarefas descritas no HTA correspondente e mantém os mesmos objetivos e nomes de funcionalidade.

---

## Fluxo — Contatos

**Cena de entrada:** Página inicial do portal

**Transição de entrada:** Usuário seleciona “Contatos”.

**Cena principal:** Contatos — diretório

**Resposta inicial do sistema:** O sistema apresenta diretório de setores, unidades ou pessoas, conforme os registros disponíveis.

**Diálogo principal:**

| Ordem | Fala/ação | Descrição da interação |
|---:|---|---|
| 1 | **U: informar destino/assunto** | O usuário seleciona uma unidade ou pesquisa por nome, curso ou assunto. |
| 2 | **S: apresentar correspondências** | O sistema lista os contatos relacionados. |
| 3 | **U: selecionar contato** | O usuário abre o registro correspondente. |
| 4 | **S: exibir dados** | O sistema apresenta e-mail, telefone, endereço e horário quando cadastrados. |
| 5 | **U: escolher meio de contato** | O usuário seleciona o canal apropriado. |
| 6 | **S: abrir canal** | O sistema abre e-mail, ligação ou página externa, quando suportado. |
| 7 | **U: iniciar contato ou voltar** | O usuário prossegue no canal escolhido ou retorna aos resultados. |

**Rupturas e recuperação:**
- Nenhuma correspondência: permitir refazer a busca por setor, curso ou assunto.
- Dado ausente: sinalizar que a informação não está cadastrada e apresentar alternativas existentes.
- Canal indisponível: oferecer retorno ao registro para escolha de outro meio.

**Relação com o HTA:** o fluxo cobre as subtarefas descritas no HTA correspondente e mantém os mesmos objetivos e nomes de funcionalidade.

---

## Requisitos transversais de interação e acessibilidade

1. Toda ação precisa produzir retorno perceptível: confirmação, atualização da lista, mensagem de erro ou orientação do próximo passo.
2. Mensagens devem explicar o que ocorreu e como o usuário pode prosseguir, evitando mensagens genéricas como “erro inesperado” sem orientação.
3. A navegação deve preservar o contexto em retornos (por exemplo, filtros e termos de pesquisa), sempre que tecnicamente possível.
4. Informações relevantes não devem depender exclusivamente de cor. Situações como novo/lido, aberto/encerrado e pendente/concluído precisam de texto ou ícone acompanhado de rótulo.
5. Componentes devem permitir navegação por teclado, apresentar foco visível, rótulos associados aos campos e contraste adequado. O conteúdo deve permitir ampliação sem perda de informação, atendendo à persona que registrou necessidade visual.
6. Links para serviços ou oportunidades externas devem indicar claramente que o usuário será encaminhado para outro ambiente.

## Premissas a validar com a equipe/cliente

- Se o portal exige autenticação e quais funcionalidades são restritas por perfil.
- Se “Lembretes” permite criar, editar, concluir, excluir e/ou enviar notificações.
- Quais categorias reais existem em Oportunidades e se a candidatura ocorre no portal ou em ambiente externo.
- Se Serviços é apenas catálogo/encaminhamento ou também registra solicitações e protocolos.
- Quais atributos de contato são efetivamente mantidos (e-mail, telefone, endereço, horário) e quem é responsável pela atualização.

**Nota de rastreabilidade:** a estrutura de cinco fluxos e suas denominações foram retiradas do print de navegação do repositório enviado pelo usuário; as falas, caminhos e respostas são uma proposta de modelagem derivada das personas PATHY compartilhadas. Devem ser comparadas com o protótipo e com os dados completos da pesquisa antes da submissão.
