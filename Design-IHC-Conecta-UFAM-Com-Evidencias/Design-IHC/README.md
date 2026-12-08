<div align="center">

# ✦ TP2 · Design de IHC
## Conecta UFAM
### Informação acadêmica organizada, acessível e confiável

![Capa do projeto](imagens/capa-readme.svg)

**Interação Humano-Computador · ICET/Universidade Federal do Amazonas**  
**Projeto conceitual de aplicativo — documentação das etapas de Imersão, Ideação e Prototipação**

</div>

---

## 📌 Sobre o TP2

O Trabalho Prático 2 propõe desenvolver o design de um aplicativo a partir de uma demanda real, percorrendo as etapas de **imersão, ideação e prototipação**. O objetivo é transformar o conhecimento obtido sobre o problema e seus usuários em decisões de design, demonstrando a evolução da solução.

## 📱 Sobre o aplicativo: Conecta UFAM

O **Conecta UFAM** é uma proposta acadêmica de aplicativo para facilitar o acesso dos estudantes e egressos a informações da vida universitária. A ideia surgiu das entrevistas: comunicados aparecem em canais diferentes, mensagens importantes podem se perder, alguns procedimentos acadêmicos geram dúvidas e oportunidades de pesquisa, extensão e bolsas nem sempre são encontradas com facilidade.

A proposta organiza quatro áreas principais:

- **Avisos:** comunicados institucionais organizados por assunto, com data, origem e link para a publicação oficial.
- **Agenda:** calendário acadêmico e lembretes de provas, trabalhos, matrículas e solicitações.
- **Oportunidades:** divulgação organizada de projetos, bolsas, pesquisa, extensão, estágios e oportunidades para egressos.
- **Serviços:** orientações em linguagem simples, passos, documentos e indicação do setor responsável.

> **Escopo:** Conecta UFAM é um conceito desenvolvido para fins acadêmicos. Não é um aplicativo oficial da UFAM e não possui integração com eCampus, SEI ou bases institucionais. Conteúdos exibidos nos protótipos são demonstrativos; datas, editais, contatos e regras devem ser confirmados em fontes oficiais.

![Tela conceitual do Conecta UFAM](03-prototipacao/imagens/tela-conecta-ufam.svg)

---

## 🗂️ Estrutura e resumo das etapas

### 01 — Imersão

Compreensão da demanda, do contexto de comunicação acadêmica e das dificuldades relatadas. Foram considerados **um briefing com representante institucional** e **quatro entrevistas com usuários** (três estudantes em curso e uma pessoa egressa).

| Artefato | O que apresenta | Acesso |
|---|---|---|
| Briefing com representante | Demanda, público afetado, prioridades, fontes, restrições, pontos a investigar e quatro registros fotográficos das entrevistas. | [Abrir briefing](01-imersao/1-briefing.md) |
| Matriz CSD | Certezas, suposições e dúvidas que orientam a pesquisa e a ideação. | [Abrir Matriz CSD](01-imersao/2-matriz-csd.md) · [Ver matriz](01-imersao/imagens/matriz-csd.svg) |
| Pesquisa com usuários | Roteiro, síntese das quatro entrevistas, achados e limitações da pesquisa. | [Abrir pesquisa](01-imersao/3-pesquisa-com-usuario.md) · [Ver gráfico](01-imersao/imagens/grafico-achados.svg) |

### 02 — Ideação

Transformação dos achados em perfis de usuários, mensagem de design, objetivos, tarefas e modelo de interação.

| Artefato | O que apresenta | Acesso |
|---|---|---|
| Personas PATHY | Quatro personas compostas, uma por entrevista de usuário; inclui perfil com necessidade de acessibilidade visual registrada. | [Abrir as quatro personas](02-ideacao/1-personas.md) |
| Metamensagem | Mensagem implícita que a interface comunica ao usuário, seguindo a Engenharia Semiótica. | [Abrir metamensagem](02-ideacao/2-metamensagem.md) · [Ver diagrama](02-ideacao/imagens/metamensagem.svg) |
| Mapa de objetivos | Objetivos das personas e papéis que os compartilham, sem detalhar operações. | [Abrir mapa](02-ideacao/3-mapa-de-objetivos.md) · [Ver mapa](02-ideacao/imagens/mapa-de-objetivos.svg) |
| HTAs | Cinco análises hierárquicas, cada uma associada a um objetivo e acompanhada de subtarefas e planos. | [Abrir HTAs detalhados](02-ideacao/4-htas.md) · [Abrir PDF](HTAs-Conecta-UFAM.pdf) |
| MoLIC | Modelo da interação como conversa, com caminhos e pontos de decisão. | [Abrir MoLIC](02-ideacao/5-molic.md) · [Ver diagrama](02-ideacao/imagens/molic-diagrama.svg) |

#### Acesso visual às quatro personas

| Persona | Perfil representado | Cartão PATHY |
|---|---|---|
| **Caio** | Estudante de Engenharia de Produção, 20 anos (U-01). | [Ver cartão](02-ideacao/imagens/persona-1-card.png) |
| **Lara** | Estudante de Farmácia, 26 anos (U-02). | [Ver cartão](02-ideacao/imagens/persona-2-card.png) |
| **Júlia** | Estudante de Farmácia, 19 anos; necessidade de acessibilidade visual registrada na entrevista (U-03). | [Ver cartão](02-ideacao/imagens/persona-3-card.png) |
| **Marina** | Egressa de Matemática e Física, 25 anos (U-04). | [Ver cartão](02-ideacao/imagens/persona-4-card.png) |

> Os nomes das personas são fictícios e as ilustrações são genéricas. Os perfis foram construídos com base nos relatos; características que não foram perguntadas ou registradas estão identificadas como “não investigadas”, sem completar lacunas por suposição.

#### Acesso direto aos cinco HTAs

1. [HTA 01 — Consultar comunicado oficial](02-ideacao/imagens/hta-01-par.svg)
2. [HTA 02 — Acompanhar prazos e lembretes](02-ideacao/imagens/hta-02-par.svg)
3. [HTA 03 — Encontrar projetos, bolsas e oportunidades](02-ideacao/imagens/hta-03-par.svg)
4. [HTA 04 — Consultar serviços e procedimentos acadêmicos](02-ideacao/imagens/hta-04-par.svg)
5. [HTA 05 — Solicitar orientação acadêmica](02-ideacao/imagens/hta-05-par.svg)

### 03 — Prototipação

Esboços de baixa fidelidade para representar telas reais do sistema. Foram produzidas **seis telas**, incluindo duas alternativas (A e B) para a tela inicial. A navegação HTML é uma demonstração complementar e não substitui os sketches.

| Artefato | O que apresenta | Acesso |
|---|---|---|
| Sketches | Tela inicial A, tela inicial B, agenda, oportunidades, serviços e detalhe de comunicado. | [Abrir documentação dos sketches](03-prototipacao/1-sketches.md) |
| Protótipo demonstrativo | Versão local navegável para explorar a organização proposta. | [Abrir protótipo HTML](03-prototipacao/prototipo-conecta-ufam.html) |
| Tela conceitual | Visão geral da interface proposta. | [Ver imagem](03-prototipacao/imagens/tela-conecta-ufam.png) |

---

## 🔎 Principais achados da pesquisa

A pesquisa é exploratória: os números abaixo descrevem apenas os relatos das quatro pessoas entrevistadas, não a totalidade dos estudantes da UFAM.

| Achado | Evidência no conjunto entrevistado | Decisão de design considerada |
|---|---|---|
| Canais dispersos | WhatsApp foi citado pelos quatro usuários; Instagram também apareceu nos relatos. | Reunir e categorizar informações, mantendo acesso à fonte oficial. |
| Dificuldade com projetos e oportunidades | Três dos quatro usuários relataram dificuldades relacionadas a projetos, oportunidades ou sua divulgação. | Criar uma área de oportunidades com requisitos, prazo, responsável e link de origem. |
| Conectividade | Três dos quatro usuários mencionaram problemas de internet ou sinal. | Priorizar páginas leves e avaliar recursos de leitura com conexão limitada. |
| Procedimentos pouco claros | Entrevistas citaram matrícula, ACC, créditos, aproveitamento de estudos e documentos. | Produzir guias passo a passo e indicar o setor responsável. |
| Acessibilidade visual | Uma entrevista registrou necessidade de acessibilidade visual. | Considerar contraste, ampliação de texto, rótulos e não depender apenas de cores; validar com a usuária. |

![Gráfico de achados](01-imersao/imagens/grafico-achados.svg)

---

## 🧭 Organização das pastas

```text
Design-IHC/
├── README.md
├── imagens/
│   ├── capa-readme.svg
│   └── README-preview.png
├── HTAs-Conecta-UFAM.pdf
├── 01-imersao/
│   ├── 1-briefing.md
│   ├── 2-matriz-csd.md
│   ├── 3-pesquisa-com-usuario.md
│   └── imagens/
│       ├── matriz-csd.svg
│       └── grafico-achados.svg
├── 02-ideacao/
│   ├── 1-personas.md
│   ├── 2-metamensagem.md
│   ├── 3-mapa-de-objetivos.md
│   ├── 4-htas.md
│   ├── 5-molic.md
│   └── imagens/
│       ├── persona-1-card.png ... persona-4-card.png
│       ├── metamensagem.svg
│       ├── mapa-de-objetivos.svg
│       ├── hta-01-par.svg ... hta-05-par.svg
│       └── molic-diagrama.svg
└── 03-prototipacao/
    ├── 1-sketches.md
    ├── prototipo-conecta-ufam.html
    └── imagens/
        ├── sketch-home-a.svg
        ├── sketch-home-b.svg
        ├── sketch-agenda.svg
        ├── sketch-oportunidades.svg
        ├── sketch-servicos.svg
        ├── sketch-detalhe.svg
        └── tela-conecta-ufam.svg
```

Cada etapa possui uma pasta `imagens/` para manter os diagramas, gráficos, cartões e telas separados da documentação em Markdown.

## 🛠️ Ferramentas utilizadas

- **GitHub e Markdown:** organização e documentação do repositório.
- **SVG e PNG:** gráficos, mapas, diagramas, ilustrações e sketches.
- **HTML, CSS e JavaScript:** protótipo local demonstrativo.
- **Python:** apoio à geração e verificação dos artefatos.
- **ChatGPT (OpenAI):** apoio à organização textual, síntese, elaboração inicial de diagramas, código e ilustrações.

## 🤖 Declaração de uso de Inteligência Artificial

Foram utilizadas ferramentas de Inteligência Artificial, especialmente ChatGPT, como apoio à estruturação da documentação, organização das sínteses, elaboração inicial das personas compostas, mapas, HTAs, MoLIC, wireframes, código HTML e ilustrações. As informações empíricas foram derivadas do arquivo **Respostas IHC.docx** fornecido pela equipe. Hipóteses e lacunas estão identificadas no material. A equipe deve revisar as interpretações à luz dos registros originais e assume integralmente a responsabilidade pelo conteúdo final. As ilustrações das personas são genéricas e não representam a aparência dos participantes.

## ✅ Conferência antes da entrega

- [ ] Confirmar nomes dos seis integrantes e preencher a ata com contribuições e datas reais.
- [ ] Anexar evidências autorizadas da realização das entrevistas, preservando a identidade dos participantes.
- [ ] Validar com a usuária as barreiras e recursos de acessibilidade mais adequados.
- [ ] Confirmar regras e links oficiais antes de apresentar procedimentos como orientação institucional.
- [ ] Testar todos os links após publicar o repositório no GitHub.
- [ ] Fazer revisão final de consistência entre mapa de objetivos, HTAs e MoLIC.

## 📚 Materiais de referência

- **Enunciado TP2 — Design de IHC**, ICET/UFAM, Prof. Dr. Andrey Rodrigues. Utilizado como referência para a estrutura, evidências obrigatórias, PATHY, metamensagem, mapa de objetivos, HTAs e sketches.
- **Respostas IHC.docx**, fornecido pela equipe: entrevista com representante institucional e quatro entrevistas com usuários, entre 03/12/2026 e 07/12/2026.
- **Vídeo de exemplo**, fornecido pela equipe: utilizado como referência de organização visual em tema escuro, síntese de entrevistas, cartões PATHY, tabelas e navegação entre mapa e HTA. O domínio temático do exemplo não foi reutilizado.
- [Artigo sobre MoLIC](https://www-di.inf.puc-rio.br/~simone/publications/p109-de_paula_CLIHC_2005.pdf) · [Livro de Tutoriais de IHC — SBC](https://comissoes.sbc.org.br/ce-ihc/wp-content/uploads/2018/04/Livro_Tutoriais_IHC2014.pdf)

---

<div align="center">

**Conecta UFAM · TP2 Design de IHC · ICET/UFAM**  
*Informação clara. Fonte visível. Próximo passo definido.*

</div>
