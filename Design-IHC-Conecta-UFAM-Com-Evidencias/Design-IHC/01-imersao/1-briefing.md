# 1. Briefing com o cliente

> **Objetivo:** compreender a demanda antes de definir a solução. Este documento registra a entrevista com um representante institucional e separa o que foi dito da interpretação de design. Participante identificado por código para preservar sua identidade no repositório.

## 1.1 Registro da conversa

| Campo | Registro |
|---|---|
| Código | R-01 |
| Papel | Professor coordenador de curso de Sistemas de Informação |
| Data | 04/12/2026 |
| Horário informado | 16h |
| Local | UFAM |
| Fonte | Transcrição organizada no arquivo `Respostas IHC.docx`, pp. 1–5 |
| Método | Entrevista semiestruturada, com dez perguntas abertas |

## 1.2 Roteiro utilizado

1. Por que seria importante melhorar o acesso dos estudantes às informações acadêmicas?
2. Como os estudantes recebem atualmente os avisos e comunicados da universidade?
3. Quais são as principais dificuldades dos estudantes para encontrar informações acadêmicas?
4. Quais estudantes enfrentam mais dificuldades para acessar essas informações?
5. Como os estudantes acompanham provas, trabalhos, matrículas, prazos e eventos?
6. Os estudantes encontram dificuldades para acessar serviços como matrículas, documentos e declarações?
7. Quais problemas deveriam ser resolvidos primeiro para melhorar a vida acadêmica?
8. A universidade já utiliza algum site, sistema ou aplicativo para disponibilizar essas informações? O que poderia melhorar?
9. Quais setores ou profissionais poderiam fornecer mais informações sobre esses serviços?
10. Quais cuidados e limitações devemos considerar ao propor um aplicativo, principalmente em relação à internet, acessibilidade e segurança das informações?

## 1.3 Síntese do briefing

### Demanda inicial

O representante relatou que comunicados importantes podem passar despercebidos em grupos de mensagens. Foram citados exemplos de colação de grau, solicitações, matrícula, turma extra, aproveitamento de estudos e atividades complementares. O problema inicial, portanto, é a dificuldade de fazer a informação acadêmica chegar ao estudante de maneira clara, confiável e no momento adequado.

### Para quem

Estudantes de diferentes períodos, com destaque para ingressantes/calouros; egressos que poderiam continuar recebendo informações de oportunidades; coordenações e setores que divulgam ou esclarecem comunicados.

### Problemas percebidos

- Mensagens importantes se perdem entre conversas e conteúdos não acadêmicos.
- Links e páginas institucionais podem apresentar falhas ou indisponibilidade, segundo o relato.
- Estudantes novos têm dificuldade para entender os sistemas e procedimentos.
- A informação pode ficar fragmentada entre site, grupos, Instagram, e-mail e eCampus.
- Coordenações acabam atuando como intermediárias para esclarecer assuntos que poderiam ser respondidos pelo setor responsável.
- A conectividade e a realidade de estudantes do interior precisam ser consideradas.

### Prioridades identificadas pelo representante

1. Melhorar a centralização e a clareza dos comunicados e prazos.
2. Tornar orientações de serviços e editais mais fáceis de localizar, indicando o setor responsável.
3. Dar visibilidade a bolsas, pesquisa, extensão e oportunidades.
4. Considerar acolhimento, apoio a ingressantes e comunicação com egressos.

### Fontes e sistemas mencionados

Página geral da UFAM, SEI, e-mail institucional, grupos de avisos/WhatsApp, Instagram, calendário acadêmico e canais das coordenações. O representante citou ainda a coordenação administrativa como fonte importante para assuntos de editais e auxílios.

### Padrão prévio

Já existem diversos canais digitais e presenciais. O projeto não assume que devem ser substituídos; propõe uma camada de organização e encaminhamento, condicionada à autorização e validação das fontes.

### Contato técnico / operacional

A coordenação administrativa foi mencionada como setor que detém informações de editais e auxílios. Não foi fornecido nome, telefone ou contato técnico individual.

### Restrições e cuidados

- Instabilidade de internet e de alguns sistemas/páginas.
- Necessidade de informação acessível e compreensível para ingressantes.
- Segurança e privacidade dos dados dos estudantes.
- Orçamento e disponibilidade institucional não foram detalhados; qualquer integração precisa de validação técnica.
- O aplicativo não deve apresentar como oficial uma informação sem fonte confirmada.

## 1.4 Requisitos preliminares derivados (a validar)

| ID | Requisito preliminar | Origem | Prioridade inicial |
|---|---|---|---|
| RQ-01 | Exibir comunicados por categoria, data e curso/área quando disponível. | R-01; estudantes | Alta |
| RQ-02 | Mostrar setor/fonte, data de publicação e validade em cada comunicado. | R-01; egressa | Alta |
| RQ-03 | Oferecer calendário e lembretes configuráveis. | R-01; estudantes | Alta |
| RQ-04 | Organizar oportunidades de pesquisa, extensão, bolsas e monitoria. | R-01; estudantes/egressa | Alta |
| RQ-05 | Disponibilizar guias de serviços acadêmicos e canal responsável. | R-01; estudantes | Alta |
| RQ-06 | Usar layout legível, contraste e rótulos que não dependam apenas de cores. | Entrevista U-03 | Alta |
| RQ-07 | Avaliar leitura de conteúdos essenciais com conexão instável. | R-01; U-01 a U-03 | Média/alta |
| RQ-08 | Considerar uma área de acolhimento/classificados e oportunidades para egressos como expansão futura. | R-01 | Média/futura |

## 1.5 Questões em aberto

- Quais unidades/setores assumiriam a curadoria de cada categoria?
- Quais comunicados podem ser replicados e quais devem ser apenas apontados por link?
- Como validar publicação, alteração e expiração de um prazo?
- Há autorização e meios técnicos para integração com eCampus, SEI ou sistemas institucionais?
- Quais dados pessoais seriam estritamente necessários?

## 1.6 Registros visuais das entrevistas e anonimização

Além da transcrição organizada no arquivo `Respostas IHC.docx`, a equipe forneceu o PDF `Registro das entrevistas.pdf`, composto por duas páginas com quatro registros fotográficos de conversas realizadas durante a coleta. As imagens abaixo foram extraídas desse documento e estão disponíveis na pasta `imagens/` desta etapa.

Os registros são apresentados na ordem em que aparecem no PDF original. Como o documento não associa individualmente cada fotografia a um código de participante, data ou pergunta, não atribuímos nomes nem códigos específicos às pessoas retratadas.

| Registro visual 01 — PDF, página 1 (parte superior) | Registro visual 02 — PDF, página 1 (parte inferior) |
|:---:|:---:|
| ![Registro visual 01: conversa em ambiente institucional](imagens/registro-entrevista-01.jpg) | ![Registro visual 02: conversa entre participantes](imagens/registro-entrevista-02.jpg) |
| Registro de conversa em ambiente institucional. | Registro de conversa em ambiente interno. |

| Registro visual 03 — PDF, página 2 (parte superior) | Registro visual 04 — PDF, página 2 (parte inferior) |
|:---:|:---:|
| ![Registro visual 03: conversa em área aberta](imagens/registro-entrevista-03.jpg) | ![Registro visual 04: conversa em grupo](imagens/registro-entrevista-04.jpg) |
| Registro de conversa em área aberta do campus. | Registro de conversa em grupo. |

**Cuidados com identidade e uso de imagem:** os recortes preservam as tarjas que já estavam presentes no PDF fornecido; nenhuma área coberta foi restaurada. Algumas pessoas permanecem com o rosto visível. Antes de tornar o repositório público, a equipe deve confirmar que possui autorização para divulgar as imagens ou, se necessário, anonimizar também os rostos ainda visíveis. O código R-01 continua sendo utilizado no texto para identificar o representante sem publicar seu nome.

**Fonte das fotografias:** `Registro das entrevistas.pdf`, fornecido pela equipe (2 páginas). **Fonte da síntese:** `Respostas IHC.docx`, fornecido pela equipe.
