# 4. HTAs — Análise Hierárquica de Tarefas

Este documento apresenta cinco HTAs do portal universitário, alinhados aos cinco objetivos funcionais listados no índice do repositório: **Consultar comunicação, Lembretes, Oportunidades, Serviços e Contatos**. Cada HTA é acompanhado do respectivo mapa de objetivos na página de mesmo nome do arquivo Draw.io.

Os mapas apresentam objetivos em nível alto; os HTAs detalham as tarefas, subtarefas e planos de execução. Essa separação mantém a distinção solicitada no enunciado da disciplina. As ações que não aparecem confirmadas nas evidências da pesquisa foram registradas como propostas a validar, e não como funcionalidades já existentes.

## Como ler os diagramas

- **0** representa o objetivo/tarefa principal.
- Os números **1, 2, 3...** identificam subtarefas necessárias para alcançar o objetivo.
- Os planos explicam a ordem de execução e as condições para percorrer caminhos alternativos.
- Os blocos de exceção representam situações em que o usuário precisa corrigir a busca, tentar novamente ou retornar sem perder o contexto.

## Relação com as personas

| Persona | Perfil observado nas evidências | Relação com os HTAs |
|---|---|---|
| Rainer Xavier de Amorim | Professor coordenador de curso de Sistemas de Informação | Comunicação institucional e orientação/consulta de serviços e contatos |
| Bruno de Sousa Gomes | Estudante de Engenharia de Produção, 20 anos | Comunicação, lembretes, oportunidades, serviços e contatos |
| Stephany Teixeira da Silva | Estudante de Farmácia; necessidade de acessibilidade visual registrada como baixa visão/daltonismo | Todas as tarefas, com atenção especial à acessibilidade em cada fluxo |
| Milena Correia Varejão | Estudante de Farmácia, 26 anos | Comunicação, lembretes, oportunidades, serviços e contatos |
| Nayra Santos da Silva | Egressa de Matemática e Física, 25 anos | Oportunidades, comunicação e acesso a serviços/contatos para manter vínculo |

Os perfis acima foram sintetizados das personas fornecidas. A relação funcional é uma interpretação de design para orientar a modelagem; deve ser revista pela equipe à luz das entrevistas completas.

## HTA 01 — Consultar comunicação

**Objetivo principal:** Consultar comunicados institucionais e do curso para manter-se informado sobre avisos, orientações e prazos relevantes.

**Personas relacionadas:** Estudantes (Bruno, Stephany e Milena) como público leitor; Rainer como possível emissor/representante institucional, conforme permissões do portal.

**Mapa de objetivos (resumo):**
1. Acompanhar informações oficiais da universidade e do curso.
2. Identificar comunicados relevantes para sua situação acadêmica.
3. Compreender orientações, datas e documentos associados aos avisos.

**Decomposição hierárquica:**

| Número | Subtarefa | Descrição / resultado esperado |
|---|---|---|
| 1 | **Acessar o portal** | Abrir a página inicial do ambiente institucional. |
| 2 | **Acessar a área “Comunicação”** | Selecionar o item de navegação correspondente. |
| 3 | **Localizar comunicados relevantes** | Percorrer a lista e, quando disponível, filtrar por curso, categoria, período ou palavra-chave. |
| 4 | **Abrir um comunicado** | Selecionar o aviso desejado para visualizar seu conteúdo completo. |
| 5 | **Interpretar as informações do comunicado** | Identificar assunto, público-alvo, conteúdo, datas, orientações e eventuais anexos. |
| 6 | **Consultar anexos ou retornar à lista** | Abrir os arquivos disponibilizados ou voltar à listagem para consultar outro comunicado. |

**Plano de operação do HTA:** Plano 0: executar 1 e 2; em seguida 3. Se a lista apresentar resultados, executar 4 e 5. Se houver anexo pertinente, executar 6 para consultá-lo. Se não houver resultados, ajustar os filtros ou remover a busca e repetir 3. Ao terminar, retornar à lista ou à página inicial.

**Caminhos alternativos e tratamento de exceções:**
- Nenhum comunicado encontrado: informar ausência de resultados e permitir limpar/alterar filtros.
- Comunicado indisponível: informar o problema e oferecer retorno à listagem.
- Anexo não abre: preservar o contexto do comunicado e oferecer nova tentativa ou retorno.

**Considerações de acessibilidade:** A lista e o detalhe devem ter títulos claros, hierarquia visual, foco de teclado visível, texto redimensionável e identificação por texto (não apenas por cor). Para Stephany, disponibilizar contraste adequado e evitar informação transmitida exclusivamente por cor.

**Premissas a validar:** A existência de filtros, anexos e marcação de leitura é tratada como possibilidade de interface a validar; não foi possível confirmar todas essas funções nas evidências recebidas.

---

## HTA 02 — Lembretes

**Objetivo principal:** Consultar e organizar lembretes pessoais relacionados a compromissos, atividades e prazos acadêmicos.

**Personas relacionadas:** Bruno, Milena e Stephany, que conciliam atividades acadêmicas; o coordenador Rainer pode consultar lembretes próprios se o recurso for disponibilizado a perfis docentes.

**Mapa de objetivos (resumo):**
1. Manter prazos e compromissos acadêmicos visíveis.
2. Criar e atualizar lembretes pessoais.
3. Acompanhar lembretes pendentes e concluídos.

**Decomposição hierárquica:**

| Número | Subtarefa | Descrição / resultado esperado |
|---|---|---|
| 1 | **Acessar o portal** | Abrir a página inicial. |
| 2 | **Acessar “Lembretes”** | Selecionar a funcionalidade no menu ou atalho. |
| 3 | **Consultar a lista de lembretes** | Visualizar itens organizados por data, situação ou prioridade, se esses critérios estiverem disponíveis. |
| 4 | **Iniciar a criação ou edição** | Escolher adicionar novo lembrete ou selecionar um lembrete existente para alterar. |
| 5 | **Preencher os dados do lembrete** | Informar título, descrição/contexto e data ou prazo; preencher horário e categoria quando aplicável. |
| 6 | **Salvar e conferir o lembrete** | Acionar salvar e verificar se o item aparece na lista com os dados corretos. |
| 7 | **Atualizar a situação do lembrete** | Marcar como concluído, editar ou excluir conforme a necessidade. |

**Plano de operação do HTA:** Plano 0: executar 1 e 2. Para apenas consultar, executar 3 e encerrar. Para criar, executar 4, 5 e 6. Para alterar item existente, selecionar em 3, executar 4, corrigir 5 e confirmar em 6. Quando o lembrete não for mais necessário, executar 7 e confirmar a ação se houver exclusão.

**Caminhos alternativos e tratamento de exceções:**
- Dados obrigatórios ausentes ou data inválida: destacar o campo, explicar a correção e manter os dados já preenchidos.
- Falha ao salvar: informar que a operação não foi concluída e permitir nova tentativa sem apagar o formulário.
- Exclusão: pedir confirmação antes de remover o item.

**Considerações de acessibilidade:** Campos com rótulos persistentes, formato de data explícito, mensagens de erro junto ao campo e navegação por teclado. Não usar somente cores para distinguir pendente/concluído; usar texto e ícone acompanhados de rótulo.

**Premissas a validar:** A criação, edição, conclusão e exclusão são propostas funcionais coerentes com o nome “Lembretes”, mas devem ser confirmadas com a equipe/cliente. Notificações automáticas e sincronização com calendário não foram presumidas.

---

## HTA 03 — Oportunidades

**Objetivo principal:** Encontrar oportunidades acadêmicas e profissionais compatíveis com interesses, perfil e momento de formação.

**Personas relacionadas:** Nayra (egressa que deseja manter vínculo com oportunidades), Bruno (estudante de Engenharia de Produção), Milena e Stephany (estudantes de Farmácia).

**Mapa de objetivos (resumo):**
1. Descobrir oportunidades relevantes para sua formação ou trajetória profissional.
2. Avaliar requisitos, público-alvo e prazos antes de decidir participar.
3. Guardar ou acessar as informações necessárias para se candidatar.

**Decomposição hierárquica:**

| Número | Subtarefa | Descrição / resultado esperado |
|---|---|---|
| 1 | **Acessar o portal** | Abrir a página inicial. |
| 2 | **Acessar “Oportunidades”** | Selecionar a área no menu principal. |
| 3 | **Definir critérios de busca** | Escolher categoria ou informar palavra-chave; filtrar por área, público, modalidade ou prazo, se disponível. |
| 4 | **Explorar os resultados** | Percorrer os cartões ou registros e comparar título, instituição responsável e prazo exibido. |
| 5 | **Abrir uma oportunidade** | Selecionar um resultado para consultar a descrição completa. |
| 6 | **Verificar elegibilidade e condições** | Ler público-alvo, requisitos, documentos, etapas, local/modalidade e data-limite. |
| 7 | **Guardar ou seguir para a candidatura** | Salvar a referência, quando disponível, ou acessar o canal oficial de inscrição informado. |

**Plano de operação do HTA:** Plano 0: executar 1 e 2. Executar 3 quando desejar restringir resultados; depois 4. Se encontrar item de interesse, executar 5 e 6. Se atender aos critérios, executar 7. Se não atender ou não houver interesse, retornar a 4 e escolher outro item. Se não houver resultados, ajustar 3 e pesquisar novamente.

**Caminhos alternativos e tratamento de exceções:**
- Busca sem resultado: permitir remover filtros ou alterar palavras-chave.
- Oportunidade encerrada: apresentar o estado/prazo de forma explícita e não induzir à candidatura.
- Link externo indisponível: informar a falha e manter visíveis os dados principais para consulta posterior.
- Requisitos não atendidos: permitir retornar à lista sem iniciar candidatura.

**Considerações de acessibilidade:** Filtros devem ter nomes compreensíveis; prazo e elegibilidade precisam aparecer como texto. Fornecer alternativa textual para ícones e imagens e garantir leitura por teclado/leitor de tela.

**Premissas a validar:** Categorias como estágio, bolsa, pesquisa, extensão, eventos ou emprego são exemplos de classificação a validar. A candidatura pode ocorrer em plataforma externa; não foi presumido envio de candidatura dentro do portal.

---

## HTA 04 — Serviços

**Objetivo principal:** Localizar informações sobre serviços universitários e compreender como solicitar atendimento ou iniciar um procedimento.

**Personas relacionadas:** Estudantes e egressos (Bruno, Stephany, Milena e Nayra); Rainer como perfil que pode orientar sobre serviços acadêmicos, conforme escopo institucional.

**Mapa de objetivos (resumo):**
1. Identificar o serviço adequado à necessidade acadêmica ou administrativa.
2. Compreender requisitos, documentos e etapas do atendimento.
3. Acessar o canal correto para solicitar o serviço ou obter orientação.

**Decomposição hierárquica:**

| Número | Subtarefa | Descrição / resultado esperado |
|---|---|---|
| 1 | **Acessar o portal** | Abrir a página inicial. |
| 2 | **Acessar “Serviços”** | Selecionar a área de serviços. |
| 3 | **Localizar o serviço desejado** | Percorrer categorias ou usar busca por nome/necessidade. |
| 4 | **Abrir a descrição do serviço** | Consultar finalidade, setor responsável, público atendido e canais de atendimento. |
| 5 | **Verificar requisitos e procedimento** | Ler documentos necessários, etapas, prazos, condições e eventuais restrições. |
| 6 | **Acessar o canal de solicitação** | Abrir formulário, sistema institucional ou orientação de atendimento indicada. |
| 7 | **Conferir as instruções finais** | Verificar se há confirmação, protocolo ou orientação de acompanhamento fornecida pelo canal responsável. |

**Plano de operação do HTA:** Plano 0: executar 1 e 2. Executar 3 e selecionar o serviço. Em seguida executar 4 e 5. Se a solicitação for realizada no próprio portal, seguir as instruções do formulário e confirmar o envio; caso contrário, executar 6 para acessar o canal oficial. Executar 7 para conferir o próximo passo. Se o serviço não corresponder à necessidade, retornar a 3.

**Caminhos alternativos e tratamento de exceções:**
- Serviço não localizado: apresentar orientação para tentar outro termo/categoria ou consultar contatos.
- Requisitos não atendidos: explicar a condição e indicar o setor/canal responsável, quando essa informação existir.
- Canal externo indisponível: informar indisponibilidade e preservar o endereço/identificação do serviço para nova tentativa.

**Considerações de acessibilidade:** Descrições em linguagem simples, listas de documentos e etapas numeradas; links com nomes descritivos; formulários acessíveis e mensagens de erro acionáveis.

**Premissas a validar:** O portal pode funcionar como catálogo e encaminhador de serviços, sem necessariamente executar todos os procedimentos internamente. Protocolo e acompanhamento só devem ser descritos como existentes quando confirmados pelo serviço real.

---

## HTA 05 — Contatos

**Objetivo principal:** Encontrar o canal de contato correto de uma unidade, setor ou pessoa vinculada à universidade.

**Personas relacionadas:** Todos os perfis: estudantes, egressos e representante docente/coordenador Rainer.

**Mapa de objetivos (resumo):**
1. Identificar a unidade ou pessoa capaz de responder à necessidade.
2. Consultar canais e informações de atendimento confiáveis.
3. Iniciar contato pelo meio adequado.

**Decomposição hierárquica:**

| Número | Subtarefa | Descrição / resultado esperado |
|---|---|---|
| 1 | **Acessar o portal** | Abrir a página inicial. |
| 2 | **Acessar “Contatos”** | Selecionar a área de contatos. |
| 3 | **Definir o destino da busca** | Escolher unidade/setor ou procurar por nome, curso ou assunto. |
| 4 | **Localizar o contato correspondente** | Percorrer os resultados e conferir a identificação da unidade/pessoa. |
| 5 | **Consultar os dados de atendimento** | Verificar e-mail, telefone, endereço, horário e canal disponível, conforme cadastro. |
| 6 | **Escolher o canal adequado** | Selecionar o meio mais apropriado para o tipo de solicitação. |
| 7 | **Iniciar contato ou retornar** | Abrir o canal selecionado ou voltar aos resultados para escolher outro contato. |

**Plano de operação do HTA:** Plano 0: executar 1 e 2. Executar 3 e 4 para localizar o destino. Antes de contatar, executar 5 para validar se o canal e o horário são adequados. Executar 6 e 7. Se o resultado estiver incorreto ou desatualizado, retornar à busca e selecionar outro registro ou informar a necessidade de correção cadastral, se houver esse mecanismo.

**Caminhos alternativos e tratamento de exceções:**
- Nenhum contato encontrado: permitir nova busca por setor, curso ou assunto.
- Informação incompleta: sinalizar quais dados não estão disponíveis e oferecer outro canal cadastrado.
- Canal indisponível: permitir retorno ao registro e escolha de alternativa.

**Considerações de acessibilidade:** Informações de contato copiáveis e selecionáveis, links claramente nomeados, telefone/e-mail apresentados em texto e compatibilidade com teclado e leitor de tela.

**Premissas a validar:** A busca por setor, curso ou nome e os campos de horário/endereço são propostas de organização. A existência de botão para reportar contato desatualizado deve ser confirmada.

---

## Verificação de consistência

| HTA | Objetivo de alto nível representado no mapa | Resultado detalhado no HTA |
|---|---|---|
| HTA 01 — Consultar comunicação | Acompanhar informações oficiais da universidade e do curso. | Consultar comunicados institucionais e do curso para manter-se informado sobre avisos, orientações e prazos relevantes. |
| HTA 02 — Lembretes | Manter prazos e compromissos acadêmicos visíveis. | Consultar e organizar lembretes pessoais relacionados a compromissos, atividades e prazos acadêmicos. |
| HTA 03 — Oportunidades | Descobrir oportunidades relevantes para sua formação ou trajetória profissional. | Encontrar oportunidades acadêmicas e profissionais compatíveis com interesses, perfil e momento de formação. |
| HTA 04 — Serviços | Identificar o serviço adequado à necessidade acadêmica ou administrativa. | Localizar informações sobre serviços universitários e compreender como solicitar atendimento ou iniciar um procedimento. |
| HTA 05 — Contatos | Identificar a unidade ou pessoa capaz de responder à necessidade. | Encontrar o canal de contato correto de uma unidade, setor ou pessoa vinculada à universidade. |

## Observação metodológica

Os diagramas representam uma proposta de interação derivada das personas, da estrutura de repositório apresentada e dos nomes dos cinco HTAs indicados no material enviado. Não substituem a validação com o cliente nem afirmam que filtros, notificações, formulários, protocolos ou integrações já existam no sistema. A equipe deve confirmar esses pontos antes da entrega final.
