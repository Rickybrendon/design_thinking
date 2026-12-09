<div align="center">

# ✦ Conecta UFAM
### Um ponto de acesso claro para a vida acadêmica

**Trabalho Prático 2 — Design de IHC · Interação Humano-Computador · ICET/UFAM**

![Visão geral do projeto](imagens/capa-readme.svg)

**Problema investigado:** informações acadêmicas dispersas, prazos que se perdem, dúvidas sobre serviços e dificuldade para descobrir oportunidades.

</div>

---

## Visão geral

O **Conecta UFAM** é uma proposta conceitual de aplicativo que organiza comunicados acadêmicos, calendário e lembretes, oportunidades de pesquisa/extensão/bolsas e orientações de serviços. A solução parte das entrevistas fornecidas pela equipe e busca tornar visíveis a **origem**, a **data de atualização**, a **validade** e o **próximo passo** de cada informação.

> **Importante:** este trabalho é um conceito acadêmico. Não é um aplicativo oficial da UFAM, não está integrado ao eCampus/SEI e não publica editais reais. Toda informação demonstrativa nos protótipos está identificada como exemplo.

## A solução em uma tela

![Tela conceitual do Conecta UFAM](03-prototipacao/imagens/tela-conecta-ufam.svg)

A navegação proposta privilegia quatro entradas constantes: **Avisos**, **Agenda**, **Oportunidades** e **Serviços**. A busca e os filtros reduzem a necessidade de percorrer grupos extensos. A interface evita depender apenas de cores para comunicar estados e deixa explícita a fonte de cada conteúdo.

## O que as entrevistas indicaram

Foram analisadas **quatro entrevistas com usuários** (três estudantes em curso e uma pessoa egressa) e **uma entrevista com representante institucional**. O levantamento é exploratório e não pretende representar estatisticamente toda a comunidade acadêmica.

<img width="1200" height="650" alt="grafico-achados" src="https://github.com/user-attachments/assets/0dfcab9d-7bbd-4676-9931-50ec5bb2745f" />


| Sinal observado | Evidência resumida | Implicação de design |
|---|---|---|
| Canais dispersos | WhatsApp apareceu em todos os relatos de usuários; Instagram também foi citado por estudantes. | Centralizar e categorizar, preservando link para a fonte oficial. |
| Projetos e oportunidades | Três dos quatro usuários relataram dificuldades ligadas a projetos, oportunidades ou sua divulgação. | Área específica com requisitos, prazo e responsável visíveis. |
| Conectividade | Três dos quatro participantes mencionaram internet/conexão como barreira. | Leitura leve, conteúdo essencial em cache e indicação de última atualização (a validar). |
| Serviços pouco claros | Relatos sobre matrícula, ACC, créditos, documentos e canais de contato. | Guias passo a passo com setor responsável e ressalva para confirmar regras oficiais. |
| Acessibilidade | Uma entrevista registrou necessidade de acessibilidade visual. | Contraste, tipografia legível, rótulos textuais e informação que não dependa apenas de cor. |

## Navegação pelo repositório

| Etapa | Conteúdo | Arquivos principais |
|---|---|---|
| **01 · Imersão** | Briefing, CSD e pesquisa com usuários. | [Briefing](01-imersao/1-briefing.md) · [Matriz CSD](01-imersao/2-matriz-csd.md) · [Pesquisa](01-imersao/3-pesquisa-com-usuario.md) |
| **02 · Ideação** | Personas PATHY, metamensagem, objetivos, HTAs e MoLIC. | [Personas](02-ideacao/1-personas.md) · [Metamensagem](02-ideacao/2-metamensagem.md) · [Mapa de objetivos](02-ideacao/3-mapa-de-objetivos.md) · [HTAs](02-ideacao/4-htas.md) · [MoLIC](02-ideacao/5-molic.md) |
| **03 · Prototipação** | Seis esboços (incluindo alternativa A/B) e protótipo visual local. | [Sketches](03-prototipacao/1-sketches.md) · [Abrir protótipo HTML](03-prototipacao/prototipo-conecta-ufam.html) |

### Acesso direto aos HTAs

- **[Abrir os cinco HTAs detalhados](02-ideacao/4-htas.md)**
- [HTA 01 — Consultar comunicado](02-ideacao/imagens/hta-01-par.svg) · [HTA 02 — Lembretes](02-ideacao/imagens/hta-02-par.svg) · [HTA 03 — Oportunidades](02-ideacao/imagens/hta-03-par.svg) · [HTA 04 — Serviços](02-ideacao/imagens/hta-04-par.svg) · [HTA 05 — Contato](02-ideacao/imagens/hta-05-par.svg)
- [Versão consolidada em PDF](../HTAs-Conecta-UFAM.pdf) *(arquivo entregue junto ao pacote)*

## Método e rastreabilidade

1. **Imersão:** síntese do briefing com representante e entrevistas semiestruturadas.
2. **CSD:** separação explícita entre certezas apoiadas por evidências, suposições de projeto e dúvidas em aberto.
3. **Personas:** três perfis compostos, com nomes fictícios e anonimização dos participantes originais; uma persona representa necessidade de acessibilidade visual relatada na pesquisa.
4. **Ideação:** metamensagem no formato da Engenharia Semiótica, mapa de objetivos sem planos operacionais, cinco HTAs alinhados e modelo de conversa MoLIC.
5. **Prototipação:** esboços de baixa fidelidade e alternativa para a tela inicial. O HTML é uma demonstração navegável adicional, não substitui os sketches exigidos.

## Organização das imagens

Cada diretório de etapa possui uma pasta `imagens/` para guardar diagramas, ilustrações e evidências. As pastas foram incluídas no pacote e contêm os artefatos produzidos nesta versão.

## Ferramentas e recursos

- Markdown e GitHub para documentação e navegação;
- SVG para gráficos, mapas, diagramas e wireframes;
- HTML, CSS e JavaScript para o protótipo local demonstrativo;
- Python para geração e verificação dos artefatos;
- ChatGPT (OpenAI) como apoio à organização textual, síntese, revisão, estruturação de diagramas e geração de código/ilustrações.

## Declaração de uso de Inteligência Artificial

Foram utilizadas ferramentas de IA, especialmente ChatGPT, como apoio à estruturação da documentação, organização das sínteses, elaboração de propostas de personas, mapas, HTAs, MoLIC, wireframes, código HTML e ilustrações. As informações empíricas apresentadas foram derivadas do arquivo **Respostas IHC.docx** fornecido pela equipe; hipóteses e lacunas estão marcadas como tais. A equipe deve revisar o conteúdo, confirmar cada interpretação com as transcrições originais e assumir integralmente a responsabilidade pelo trabalho final. As imagens de personas são ilustrações genéricas de perfis compostos, não retratos dos participantes.

## Pendências de validação antes da entrega

- Confirmar com o grupo os nomes dos seis integrantes e preencher a ata com contribuições reais, datas e evidências. O modelo de ata não foi preenchido com dados inventados.
- Anexar, se disponíveis e autorizados, registros de realização das entrevistas (por exemplo, comprovantes ou registros anonimizados), sem expor identidade ou dados pessoais.
- Validar fontes oficiais, responsáveis pela publicação, regras de matrícula/ACC, acessibilidade específica e viabilidade do modo offline.
- Substituir conteúdo demonstrativo por dados oficiais somente após autorização e validação institucional.
- Fazer revisão final pelo integrante designado como revisor e testar os links no repositório GitHub.

## Referências de origem

- **Enunciado TP2 — Design de IHC**, ICET/UFAM, Prof. Dr. Andrey Rodrigues, 25 páginas. A estrutura do repositório, as evidências obrigatórias, as dimensões PATHY, os requisitos de metamensagem, mapa, HTAs e sketches foram seguidos conforme o documento fornecido.
- **Respostas IHC.docx**, 14 páginas: entrevista de representante institucional, estudantes em curso e pessoa egressa, com datas entre 03/12/2026 e 07/12/2026.
- **Vídeo de exemplo enviado pela equipe**, 08/12/2026: referência de organização visual em tema escuro, síntese de entrevistas, cartões PATHY, tabelas de requisitos e navegação entre mapa e HTA. O conteúdo temático do vídeo não foi reutilizado; apenas sua organização foi considerada.
- Barbosa, S. D. J.; Silva, B. S. **Designing and Evaluating Interaction as Conversation** / MoLIC. Ver [artigo sobre MoLIC](https://www-di.inf.puc-rio.br/~simone/publications/p109-de_paula_CLIHC_2005.pdf) e [capítulo de tutoriais IHC (SBC)](https://comissoes.sbc.org.br/ce-ihc/wp-content/uploads/2018/04/Livro_Tutoriais_IHC2014.pdf).

---

<div align="center">

**Conecta UFAM · TP2 IHC · Universidade Federal do Amazonas**  
*Informação clara. Fonte visível. Próximo passo definido.*

</div>
