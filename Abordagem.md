**Histórico de Revisão**

| **Data** | **Versão** | **Descrição** | **Autor(es)** |
| --- | --- | --- | --- |
| 23/08/2017 | 1.0 | Introdução. | Allan |
| 23/08/2017 | 2.0 | Scrum. | Igor |
| 23/08/2017 | 3.0 | Fundamentação RUP. | Marcelo Augusto |
| 24/08/2017 | 4.0 | SAFe. | Allan |
| 24/08/2017 | 5.0 | XP. | Ronyell Henrique |
| 24/08/2017 | 6.0 | Imagens do Processo | Marcelo Augusto |

# Índice
[1. Introdução](#1-introdução)   
[2. Posicionamento](#2-fundamentação)   
&nbsp;&nbsp;[2.1. Scrum](#21-scrum)  
&nbsp;&nbsp;&nbsp;&nbsp;[2.1.1. Definição](#211-definição)  
&nbsp;&nbsp;&nbsp;&nbsp;[2.1.2. Recursos Incorporados](#212-recursos-incorporados)  
&nbsp;&nbsp;&nbsp;&nbsp;[2.1.3. Justificativa](#213-justificativa)  
&nbsp;&nbsp;[2.2. SAFe](#21-safe)  
&nbsp;&nbsp;&nbsp;&nbsp;[2.2.1. Definição](#221-definição)  
&nbsp;&nbsp;&nbsp;&nbsp;[2.2.2. Recursos Incorporados](#222-recursos-incorporados)  
&nbsp;&nbsp;&nbsp;&nbsp;[2.2.3. Justificativa](#223-justificativa)  
&nbsp;&nbsp;[2.3. eXtreme Programming(XP)](#23-extreme-programming-xp)  
&nbsp;&nbsp;&nbsp;&nbsp;[2.3.1. Definição](#231-definição)  
&nbsp;&nbsp;&nbsp;&nbsp;[2.3.2. Recursos Incorporados](#232-recursos-incorporados)  
&nbsp;&nbsp;&nbsp;&nbsp;[2.3.3. Justificativa](#233-justificativa)  
&nbsp;&nbsp;[2.4. RUP](#24-rup)  
&nbsp;&nbsp;&nbsp;&nbsp;[2.4.1. Definição](#241-definição)  
&nbsp;&nbsp;&nbsp;&nbsp;[2.4.2. Recursos Incorporados](#242-recursos-incorporados)  
&nbsp;&nbsp;&nbsp;&nbsp;[2.4.3. Justificativa](#243-justificativa)  
&nbsp;&nbsp;[2.5. kanban](#24-kanban)  
&nbsp;&nbsp;&nbsp;&nbsp;[2.5.1. Definição](#251-definição)  
&nbsp;&nbsp;&nbsp;&nbsp;[2.5.2. Recursos Incorporados](#252-recursos-incorporados)  
&nbsp;&nbsp;&nbsp;&nbsp;[2.5.3. Justificativa](#253-justificativa)  
[3. Processo](#3-processo)  
[4. Referências](#4-referencia)  

# 1. Introdução

Este documento tem o propósito de explorar as metodologias, abordagens e processos utilizados para a criação da abordagem que será utilizada neste projeto, bem como destacar os principais recursos adquiridos de cada uma delas para o enriquecimento do processo de desenvolvimento desenhado pela equipe.

# 2. Fundamentação

## 2.1 Scrum

### 2.1.1 Definição

O Scrum é uma metodologia ágil para gestão e planejamento de projetos de software. Que busca entregar resultados de maneira mais rápida e com menor custo, focando em produtos e serviços que se alinhem a necessidade do cliente.

No Scrum, os projetos são divididos em ciclos semanais, chamados de _Sprints_, a duração de uma _Sprint_ pode variar entre uma a quatro semanas. A _Sprint_ representa um _Time in Box_ onde um conjunto de tarefas devem ser executadas e concluídas no tempo determinado entregando uma funcionalidade que agregue valor para o cliente.

As funcionalidades a serem implementadas em um projeto são mantidas em uma espécie de &quot;lista&quot; conhecida como _Product Backlog_. No início de cada _Sprint_, faz-se um _Sprint Planning Meeting_, ou seja, uma reunião de planejamento na qual o _Product Owner_ prioriza os itens do _Product Backlog_ e a equipe seleciona as atividades que ela será capaz de implementar durante o _Sprint_ que se inicia. As tarefas alocadas em um _Sprint_ são transferidas do _Product Backlog_ para o _Sprint Backlog_ [2].

A fim de disseminar o conhecimento entre todos os membros da equipe, é feito uma reunião diária de no máximo quinze minutos - _Daily Scrum -_ para avaliar o progresso de de cada membro da equipe.

Ao final de um _Sprint_, a equipe apresenta as funcionalidades implementadas em uma _Sprint Review Meeting_. Finalmente, faz-se uma _Sprint Retrospective_ e a equipe parte para o planejamento do próximo Sprint. Assim reinicia-se o ciclo [2].

<img src="https://raw.githubusercontent.com/wiki/Software-Design-2017/EmbelezaMais/image/SCRUM.jpg">

### 2.1.2 Recursos Incorporados

_Product Backlog;_

_Sprint Backlog;_

_Sprint;_

_Sprint Review Meeting;_

_Sprint Retrospective;_

### 2.1.3 Justificativa

 Como o Scrum é uma metodologia que oferece diversos benefícios, que são centrados na equipe de desenvolvimento do projeto, ou seja, maior comprometimento da equipe. Deste modo, ao usufruir desses benefícios, a equipe é capaz de produzir o que foi previsto e pode ir acompanhando os resultados diariamentes, além de todos os envolvidos conhecerem o que deve ser feito e todos contribuem. Outro benefício do Scrum é que pode-se utilizá-la em conjunto com outras metodologias, já que Scrum é apenas um &quot;conjunto de boas práticas&quot;.

## 2.2 SAFe

### 2.2.1 Definição

O SAFe é um framework para à metodologia ágil, que visa auxiliar a implementação dessa metodologia em ambientes empresariais, possibilitando o desenvolvimento de grandes projetos e possuindo um processo de requisitos altamente transparente e bem definido.

Esse framework é baseado nos princípios ágeis e no Lean Software, possuindo o mesmo objetivo de entrega máxima de valor no menor tempo possível. Além disso, o SAFe possui princípios que são voltados ao desenvolvimento em grande escala, como o incentivo à descentralização de decisões. Nele, o processo de software é dividido em três ou quatro níveis organizacionais, que são [11]:

- Portfolio Level: O nível de portfólio é o nível organizacional mais alto no SAFe. Este nível é responsável por prover atividades de gerência e financiamento para os demais. O objetivo do nível de portfólio é prover estrutura suficiente para que o fluxo de trabalho se mantenha, de maneira que os demais níveis consigam agregar valor à solução com a maior qualidade e com o menor tempo possível.

- Team Level: O nível de times é o nível mais baixo do SAFe. É nele onde as funcionalidades específicas requeridas pela solução são desenvolvidas. Cada time neste nível é responsável por definir, construir e testar as histórias relacionadas ao produto. Normalmente, os times SAFe utilizam outras metodologias ágeis para seu auto gerenciamento, como Scrum e eXtreme Programming.

- Program Level: O nível de programa é onde são organizados os Agile Release Trains, que são conjuntos de times ágeis. O objetivo deste nível é integrar os diversos times ágeis do Team Level, de maneira a organizar cada time com o objetivo da solução e à missão estratégica da empresa.

 O desenho geral do processo criado pela equipe foi baseado no SAFe, de modo que foram incorporados, principalmente, os modelos de requisitos propostos por esse framework, sendo eles as Features e as Histórias de Usuário, encontradas, respectivamente, nos níveis de Programa e de Time, que também fazem parte dos recursos que foram incorporados a abordagem de desenvolvimento desse projeto.

 Os níveis propostos pelo SAFe que foram incorporados pela equipe, foram adaptados para se adequar ao tamanho da equipe, já que o SAFe foi construído para, idealmente, gerenciar grandes quantidades de equipes ágeis.

 Pode-se dizer que a utilização de aspectos do XP, Kanban e Scrum no processo de desenvolvimento da equipe foi uma influência direta da utilização destes no próprio framework SAFe, enfatizando, com isso, mais um recurso adquirido.

<img src="https://raw.githubusercontent.com/wiki/Software-Design-2017/EmbelezaMais/image/SAFE.jpg">

### 2.2.3 Justificativa

 A equipe de desenvolvimento já possui um nível elevado de afinidade com metodologias ágeis e com, principalmente, a utilização do Scrum. Tendo em vista, que o SAFe agrega de forma satisfatório o Scrum dentro do seu processo de desenvolvimento, a utilização desse framework como base para a criação do processo utilizado pela equipe deste projeto torna-se uma boa opção.

 A organização em níveis e o fluxo claro de requisitos faz com que o SAFe seja uma boa base para o processo que será utilizado neste projeto, já que, dada a importância dos requisitos do software, a rastreabilidade das funcionalidades e as entregas periódicas se tornam bem definidas e claramente documentadas no decorrer do desenvolvimento.

## 2.3 eXtreme Programming (XP)

### 2.3.1 Definição

O eXtreme Programming é uma metodologia ágil que engloba um conjunto de boas práticas que tem o objetivo melhorar a qualidade do _software_. O XP engloba quatro valores fundamentais, são eles: simplicidade, comunicação, _feedback_ e coragem.

**Simplicidade** : determina que o que deve ser feito é o mais simples possível, complexidade pode ser responsável pelo aumento de custos, riscos e tempo gerando prejuízos ao projeto.

**Comunicação** : estabelece que a diálogo entre as partes interessadas é fundamental para o desenvolvimento do projeto.

**Feedback** : a transparência entre os _stakeholders_ é imprescindível para o sucesso do

**Coragem** : mudanças são constantes e se adaptar a essas mudanças é fundamental.

As base do _eXtreme Programming_ é constituída por doze práticas, são elas:

**Planejamento** - o planejamento é utilizado para definir e estimar histórias, e é muito parecido com o scrum

**Versões Pequenas** – são interações, e assim como o scrum deve durar de 7 a 14 dias

**Testes** - código sem teste não é relevante, portanto, funcionalidade entregue é funcionalidade testada. A técnica de TDD é altamente recomendada.

**Refatoração** - é simplificar o código para que ele seja o mais fácil possível de entender e manutenção sem que haja modificações funcionais no código.

**Programação Pareada** -  o _Pair Programming_ é uma técnica de desenvolvimento de software ágil em que dois programadores trabalham juntos em uma estação de trabalho

**Propriedade Coletiva** - O código fonte deve ser responsabilidade de todos, ou seja, todos alteram o código e devem ser compreender o código para que ele possa ser modificado.

**Integração Contínua** - o código é integrado constantemente e em pequenas porções, evitando a utilização de tempo de forma desnecessária.

**Semana de 40 horas** - O XP diz que o desenvolvimento não pode se tornar uma atividade cansativa, por esse motivo deve-se manter um ritmo sustentável.

**Clientes Presentes** - O cliente deve estar presente e participar até mesmo na escrita de testes de aceitação e histórias de usuário.

**Padronizações** - padrões devem ser adotados para que todos consigam assimilar o código e que o desenvolvimento e a manutenção ocorram de forma mais simples.

**Metáfora** - é uma forma de todos os envolvidos entendam a arquitetura do projeto, isto é, todos entenderem como o sistema funciona como um todo

Nota-se que grande parte das práticas do XP tem como objetivo mais significativo a melhoria do exercício da programação, porém não se limita apenas a essas tarefas e engloba todo o processo do projeto.

<img src="https://raw.githubusercontent.com/wiki/Software-Design-2017/EmbelezaMais/image/XP.jpg">

### 2.3.2 Recursos Incorporados

**Integração Contínua (****Continuous Integration****)** - O código é integrado constantemente, isso evita que se gaste muito tempo corrigindo possíveis erros.

**Histórias de Usuário (****User Stories****)** - O uso de histórias de usuário é uma forma de representação de funcionalidades com a perspectiva do usuário, portanto, a descrição destas é feita em voz ativa.

**Programação em Pares (****Pair Programming****)** - Dois programadores trabalham na mesma estação de trabalho com o objetivo de diminuir os erros e nivelamento do time. A princípio, essa técnica será usada apenas durante a primeira sprint, pelo fato de haver muita dependência entre as funcionalidades que serão implementadas.

**Refatoração e Padronização** - será usada um guia de estilo para a padronização do código e a refatoração será constante para que haja melhoria na qualidade do software.

**Testes** - qualquer funcionalidade será dada como concluída caso os testes deste código sejam feitos.

### 2.3.3 Justificativa

 Como todos os integrantes devem ter conhecimento do _software_  a existência de transparência se faz necessária, além disso o _eXtreme programming_ traz consigo uma forma menos formal comunicação, prezando por mais diálogo do que documentação.

 O uso de  histórias de usuário será adotado porque representa, em uma única frase, a necessidade do usuário e a solução. Além disso a implementação de histórias de usuário tendem a ser simples e mais rápidas do que implementação de requisitos de métodos tradicionais.

 O _eXtreme programming_ será adotado pelo fato de se entender que é preciso projetar apenas o que é necessário para a iteração, não necessitando de vasta documentação no início do projeto, essa documentação será feita de forma iterativa incremental.

## 2.4 RUP

### 2.4.1 Definição

O RUP (Rational Unified Process) é um processo de desenvolvimento criado originalmente pela Rational Software Corporation® no começo dos anos 80 pela necessidade de uma metodologia para gerenciamento de grandes projetos de software. Em 2003 a IBM adquiriu a Rational Software, e vem dando continuidade até hoje nas suas metodologias de desenvolvimento com o objetivo de aumentar a produtividade da equipe no processo de desenvolvimento.

O RUP é um processo considerado pesado para o desenvolvimento de softwares e preferencialmente aplicável a grandes equipes de desenvolvimento e grandes projetos, entretanto ele é amplamente customizável, podendo assim ser aplicado em diferentes escalas de equipes e projetos.

Seu principal objetivo é assegurar a produção de um produto de software dentro do prazo e orçamentos disponíveis. Sendo um Processo Unificado o RUP capta seis das melhores práticas do desenvolvimento de software de forma satisfatória (2003, Krutchten). Essas práticas são:

- Desenvolver o software iterativamente
- Gerenciar os requisitos
- Usar arquitetura baseada em componentes
- Modelar software visualmente
- Verificar a qualidade do software
- Gerenciar as mudanças do software

Além disto, o RUP é composto de 4 fases e 9 disciplinas, e estas fases são compostas de interações. Cada fase tem o foco principal, entretanto outras disciplinas também são desempenhadas durante a fase. As fases e disciplinas do RUP são:
- Iniciação: Foco no escopo do projeto
- Elaboração: Foco na arquitetura do projeto
- Construção: Foco no desenvolvimento do projeto
- Transição: Foco na implantação do projeto

<img src="https://raw.githubusercontent.com/wiki/Software-Design-2017/EmbelezaMais/image/RUP.jpg">

### 2.4.2 Recursos Incorporados

 Documento de Visão

 Documento de Arquitetura

 Plano de gerenciamento de configuração de software

### 2.4.3 Justificativa

Como o RUP capta algumas das melhores práticas do desenvolvimento de software através de seus artefatos, pode-se escolher alguns destes artefatos para se obter essas práticas de uma maneira satisfatória. As práticas Gerenciar os Requisitos, Modelar o software visualmente e Controlar as mudanças do software, nos provém respectivamente: uma documentação dos requisitos do cliente, mantendo um acompanhamento das mudanças desses requisitos, utilização de UML para apresentar as visões estáticas e dinâmica do software e gerenciar as mudanças do software, usando um gerenciamento de mudanças, procedimentos e ferramentas de gerenciamento de configuração.

Podemos alcançar essas práticas de maneira satisfatória através de alguns artefatos como o documento de visão, documento de arquitetura e plano de gerenciamento de configuração de software.

## 2.5 Kanban

### 2.5.1 Definição

O kanban é um processo desenvolvido pela Toyota na década de 1940 que utiliza de cartões que trazem informações mais visuais sobre o andamento do projeto. Ele cria uma imagem do trabalho, o qual possui campos que são preenchidos por apenas uma tarefa. Normalmente, essas tarefas podem ter três estados: To Do, Doing e Done, mas nada impede que se criem outros.

De acordo com David J. Anderson, ele traz seis práticas fundamentais, que são visualizar o fluxo de trabalho, limitar a quantidade de trabalho em andamento (_work in progress_), gerenciar e medir o fluxo de trabalho, tornar as políticas de processo explícitas, implementar loops de feedback e usar modelos para reconhecer oportunidades de melhoria.

Mesmo nascendo na indústria, hoje o kanban é uma ferramenta bastante utilizada no mercado de software, especialmente por equipes ágeis. Porém, a principal diferença entre o kanban no chão das fábricas e do contexto de software é que esse não necessita de mudanças físicas no processo e nem de adição de materiais substanciais, pois necessita apenas de um quadro e cartões, que podem ser virtuais.

### 2.5.2 Recursos Incorporados

 Será utilizado o quadro do kanban e seus cartões com as tarefas, o qual o próprio GitHub fornece essa ferramenta, onde essas tarefas serão organizadas como as _User Stories._ As práticas fundamentais do kanban também serão utilizadas.

### 2.5.3 Justificativa

 Por trazer essa abordagem bastante visual, o kanban ajuda a equipe a ter uma visão mais clara sobre o andamento do projeto, além de facilitar a escolha de tarefas a serem priorizadas. O kanban se relaciona completamente com a integração contínua, pois ambas se concentram nas entregas _just-in-time_ de valor, ou seja, ele torna mais fácil a otimização do fluxo de trabalho, o que gera mais valor ao produto.

 O kanban também serve como um limitador da quantidade de trabalho em andamento, com o _work in progress (WIP)_, o que limita gargalos.

# 3. Processo

## 3.1 Processo Geral

<img src="https://raw.githubusercontent.com/wiki/Software-Design-2017/EmbelezaMais/image/processo_geral.png">

[Imagem Ampliada](https://raw.githubusercontent.com/wiki/Software-Design-2017/EmbelezaMais/image/processo_geral.png)

## 3.2 Definir Escopo do Projeto

<img src="https://raw.githubusercontent.com/wiki/Software-Design-2017/EmbelezaMais/image/processo_definirEscopo.png">

[Imagem Ampliada](https://raw.githubusercontent.com/wiki/Software-Design-2017/EmbelezaMais/image/processo_definirEscopo.png)

## 3.3 Identificar Features

<img src="https://raw.githubusercontent.com/wiki/Software-Design-2017/EmbelezaMais/image/processo_identificarFeatures.png">

[Imagem Ampliada](https://raw.githubusercontent.com/wiki/Software-Design-2017/EmbelezaMais/image/processo_identificarFeatures.png)

## 3.4 Gerenciamento de Mudança de Requisitos

<img src="https://raw.githubusercontent.com/wiki/Software-Design-2017/EmbelezaMais/image/processo_gerenciamentoDeMudanca.png">

[Imagem Ampliada](https://raw.githubusercontent.com/wiki/Software-Design-2017/EmbelezaMais/image/processo_gerenciamentoDeMudanca.png)

## 3.5 Identificar Histórias

<img src="https://raw.githubusercontent.com/wiki/Software-Design-2017/EmbelezaMais/image/processo_identificarHistorias.png">

[Imagem Ampliada](https://raw.githubusercontent.com/wiki/Software-Design-2017/EmbelezaMais/image/processo_identificarHistorias.png)  

# 4. Referências

> [1] - Learn About Scrum. Disponível em [https://www.scrumalliance.org/why-scrum](https://www.scrumalliance.org/why-scrum). Acesso em 22 de agosto de 2017 às 20:10.

> [2] - Scrum. Disponível em [http://www.desenvolvimentoagil.com.br/scrum/](http://www.desenvolvimentoagil.com.br/scrum/). Acesso em 23 de agosto de 2017 às 20:30.

> [3] - Scrum. Disponível em [https://www.culturaagil.com.br/como-funciona-o-scrum/](https://www.culturaagil.com.br/como-funciona-o-scrum/). Acesso em 23 de agosto de 2017 às 20:30.

> [4] Kruchten, Phillippe. (2003), Introdução ao RUP: Rational Unified Process, Primeira Edição, Ciência Moderna.

> [5] User Stories. Disponível em [https://www.ibm.com/developerworks/community/blogs/rationalbrasil/entry/user-stories?lang=en](https://www.ibm.com/developerworks/community/blogs/rationalbrasil/entry/user-stories?lang=en). Acesso em 23 de agosto de 2017 às 20:03.

> [6] eXtreme Programming. Disponível em[ftp://ftp.ufv.br/dpi/mestrado/XP/A%20-%20XP%20e%20Qualidade/Bonato,%20A%20-%20XP%20e%20Qualidade.pdf](ftp://ftp.ufv.br/dpi/mestrado/XP/A%20-%20XP%20e%20Qualidade/Bonato,%20A%20-%20XP%20e%20Qualidade.pdf). Acesso em 23 de agosto de 2017 às 21:34.

> [7] eXtreme Programming. Disponível em [http://www.devmedia.com.br/extreme-programming-conceitos-e-praticas/1498](http://www.devmedia.com.br/extreme-programming-conceitos-e-praticas/1498). Acesso em 22 de agosto de 2017 às 20:34.

> [8] Kanban. Disponível em [https://leankit.com/learn/kanban/what-is-kanban](https://leankit.com/learn/kanban/what-is-kanban). Acesso em 23 de agosto de 2017 às 21:18.

> [9] Kanban. Disponível em [https://www.culturaagil.com.br/kanban-do-inicio-ao-fim](https://www.culturaagil.com.br/kanban-do-inicio-ao-fim). Acesso em 23 de agosto de 2017 às 21:42.

> [10] Kanban. Disponível em [https://br.atlassian.com/agile/kanban](https://br.atlassian.com/agile/kanban). Acesso em 23 de agosto de 2017 às 20:52.

> [11] SAFe. Disponível em [http://www.scaledagileframework.com/](http://www.scaledagileframework.com/). Acesso em 23 de agosto de 2017 às 21:32.