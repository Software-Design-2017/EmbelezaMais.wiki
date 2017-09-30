**Histórico de Revisão**

| **Data** | **Versão** | **Descrição** | **Autor(es)** |
| --- | --- | --- | --- |
| 27/08/2017 | 1.0 | Introdução | Thiago Nogueira |
| 27/08/2017 | 2.0 | Questionário | Thiago Nogueira |
| 28/08/2017 | 3.0 | Elicitação dos Requisitos | Allan Nobre |
| 28/08/2017 | 4.0 | Tipos de Requisitos | Allan Nobre, João Paulo |
| 01/09/2017 | 5.0 | Rastreabilidade | Allan Nobre |


# Índice
[1. Introdução](#1-introdução)     
[2. Tipos de Requisitos](#2-tipos-de-requisitos)   
&nbsp;&nbsp;[2.1. Features](#21-features)  
&nbsp;&nbsp;[2.2. Histórias de Usuário / Histórias Técnicas](#22-hist%C3%B3rias-de-usu%C3%A1rio--hist%C3%B3rias-t%C3%A9cnicas)  
&nbsp;&nbsp;[2.3. Requisitos de Qualidade](#23-requisitos-de-qualidade)  
[3. Rastreabilidade](#3-rastreabilidade)  
[4. Elicitação de Requisitos](#4-elicitação-de-requisitos)  
&nbsp;&nbsp;[4.1. Questionário](#41-questionário)  
&nbsp;&nbsp;[4.2. Brainstorming](#42-brainstorming)  
[5. Referências](#5-referências) 

----

# **1. Introdução**

<p align = "justify">	Pressman define engenharia de requisitos como uma forma apropriada para entender de fato o que o cliente deseja, ajuda a analisar essas necessidades e verificar a viabilidade das mesmas. Através da engenharia de requisitos é possível negociar prazos e definir um escopo claro por meio de uma especificação do sistema, tirando todas as possíveis ambiguidades que o projeto poderia vir a ter. Para Pressman a engenharia de requisitos pode ser dividida em sete atividades, são elas: concepção, levantamento, elaboração, negociação, especificação, validação e gestão.

<p align = "justify">	O guia de gerenciamento de projeto PMBOK 5ª edição também define que os projetos devem ter uma fase de elicitação de requisitos, nesta fase é onde as informações do projeto são elicitadas. É nesta fase que é preciso descobrir quais são as necessidades do cliente, o que ele espera de que o sistema forneça. É necessário que tudo seja muito bem documentado, pois é através destes documentos que o projeto se guiará até o seu término. Para que o projeto tenha sucesso é necessário gerenciar os requisitos para que todos possam ser atendidos e as partes interessadas ao final do projeto tenham alcançado o que se esperava.

# **2. Tipos de Requisitos**

<p align = "justify">	O SAFe - framework base para o desenho do processo utilizado nesse projeto -, dispõe de vários tipos de requisitos no decorrer do processo que o compõe, assim como pode-se observar na imagem abaixo:

![](https://raw.githubusercontent.com/wiki/Software-Design-2017/EmbelezaMais/image/Safe_Requisitos.png)

<p align = "justify">	Contudo, no processo modelado pela equipe, pretende-se utilizar as <b>Features</b> como os requisitos de mais alto nível, as <b>Histórias de Usuário</b> como os requisitos de mais baixo nível - diretamente implementáveis - e os <b>Requisitos Não Funcionais</b> como os requisitos “não palpáveis” da aplicação, que serão chamados de <b>Requisitos de Qualidade</b>.

  ### **2.1. Features**

<p align = "justify">	As Features, neste projeto, serão tratadas como as funcionalidades macro da aplicação. Sendo descritas utilizando a Matriz Features e Benefícios (Features and Benefits Matrix - FAB) proposta pelo SAFe:

* Feature - Uma frase curta dando um nome e um contexto;
* Hipótese de benefício - O benefício mensurável proposto para o usuário final ou empresa;

| **Nome da Feature** | **Feature** | **Hipótese de Benefício** |
| --- | --- | --- |
| FExx[Nome Significativo] | [Frase curta dando o nome e um contexto] | [Benefício mensurável proposto para o usuário final ou empresa] |

  ### **2.2. Histórias de Usuário / Histórias Técnicas**

<p align = "justify"> As histórias são descrições curtas de uma pequena peça de funcionalidade desejada, escrita na linguagem do usuário. As histórias implementam pequenas fatias de funcionalidades do sistema dimensionadas para que possam ser completadas pela equipe ágil em uma única iteração (Sprint). 

<p align = "justify"> O SAFe recomenda a utilização da Voz de Usuário para a escrita das histórias, já que estas são voltadas para o próprio usuário e não ao sistema em si. Contudo, as Histórias Técnicas não são necessariamente voltadas ao usuário, de modo que a Voz de Usuário será usada para estas na visão do Desenvolvedor, que deseja realizar alguma atividade relacionada ao sistema. Dessa forma, as histórias de usuário e as histórias técnicas serão descritas da seguinte forma:

| **Nome da História** | **Eu, como...** | **desejo...** | **para...** |
| --- | --- | --- | --- |
| USxx[Atividade] | [Papel] | [Atividade] | [Valor de Negócio] |

  ### **2.3. Requisitos de Qualidade**

<p align = "justify">	O termo de requisitos de qualidade, também chamado de requisitos não funcionais, por muitas vezes são denotados como sendo atributos do sistema, como exemplo, atributos de performance ou qualidades específicas.Eles fixam restrições sobre como os requisitos funcionais serão implementados ou devem agir, ou seja , ele descreve como o sistema fará uma determinada ação.

<p align = "justify">	Os requisitos de qualidade representam alguns desafios no decorrer do projeto, pois estes muitas vezes são difíceis de modelar, apresentam ambiguidade , acabam sendo ignorados durante o desenvolvimento porém tem sua função crítica para o desenvolvimento do projeto.

<p align = "justify">	Para contornar esses desafios que os requisitos de qualidade possam representar, utiliza-se alguns frameworks ou ferramentas para auxiliar a modelar esses requisitos.Entre eles o NFR.

<p align = "justify">	Este framework permite a construção de um gráfico SIG ( softgoal interdependency graph) que descreve as dependências entre os softgoals encontrados e como eles são decompostos.Um ponto muito importante em relação a ferramenta é que ela dá suporte a decisões a cerca dos requisitos, como:

* Requisito satisfeito
* Requisito não-decidido
* Requisito recusado

<p align = "justify">	Levando em conta os benefícios trazidos pelo NFR quando usado em um projeto, o grupo optou por utilizar os conceitos trazidos pelo NFR para o auxílio no controle dos requisitos de qualidade. A elicitação inicial destes foi documentada no artefato [Requisitos de Qualidade](https://github.com/Software-Design-2017/EmbelezaMais/wiki/Requisitos-de-Qualidade) e descritos da seguinte forma:

<table>
<tr>
<th>Identificação</th><td> RQXX[Nome Significativo] </td>
</tr>
<tr>
<th>Descrição</th><td> [Descrição necessária para o entendimento do Requisito de Qualidade em questão] </td>
</tr>
<tr>
<th>Impacto</th><td> [Impacto de aplicação ou não aplicação no projeto. Classificado em: Alto, Médio ou Baixo] </td>
</tr>
</table> 


# **3. Rastreabilidade**

<p align = "justify">	Um aspecto importante do gerenciamento de requisitos é assegurar a rastreabilidade destes. A rastreabilidade de um requisito é a possibilidade de rastreá-los utilizá-los ao longo de todo ciclo de vida do sistema.

<p align = "justify">	A estratégia de rastreabilidade dos requisitos tem início na Pré Rastreabilidade, onde os requisitos começam a ser visualizados nos mais altos níveis de projeto, prosseguindo para a elicitação destes a nível de Features, onde são vinculadas ao tipo de técnica utilizada que colaborou para seu surgimento. Dada a elicitação das Features, estas são quebradas em Histórias de Usuário - pedaços das funcionalidades realmente implementáveis -, nas quais cada uma delas terá um vínculo de criação com a Feature a qual pertence.

![](https://raw.githubusercontent.com/wiki/Software-Design-2017/EmbelezaMais/image/pre_rastreabilidade.jpg)

# **4. Elicitação de Requisitos**

<p align = "justify">	Após um estudo inicial de viabilidade, o próximo estágio do processo de engenharia de requisitos é a elicitação requisitos. Nessa atividade, os engenheiros de software trabalham com clientes e usuários finais do sistema para obter informações sobre o domínio da aplicação, os serviços que o sistema deve oferecer, o desempenho do sistema, restrições de hardware e assim por diante (SOMMERVILLE, 2011).

<p align = "justify">	A elicitação de requisitos e análise de requisitos podem ser vistas como um processo iterativo, com feedback contínuo de cada atividade para outras atividades. O ciclo do processo começa com a descoberta de requisitos e termina com sua documentação (SOMMERVILLE, 2011).

<p align = "justify">	Nesse contexto, após definir o escopo com o Rich Picture, foram escolhidas duas técnicas para a elicitação dos requisitos da aplicação: o Questionário e o Brainstorming.

  ### **4.1. Questionário**

<p align = "justify">	Para atender a tarefa de levantamento de requisitos foi realizado um questionário através da ferramenta do Google Forms que tinha como principal intuito validar alguns requisitos que foram levantados pela equipe e poder elicitar o máximo de informação dos participantes do questionário, possibilitando traçar um perfil para o futuro público alvo. O questionário aplicado continha 5 perguntas e foi aplicado a um total de 178 pessoas.

![](https://raw.githubusercontent.com/wiki/Software-Design-2017/EmbelezaMais/image/quest_1.png)

<p align = "justify">	Essa pergunta foi realizada para obter os potenciais clientes que utilizariam a aplicação, pois o foco deste questionário são os prováveis clientes do sistema. Foi definido anteriormente pela equipe que desenvolvimento que os potenciais clientes nesta fase inicial seriam os participantes que responderam a pergunta a cima com Sim ou Talvez. Os usuários que responderam a pergunta como sim são os que com certeza iriam utilizar o sistema, já os que responderam talvez são os potenciais clientes que o sistema terá que ter atrativos para conquistá-los. O total de potenciais usuários foi de 116 o que representa 65,2% dos entrevistados. Foi feita análise das outras perguntas das outras perguntas apenas quem se encaixou em possível cliente.

<p align = "justify">	Muitos autores e guias defendem que é extremamente necessário definir quem é o perfil do público alvo. A autora Mayhew diz que no momento da análise de requisitos de um projeto é necessário definir o perfil do público alvo, tomando isso e as definições de outros autores e guia foram realizadas duas perguntas para um levantamento de informação para definir o perfil do público alvo.

![](https://raw.githubusercontent.com/wiki/Software-Design-2017/EmbelezaMais/image/quest_2.jpg)

<p align = "justify">	O que se esperava obter dessa pergunta era qual era a proporção dos gêneros que frequentavam estabelecimentos de beleza. Conforme as respostas obtidas pode se verificar que os gêneros do potencial público alvo que respondeu a pesquisa foi bem proporcional, tanto o gênero masculino quanto o feminino.

![](https://raw.githubusercontent.com/wiki/Software-Design-2017/EmbelezaMais/image/quest_3.jpg)

<p align = "justify">	Esta segunda pergunta também foi para avaliar a faixa etária público alvo, tinha como objetivo encontrar uma provável faixa etária desse público que foi entrevistado. Os números dessa pergunta mostram que a maior parte dos potenciais clientes estão entre 18 a 25 anos, as outras faixa etárias representam uma parcela menor.

![](https://raw.githubusercontent.com/wiki/Software-Design-2017/EmbelezaMais/image/quest_4.jpg)

<p align = "justify">	A pergunta acima tinha como objetivo verificar qual era a frequência que os potenciais clientes costumam ir em estabelecimentos de beleza. Através dessa pergunta foi possível verificar que o sistema teria uma certa viabilidade quanto a sua utilização, pois  mais da metade dos usuários que disseram que utilizaria o sistema vão aos estabelecimentos no mínimo uma vez por mês. Esse fato levantado pela pesquisa demonstra que haverá um público que utilizará com uma certa frequência o  sistema.

![](https://raw.githubusercontent.com/wiki/Software-Design-2017/EmbelezaMais/image/quest_5.png)

<p align = "justify">	A viabilidade da ferramenta premium do sistema foi notada na entrevista quando mais de 77% dos potenciais clientes disseram que utilizariam um sistema para realizar o agendamento de horários e outros 17% responderam talvez, ou seja, se os clientes indecisos conseguissem ser atraídos pela ferramenta mais de 96% dos entrevistados fariam uso do sistema de agendamento, o que mostra ser um fator relevante com objetivo de agregar valor ao maior número possível de pessoas identificadas como público alvo.

![](https://raw.githubusercontent.com/wiki/Software-Design-2017/EmbelezaMais/image/quest_6.png)

| **Funcionalidade Desejada** | **Quantidade de Votos** | **Porcentagem de Votos** |
| --- | --- | --- |
| Localização de Estabelecimentos | 92 | 79.3% |
| Visualização de Promoções | 99 | 85.3% |
| Agendamento de Serviços | 92 | 79.3% |
| Contato com o Estabelecimento | 67 | 57.8% |
| Avaliação do Estabelecimento | 83 | 71.6% |
| Serviços Disponíveis | 85 | 73.3% |
| Agendar Serviço com servidor específico | 4 | 3.45% |
| Preços dos Serviços | 3 | 2.59% |
| Avaliação, sugestão e dúvidas | 2 | 1.72% |
| Atender a Domicílio | 1 | 0.9% |

  ### **4.2. Brainstorming**

Informações sobre a aplicação desta técnica podem ser encontrados no Artefato [Brainstorming](https://github.com/Software-Design-2017/EmbelezaMais/wiki/Brainstorming), bem como os resultados podem ser vistos nas [Features](Link do Artefato), nas quais estão indicadas a partir de qual técnica foram derivadas - somente Brainstorm, somente Questionário ou ambos -.

# **5. Referências**

>PRESSMAN, R. S. Engenharia de software, Uma abordagem profissional. 7ª ed. Rio de Janeiro: McGraw-Hill, 2011

>PMI. Um guia do conhecimento em gerenciamento de projetos. Guia PMBOK 5a. ed. - _EUA: Project Management Institute_, 2013.

>http://docente.ifrn.edu.br/joaoqueiroz/disciplinas/ihc-interacao-humano-computador/aulas/aula-5 <Acessado em 27/08/2017>

>http://www.scaledagileframework.com/ <Acessado em 28/08/2017>

>MAYHEW, Deborah J. Principales and Guidelines in Software User Interface Design. Englewood Cliffs (New Jersey), PTR Prentice Hall. 1992.

>SOMMERVILLE, I., Engenharia de Software, 9ª Edição. São Paulo: Pearson Prentice Hall, 2011.
