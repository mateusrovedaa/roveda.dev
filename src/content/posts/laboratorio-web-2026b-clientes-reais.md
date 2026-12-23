---
title: "Seis clientes reais e um semestre de laboratório web"
date: 2026-11-28T10:00:00-03:00
draft: false
author: Mateus Roveda
categorias:
  - educação
  - desenvolvimento
tags:
  - ensino
  - univates
  - projeto
  - extensão
description: "Como foi o semestre de Laboratório de Programação para Internet na Univates: seis empresas da região como clientes, grupos entregando sistema em produção e o que eu levo disso."
---
Olá jovem, bão?

Na quarta-feira, 25/11, a turma de quarta de Laboratório de Programação para Internet, da Engenharia de Software da Univates, fez a entrega final do semestre, com seis grupos, seis clientes reais e, em parte das apresentações, o cliente sentado na sala vendo o próprio projeto rodar. Quero deixar registrado como a disciplina funcionou, o que saiu dela e o que eu levo para a próxima vez.

![Clientes acompanhando a apresentação final de um dos grupos](/images/uploads/lab-web-2026b-clientes.jpg)

## De onde vieram os projetos

Os projetos vieram de uma parceria com o CDL e com o curso de Design, da Univates. Antes de chegar na minha disciplina, cada empresa passou pelos estudantes do Design, guiados pelos professores Rodrigo Brod, Luis Werlang e Josi da Costa Heissler, que fizeram as entrevistas, criaram a marca e o logo e desenharam o site no Figma. Esse material foi o nosso ponto de partida: o trabalho dos grupos foi implementar esse front e construir o sistema que o design pressupõe e não mostra.

Foram seis clientes, cada um atendido por dois grupos, um em cada turma (segunda e quarta):

- ConAle, contabilidade para profissionais da saúde;
- TechPro, segurança e automação;
- Empório Henz, móveis com entrega e montagem;
- Bruxel Piscinas, produtos e manutenção de piscinas;
- Ótica Viser, ótica e visagismo;
- Giongo & Raguzzoni, advocacia.

O escopo de cada sistema não veio pronto, fazendo com que cada grupo tivesse várias conversas com o cliente, escrevendo os requisitos e validando com ele antes de sair codando. O grupo da Viser, por exemplo, terminou o semestre apresentando um sistema de pós-venda, para acompanhar cada cliente depois da entrega dos óculos, junto com o novo site da ótica.

![Grupo da Ótica Viser apresentando o sistema de pós-venda](/images/uploads/lab-web-2026b-viser.jpg)

## Como a disciplina funcionou

O formato foi de atelier: 18 aulas, 80 horas, sendo 60 de extensão, e um projeto por grupo de 3 a 5 pessoas, do levantamento de requisitos ao deploy em produção, com a stack de livre escolha do grupo.

As aulas alternaram três formatos: nas de conteúdo eu apresentava e demonstrava, nas de quickstart a gente construía junto um projeto de exemplo e nas de "só dev", que tomaram a segunda metade do semestre, os grupos codavam e eu acompanhava, fazendo reuniões semanais com cada grupo, no formato de "daily".

O dia a dia era um simulado de um time de desenvolvimento (ou o mais perto disso que dá para chegar em sala): board com issues e sprints, branch, pull request e review antes do merge.

O cliente entrou em alguns momentos: na validação do brief, no preview com o sistema já em produção e na entrega final. O que o cliente pediu no preview virou escopo das aulas seguintes, então a conversa mudava o produto de verdade.

A nota acompanhou esse caminho, com três marcos de projeto (autenticação, CRUD e testes; sistema em produção; entrega final) e a documentação em três versões, com PRD, casos de uso e diagrama de classes.

![Grupo da TechPro apresentando os benefícios do sistema para o cliente](/images/uploads/lab-web-2026b-techpro.jpg)

## E a IA nisso tudo?

A IA foi liberada com uma regra: fazer na mão primeiro e acelerar com a ferramenta depois, porque o estudante precisa entender e saber explicar o que entrega. Já escrevi sobre isso em [IA no aprendizado: a visão de um professor](/post/ia-no-aprendizado-visao-de-professor) e pude testar nessa disciplina (ainda mais).

Acredito que o objetivo foi atendido, os grupos aplicaram harness como Claude Code, Codex, OpenCode e assim por diante, trocaram entre si como usar, skills e conhecimento, e teve grupo que criou um repositório com skills. Durante as avaliações eu fui pedindo que me explicassem, em termos técnicos, como tinham feito determinada coisa e onde ela ficava no código, entrando mais fundo nessa base de conhecimento para unir a ferramenta com o conhecimento acadêmico do porquê aquilo precisa estar lá e para que serve, e claro, observando o resultado final.

## Os projetos da turma de quarta

Aqui fica o registro de cada projeto, com o grupo e a home que está em produção. Os projetos da turma de segunda vêm logo depois.

### Giongo & Raguzzoni · advocacia

O site institucional do escritório e um painel administrativo com login, em que a equipe cadastra clientes e casos com seus documentos, escreve os artigos que saem no site e controla as permissões de cada usuário.

Grupo: Alan Posselt, Arthur Vicente Jacinto, Henrique Steffani, Pablo Coradi e Yuliana Lizeth Rincon Baron.

![Home do site da Giongo & Raguzzoni](/images/uploads/lab-web-2026b-home-giongo.jpg)

### ConAle · contabilidade para profissionais da saúde

O site institucional, que apresenta os serviços e encaminha os clientes ao portal que a ConAle já usa, e um painel administrativo em que a equipe gerencia banners, links, cards, avaliações e o rodapé do site.

Grupo: Arthur Lima Dorst, Henrique Klein Dahmer e Vitor Alan Wadenphul Schwertner.

![Home do site da ConAle, com a Área do Cliente no menu](/images/uploads/lab-web-2026b-home-conale.jpg)

### TechPro · segurança e automação

O site institucional e um sistema interno para a empresa acompanhar clientes, orçamentos e serviços.

Grupo: Alexandra Padilha, Diogo Felipe Zanco, Mateus Carniel Brambilla e Tainá Luiza Schmidt.

![Home do site da TechPro](/images/uploads/lab-web-2026b-home-techpro.jpg)

### Ótica Viser · ótica e visagismo

O site institucional e um sistema de pós-venda, que gera lembretes de contato depois da entrega dos óculos (por padrão em 7 dias, 2 meses e 1 ano) e guarda o histórico de cada cliente.

Grupo: Carlos Gabriel Marinho de França Dantas, Gabriel Kuhn e Lucca Koch Barreto da Rosa.

![Home do site da Ótica Viser](/images/uploads/lab-web-2026b-home-viser.jpg)

### Bruxel Piscinas · produtos e manutenção de piscinas

Um portal do cliente com cadastro e login, catálogo de produtos, carrinho e o Piscinator, assistente que recomenda produtos a partir de perguntas sobre o estado da piscina, além de um painel administrativo para produtos e usuários.

Grupo: Eduardo Richter, Gabriel de Vargas, Gustavo Garcia e Gustavo Souza.

![Home do site da Bruxel Piscinas, com o Piscinator e a loja virtual no menu](/images/uploads/lab-web-2026b-home-bruxel.jpg)

### Empório Henz · móveis com entrega e montagem

Um catálogo digital com busca e filtros, listas de produtos que o cliente salva e compartilha, e o fechamento da compra pelo WhatsApp, já com os dados do móvel escolhido.

Grupo: Airton Costa Junior, Cauã Primon, João Camilo Mallmann e Luiz Gustavo Maciel Postal.

![Home do catálogo digital do Empório Henz](/images/uploads/lab-web-2026b-home-henz.jpg)

## Os projetos da turma de segunda

Atualização de 23/12: na segunda-feira, 14/12, foi a vez da turma de segunda fazer a entrega final, com os mesmos seis clientes e outros seis grupos. Como prometido, fica aqui o registro de cada projeto, também com o grupo e a home que está em produção.

![Grupo da ConAle, da turma de segunda, apresentando o projeto](/images/uploads/lab-web-2026b-seg-conale.jpg)

### Giongo & Raguzzoni · advocacia

O site institucional do escritório, com notícias e agendamento de consulta integrado ao Google Calendar, e um painel em que a equipe acompanha clientes, processos e documentos.

Grupo: Diogo Wagner, Gabriel Henrique Dalmoro e Henrique Dall Orsoletta Brandt.

![Home do site da Giongo & Raguzzoni, da turma de segunda](/images/uploads/lab-web-2026b-seg-home-giongo.jpg)

### ConAle · contabilidade para profissionais da saúde

O site institucional, com simuladores e formulários de contato, e um painel em que a equipe faz a triagem de quem chega, acompanha cada contato e o converte em cliente.

Grupo: Cezar Garcia, João Agostini, Luiz Panis e Pedro Sulzbach.

![Home do site da ConAle, com os simuladores no menu](/images/uploads/lab-web-2026b-seg-home-conale.jpg)

### TechPro · segurança e automação

O site institucional e um sistema interno que leva cada pedido da solicitação ao orçamento e à visita, com permissões por tipo de usuário.

Grupo: Marcos Roberto Forchezato Filho, Matheus Capalonga Di Domenico e Matheus Endler Leandro.

![Home do site da TechPro, da turma de segunda](/images/uploads/lab-web-2026b-seg-home-techpro.jpg)

### Ótica Viser · ótica e visagismo

O site institucional e um painel interno em que a ótica registra agendamentos, vendas e o pós-venda de cada cliente.

Grupo: Erick Hunscher, Leonardo Weiand e Talisson Costa.

![Home do site da Ótica Viser, da turma de segunda](/images/uploads/lab-web-2026b-seg-home-viser.jpg)

### Bruxel Piscinas · produtos e manutenção de piscinas

Um site em três partes: o Piscinator, em que o cliente conta o que vê na piscina, informa os litros e recebe qual produto usar e quanto; a loja virtual, com carrinho e pedido que segue para o WhatsApp da loja; e o painel da equipe, com produtos, regras, clientes, pedidos e o relatório mensal.

Grupo: Henrique Araujo de Medeiros, Murilo Coimbra da Costa Leite e Paulo Ricardo Campos Batista.

![Home do site da Bruxel Piscinas, com o Piscinator e a loja virtual no menu](/images/uploads/lab-web-2026b-seg-home-bruxel.jpg)

### Empório Henz · móveis com entrega e montagem

Um catálogo digital em que o visitante navega sem cadastro e, com conta, salva produtos em pastas e favoritos, com pedido pelo WhatsApp e um painel em que a loja cadastra produtos, categorias, preços, variações e imagens.

Grupo: Guilherme Augusto Weissheimer, Lorenzo Ferreira Hoerlle e Matheus Augusto Lemes.

![Home do catálogo digital do Empório Henz, da turma de segunda](/images/uploads/lab-web-2026b-seg-home-henz.jpg)

## E do lado do professor, afinal o teste é válido também..

A disciplina também foi montada com apoio em IA. Tenho um repositório privado, operado por skills, em que planos de aula, slides, exercícios e notícias para a aula saem de um harness (que carinhosamente chamei de tutor). A regra lá é a mesma que cobro dos estudantes: eu gero o rascunho e a IA faz o polimento e renderiza os slides.

Esse assunto merece um post só dele, com exemplos dos materiais, em breve farei (prometo).

## O que eu levo

Essa foi uma das minhas primeiras disciplinas na graduação e o trabalho foi bem interessante. Os seis grupos da quarta entregaram o fluxo principal e o escopo combinado com o cliente, e no caminho os estudantes se empenharam, tiraram dúvidas, mantiveram contato direto com as empresas e foram incentivados a ir além, tanto que alguns compraram domínio e buscaram entender mais sobre isso.

O reflexo apareceu na avaliação institucional. Nas duas turmas, a clareza dos critérios de avaliação, a organização do ambiente virtual e a contribuição das atividades de extensão (interação com clientes reais) para a formação foram bem pontuadas. Nos comentários, um estudante escreveu:

> Ter esse contato direto com clientes e pessoas de fora da universidade é importante porque ensina a lidar com exigências, comunicação e problemas reais que a teoria não mostra, preparando o aluno para o dia a dia do mercado de trabalho.

E outro, sobre o trabalho em grupo:
> Fora que trabalhamos com grupos, como seria em uma empresa.

A turma de segunda fechou o semestre em 14/12, com os mesmos seis clientes, e os projetos dela já estão registrados aqui em cima.

Obrigado ao CDL, ao curso de Design, às empresas que toparam e, principalmente, aos estudantes.

// see you later
