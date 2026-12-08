# 2. Metamensagem — Engenharia Semiótica

A metamensagem expressa a comunicação implícita do designer para a pessoa usuária por meio da interface. O texto abaixo segue os quatro elementos mostrados no enunciado e no exemplo do professor: quem é o usuário; o que deseja/precisa fazer e de que formas prefere; qual solução foi projetada; e como pode utilizá-la.

![Metamensagem em quatro elementos](imagens/metamensagem.svg)

## Metamensagem do Conecta UFAM

**Caro(a) estudante ou egresso,**

Eu entendi que você precisa acompanhar informações acadêmicas sem depender de procurar a mesma mensagem em vários grupos, redes sociais, páginas e contatos. Você pode estar procurando um aviso urgente, uma data de matrícula, uma explicação sobre ACC ou créditos, uma oportunidade de pesquisa ou extensão, ou o setor correto para tirar uma dúvida. Também entendi que a conexão pode falhar, que nem todos têm a mesma familiaridade com os sistemas e que uma interface visualmente carregada pode dificultar a leitura.

Acredito que você queira encontrar a informação de forma direta, com linguagem clara e possibilidade de filtrar por assunto, curso ou prazo. Você precisa conseguir conferir de onde veio o aviso, quando foi atualizado, se ainda está válido e qual é o próximo passo. Quando o assunto for um processo institucional, você precisa chegar ao canal responsável sem depender de um intermediário informal.

Por isso, projetei o **Conecta UFAM**, uma proposta de ponto de acesso que organiza comunicados, agenda e lembretes, oportunidades e guias de serviços. A interface apresenta a fonte e a data de atualização, usa categorias e busca para reduzir ruído, e considera contraste, textos legíveis e rótulos explícitos. Para cenários de conexão limitada, propõe manter disponíveis conteúdos essenciais previamente salvos, sempre mostrando quando foram atualizados.

Você pode começar pelos destaques, procurar por assunto, abrir um comunicado e conferir sua origem. Pode salvar um lembrete, explorar oportunidades e consultar um guia de serviço. Quando precisar concluir uma solicitação, o sistema encaminha para o canal oficial responsável; não promete realizar dentro do aplicativo uma operação que depende de outro sistema. Se um link estiver indisponível, o sistema deve explicar o problema, manter o resumo salvo quando possível, mostrar a última atualização e oferecer nova tentativa ou canal alternativo validado.

**Esta é a minha interpretação sobre quem você é, o que quer ou precisa fazer, de que formas pode preferir fazê-lo e por quê. Este é o sistema que projetei para apoiar seus objetivos, respeitando a origem institucional das informações e os limites da solução.**

## Decisões de comunicabilidade

| Signo na interface | Mensagem pretendida | Risco de interpretação | Decisão de design |
|---|---|---|---|
| Fonte / setor responsável | “Esta informação tem uma origem identificável.” | O usuário pode interpretar um conteúdo sem fonte como oficial. | Não exibir selo de oficial sem validação; usar “fonte pendente” quando necessário. |
| Data de atualização | “Você sabe quando isto foi revisado.” | Data de publicação confundida com prazo. | Exibir publicação, atualização e prazo em campos separados. |
| Estado do comunicado | “Está ativo, encerrado ou atualizado.” | Confundir um aviso antigo com instrução atual. | Rótulo textual e histórico de atualização. |
| Lembrete | “Você escolhe como acompanhar a data.” | Entender o lembrete como confirmação de inscrição. | Texto de apoio: lembrete não realiza a operação acadêmica. |
| Link indisponível | “O acesso falhou; seu pedido não foi concluído.” | Supor que a ação externa foi enviada. | Mensagem de erro recuperável e opção de tentar novamente. |

## Limites da promessa

A proposta não substitui o eCampus, o SEI, os editais nem o atendimento institucional. Ela depende de fontes autorizadas e atualizadas. Integrações, notificações push, funcionamento offline, autenticação e canal de contato exigem validação técnica e institucional antes de qualquer implantação.
