# MoLIC — Modelo de interação por conversas

## Objetivo do modelo
Representar a interação como conversa entre o estudante e o preposto do designer (Campus em Dia). O modelo descreve como o usuário expressa metas, como o sistema responde e como são tratadas rupturas de comunicação.

## Cenas e diálogos
| Cena | Fala do usuário | Resposta do sistema / signos | Saída / próxima cena |
|---|---|---|---|
| Entrada / Início | “Quero encontrar uma informação.” | Apresenta busca, Avisos, Calendário, Serviços, Oportunidades, Ajuda e Acessibilidade. | Avisos, Calendário, Serviços, Oportunidades, Ajuda ou Acessibilidade. |
| Avisos | “Quero ver avisos sobre matrícula.” | Lista por data e categoria; exibe filtros e estado de atualização. | Seleciona aviso ou refina busca. |
| Detalhe do aviso | “Quero saber se esse aviso é válido para mim.” | Mostra resumo, público-alvo, publicação, vigência, atualização e fonte. | Abre fonte oficial; salva/compartilha; retorna. |
| Calendário | “Quero saber os próximos prazos.” | Mostra mês e lista; cada evento tem data, descrição e fonte. | Abre evento ou salva lembrete. |
| Serviços | “Como faço a matrícula/ACC/documento?” | Explica requisitos, período, passos, setor e sistema responsável. | Abre eCampus ou canal oficial; volta ao guia. |
| Oportunidades | “Quero encontrar projeto ou bolsa.” | Lista oportunidades com tipo, prazo, elegibilidade e edital. | Abre edital/contato oficial. |
| Ajuda e contatos | “Quem pode responder minha dúvida?” | Mostra setor, canal e última atualização conhecida. | Abre canal oficial ou reporta contato inválido. |
| Acessibilidade | “Preciso aumentar o texto/contraste.” | Exibe preferências e aplica ajustes visuais. | Retorna à cena anterior com preferência ativa. |
| Ruptura | “Não consigo carregar / o link não abre.” | Informa falha; não apresenta informação como atual sem verificação; mostra última atualização e alternativa se houver. | Tentar novamente, voltar ou usar canal alternativo. |

## Regras de interação e recuperação
1. O usuário sempre pode voltar à tela inicial sem perder o contexto básico.
2. A fonte oficial e a data de atualização aparecem no detalhe do conteúdo.
3. Se um conteúdo não puder ser confirmado, o sistema deve sinalizar “pendente de confirmação”.
4. Quando a fonte externa estiver indisponível, o sistema não deve simular sucesso nem substituir o sistema institucional.
5. A acessibilidade pode ser acessada em qualquer tela.
6. A interface não usa cor como único indicador de prazo, prioridade ou status.

**Diagrama:** `../evidencias/diagramas/imagens/molic_campus_em_dia.png`.
