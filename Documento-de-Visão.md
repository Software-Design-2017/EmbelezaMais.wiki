**Histórico de Revisão**

| **Data** | **Versão** | **Descrição** | **Autor(es)** |
| --- | --- | --- | --- |
| 19/08/2017 | 1.0 | Introdução | Allan |
| 19/08/2017 | 2.0 | Posicionamento | Allan,Ronyell Henrique, Igor Gabriel |
| 19/08/2017 | 3.0 | Visão geral do produto | Ronyell Henrique, Igor Gabriel, Thiago Nogueira |
| 19/08/2017 | 4.0 | Descrição do Usuário | Igor Gabriel, Marcelo Augusto |
| 22/08/2017 | 5.0 | Revisão e Melhorias  | Allan |


# Índice
[1. Introdução](#1-introdução)  
&nbsp;&nbsp;[1.1. Objetivos](#11-objetivos)  
&nbsp;&nbsp;[1.2. Escopo](#12-escopo)  
&nbsp;&nbsp;[1.3. Visão geral do documento](#13-visão-geral-do-documento)  
&nbsp;&nbsp;[1.4. Definições, acrônimos e abreviações](#14-definições-acrônimos-e-abreviações)  
&nbsp;&nbsp;[1.5. Referências](#15-referências)  
[2. Posicionamento](#2-posicionamento)  
&nbsp;&nbsp;[2.1. Oportunidade de Negócios](#21-oportunidade-de-negócios)  
&nbsp;&nbsp;[2.2. Descrição do problema](#22-descrição-do-problema)  
&nbsp;&nbsp;[2.3. Sentença de Posição do Produto](#23-sentença-de-posição-do-produto)  
[3. Descrição do usuário](#3-descrição-do-usuário)  
&nbsp;&nbsp;[3.1. Usuário](#31-usuário)  
&nbsp;&nbsp;[3.2. Principais necessidades do usuário](#32-principais-necessidades-do-usuário)  
&nbsp;&nbsp;[3.3. Ambiente do usuário](#33-ambiente-do-usuário)  
&nbsp;&nbsp;[3.4. Alternativas e competição](#34-alternativas-e-competição)  
[4. Envolvidos](#4-envolvidos)  
[5. Visão geral do produto](#5-visão-geral-do-produto)  
&nbsp;&nbsp;[5.1. Perspectiva do produto](#51-perspectiva-do-produto)  
&nbsp;&nbsp;[5.2. Recursos do produto](#52-recursos-do-produto)  

# **1. Introdução**

  ### **1.1. Objetivos**

<p align = "justify">O objetivo deste documento é auxiliar a equipe de desenvolvimento, provendo uma visão mais alinhada do escopo do produto para os desenvolvedores. Também é objetivo deste documento validar a ideia central do sistema com o cliente, assim como promover o entendimento do leitor, seja ele usuário ou investidor, acerca da ideia central da plataforma.</p>

  ### **1.2. Escopo**

<p align = "justify">Existem diversos estabelecimentos de beleza, cada qual com sua respectiva vantagem econômico para cada tipo de cliente. Dessa forma, o EmbelezaMais possibilita a união eficiente entre o cliente e o tipo de estabelecimento que mais lhe agrada, permitindo ainda que o estabelecimento possa gerenciar seus serviços de acordo com os agendamentos feitos pelos próprios clientes interessados.<p>

  ### **1.3. Visão Geral do Documento**

<p align = "justify">Este documento contém detalhes a respeito das características do sistema a ser construído, esclarecendo os problemas que estimularam sua criação e as soluções a eles propostas.</p>

<p align = "justify">A organização se dá da seguinte forma: inicialmente estão esclarecidas as razões que influenciaram o desenvolvimento da aplicação, assim como a descrição dos envolvidos. Posteriormente, são apresentados os recursos do produto e suas funcionalidades.</p>

  ### **1.4. Definições, acrônimos e abreviações**

<p align = "justify">Estabelecimento de beleza: salões de beleza, barbearia, salão <i>unissex</i> e afins.</p>

  ### **1.5. Referências**

BeautyDate.Disponível em &lt;https://beautydate.com.br&gt;. Acesso em: 19/08/2017

# **2. Posicionamento**

  ### **2.1. Oportunidade de Negócios**

<p align = "justify">A busca por estabelecimentos de beleza que possam atender corretamente às exigências, seja de preço, serviço, qualidade ou horário, dos clientes é uma realidade atualmente, bem como a necessidade dos donos desses locais de expor seus serviços de forma eficiente e barata, já que estão localizados nos mais variados locais, o que pode dificultar a publicidade do estabelecimento. Dessa forma, o EmbelezaMais visa atuar nesse contexto como uma ponte que liga a procura e a demanda, evitando desperdício de tempo e recursos das duas partes.</p>

  ### **2.2. Descrição do problema**

| **O problema seria** | a dificuldade em encontrar serviços próximos ou horários vagos em estabelecimentos do ramo de beleza, bem como a dificuldade de pequenos negociantes nessa área em expor seu estabelecimento, |
| --- | --- |
| **que afeta** | clientes e donos de estabelecimentos de beleza, |
| **cujo impacto é** | perda de tempo e recursos em busca do serviço ideal, |
| **e uma boa solução seria** | um software que permita ao cliente encontrar o estabelecimento de beleza que melhor se enquadre em sua necessidade atual, podendo agendar serviços ou não. |

  ### **2.3. Sentença de Posição do Produto**

| **Para** | estabelecimentos do ramo de beleza e possíveis clientes |
| --- | --- |
| **que** | no caso do estabelecimento, estão interessados em divulgar e gerenciar seus serviços, e no caso do cliente, estão em busca de serviços de beleza |
| **o EmbelezaMais** | é uma aplicação Web, |
| **que** | possibilita a divulgação e o gerenciamento de serviços de qualquer estabelecimento de beleza e permite a pesquisa e o agendamento de serviços por parte dos clientes |
| **diferente de** | outros sites e ferramentas como o BeautyDate e da maneira tradicional de sair a procura de estabelecimentos aleatoriamente |
| **nosso produto** | possibilita que qualquer estabelecimento no ramo da beleza, independente do porte empresarial, possa divulgar seus serviços, aumentando o número de opções para o cliente que esteja buscando um serviço de seu agrado, sem perda de tempo e recursos. |

# **3. Descrição do Usuário**

  ### **3.1. Usuário**

| **Nome** | **Descrição** | **Responsabilidades** |
| --- | --- | --- |
| Provedor do serviço (Estabelecimento) | Empresa interessada em aumentar a sua demanda de serviços. | Divulgar o estabelecimento, serviços e promoções, tirar dúvidas do cliente e gerenciar os seus horários. |
| Cliente | Pessoa interessada em adquirir algum dos serviços providos pelo estabelecimento do ramo de beleza, como salões de beleza e barbearias. | Pesquisar o serviço interessado, agendar e avaliar serviços, dar opiniões e tirar dúvidas acerca do estabelecimento. |


  ### **3.2. Principais necessidades do usuário**

| **Necessidade** | **Problema** | **Solução Proposta** | **Solução Atual** |
| --- | --- | --- | --- |
| O cliente tem a necessidade de encontrar um local para cortar o seu cabelo ou usufruir de outros serviços do tipo. | A dificuldade de encontrar um local que tenha os serviços requisitados e na qualidade requisitada. | Um sistema web que possibilite o usuário pesquisar um salão de pequeno ou médio porte que tenha o serviço interessado com o auxílio de vários filtros. | O usuário deve pesquisar através do facebook, ir atrás sem o auxílio de um sistema informatizado ou utilizar o BeautyDate que é um serviço de agendamento online para médias e grandes empresas. |
| O estabelecimento tem a necessidade de fazer o gerenciamento dos agendamentos. | A dificuldade em atender múltiplos clientes devido a choques de horários, além da perda destes devido a falta de organizacional operacional que permita agendar serviços. | Um sistema web que possibilita a marcação e cancelamentos de agendamentos online, de forma a facilitar o controle dos agendamentos para o cliente e para o estabelecimentos de pequeno e médio porte. | O agendamento é feito através de telefone, redes sociais, presencialmente ou utilizar o BeautyDate que é um serviço voltado para agendamento de médias e grandes empresas. |
| O estabelecimento tem a necessidade de aumentar a sua quantidade de clientes interessados em seus serviços. | A dificuldade em encontrar novos clientes interessados em seus serviços. | Um sistema web que possibilita a divulgação do estabelecimento, serviços e promoções, assim como o contato com o cliente para tirar dúvidas acerca dos serviços disponíveis. | A divulgação é feita através de cartazes físicos, panfletos e/ou redes sociais, e as dúvidas são tiradas por telefone, redes sociais ou presencialmente. |

  ### **3.3. Ambiente do usuário**

<p align = "justify">O <i>software</i> deve ser acessado a partir de um dispositivo conectado a <i>internet</i>, utilizando um navegador. A experiência do usuário deve ser similar em qualquer que seja o dispositivo, porém pode ser comprometida pela velocidade da <i>internet</i>.</p>

### **3.4. Alternativas e competição**
    
  #### **3.4.1. BeautyDate**

<p align = "justify"> É um site de serviço de agendamento online para estabelecimentos de beleza, onde os clientes escolhem os estabelecimentos e profissionais de sua preferência, definindo o dia e horário do agendamento.</p>

![](https://raw.githubusercontent.com/wiki/Software-Design-2017/EmbelezaMais/image/Beautydate.png)

# **4. Envolvidos**

| **NOME** | **DESCRIÇÃO** | **PRINCIPAIS RESPONSABILIDADES** |
| --- | --- | --- |
| Allan Jefrey Pereira Nobre | Membro da equipe de desenvolvimento. | Executar o projeto, desenvolvendo e mantendo a documentação e o software. |
| Hugo Alves dos Santos Barbosa | Membro da equipe de desenvolvimento. | Executar o projeto, desenvolvendo e mantendo a documentação e o software. |
| Igor Gabriel Marciano Evangelista | Membro da equipe de desenvolvimento. | Executar o projeto, desenvolvendo e mantendo a documentação e o software. |
| João Paulo Nunes Soares | Membro da equipe de desenvolvimento. | Executar o projeto, desenvolvendo e mantendo a documentação e o software. |
| Marcelo Augusto Araújo dos Reis | Membro da equipe de desenvolvimento. | Executar o projeto, desenvolvendo e mantendo a documentação e o software. |
| Ronyell Henrique dos Santos | Membro da equipe de desenvolvimento. | Executar o projeto, desenvolvendo e mantendo a documentação e o software. |
| Thiago Nogueira Freire | Membro da equipe de desenvolvimento. | Executar o projeto, desenvolvendo e mantendo a documentação e o software. |
| Profª. Milene Serrano | Orientadora e Avaliadora do Projeto e Produto | Acompanhar, avaliar e orientar o desenvolvimento do projeto. |
| (Coach) | Orientador do Projeto | Acompanhar e orientar o desenvolvimento do projeto. |


# **5. Visão geral do produto**

  ### **5.1. Perspectiva do produto**

<p align = "justify">O sistema tem como objetivo proporcionar uma maneira simples e prática do usuário, que busca por algum serviço, pesquisar por serviços ou estabelecimentos relacionados a beleza, permitindo uma forma mais confortável de identificar e agendar serviços. Também tem como objetivo proporcionar aos estabelecimentos o gerenciamento de agendamentos de forma automatizada.</p>


  ### **5.2. Recursos do produto**

* <p align = "justify">Filtrar Pesquisa: Este recurso possibilita que o cliente busque estabelecimentos por localização, serviços, horários de funcionamento, tipos de serviços, formas de pagamento, preço do serviço, nome do estabelecimento.</p>
* <p align = "justify">Agendar Serviços: Possibilita que o cliente agende um serviço caso o estabelecimento tenha essa funcionalidade e tenha horário vago.</p>
* <p align = "justify">Gerenciar Agendamento: Possibilita que o estabelecimento gerencie os horários de atendimento, os horários marcados com os clientes e cancelar os horários caso algum imprevisto aconteça.</p>
* <p align = "justify">Comentar dúvidas: Possibilita a postagem de dúvidas, por parte dos clientes, sobre o serviço oferecido pelos estabelecimentos na plataforma. O recurso proporciona uma maior interação entre os usuários, tanto os clientes quanto os donos de estabelecimento.</p>
* <p align = "justify">Visualizar promoções: Este recurso permite a visualização das promoções, por parte dos clientes, disponibilizadas pelos provedores de serviços cadastrados na plataforma .</p>
* <p align = "justify">Avaliar estabelecimento e serviços: Este recurso permite que os clientes consigam avaliar os serviços prestados, assim como a estrutura do estabelecimento, por meio de pontuações.</p>