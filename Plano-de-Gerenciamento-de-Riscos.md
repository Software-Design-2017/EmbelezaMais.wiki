### **Histórico de Revisão**

  |**Data**   |  **Versão**  | **Descrição**  |                        **Autor(es)**|
  |------------ |------------ |--------------------------------------| ------------------|
  |27/08/2017   |1.0|          Abertura do Documento                  |Ronyell Henrique|
  |27/08/2017  | 2.0 |         Introdução/EAR                        | Ronyell Henrique, Allan Nobre|
  |27/08/2017  | 3.0  |        SWOT/Análise quantitativa dos Riscos   |Ronyell Henrique, Allan Nobre|
  |27/08/2017 |  4.0   |       Registro dos Riscos                   | Ronyell Henrique|

# 1. Introdução

O objetivo deste documento é explicitar como acontecerá o gerenciamento
de riscos. O gerenciamento de riscos está incluso no processo de
gerenciamento de projeto que inclui, além dos riscos, pessoas, custos,
escopo, etc. O documento define como será identificado, mantido e
controlado todos os riscos.

# 2. Estrutura Análitica de Riscos

A EAR é uma representação hierárquica dos riscos, de acordo com suas categorias de riscos.

<img src="https://raw.githubusercontent.com/wiki/Software-Design-2017/EmbelezaMais/image/EAR.png">


## 2.1 Descrição dos itens da EAR

### 2.1.1 Técnico

**Tecnologia** - É relativo a riscos relacionados a tecnologias e
ferramentas utilizadas no projeto.

**Requisitos** - Refere-se a riscos ligados aos requisitos, bem como
serão geridos.

**Qualidade** - Corresponde a riscos que estão relacionados a qualidade
do *software* construído.

### 2.1.2 Externo

**Mercado** - Representa os riscos relacionados com o mercado em que o
produto será inserido.

**Cliente** - Diz respeito aos riscos relacionados com o cliente, como
aprovação da solução. No caso do EmbelezaMais da ausência um cliente
específico também representa um risco.

**Ambiente** - Condiz com os riscos referentes ao ambiente que os
estudantes estão inseridos, no caso desse projeto um risco a ser
registrado seria a realização de greves.

### 2.1.3 Organizacional

**Recursos Humanos** - Corresponde aos riscos relacionados aos recursos
humanos, bem como o comprometimento da equipe de desenvolvimento e falta
de comunicação entre as partes envolvidas.

**Priorização** - São riscos relacionados aos erros de priorização,
gerando atrasos nas entregas, por existir dependências entre as tarefas.

### 2.1.4 Gerência de Projeto

**Planejamento** - São riscos relacionados a erros de planejamento, como
tarefas grandes em períodos curtos.

**Estimativa** - São erros que dizem respeito a erros de estimativa,
como por exemplo erros de pontuação de histórias de usuário.

**Controle** - São riscos referentes a falta de ação sobre riscos
identificados.

# 3. *Strengths-Weaknesses*-*Opportunities-Threats(*SWOT*)*

Ao conhecer as forças, oportunidades, fraquezas e ameaças que influem no projeto é possível planejar-se e projetar soluções mais eficientes. Dessa forma, utiliza-se a análise SWOT, conhecida também como FOFA (Forças-Oportunidades-Fraquezas-Ameaças), no planejamento estratégico das empresas ou de novos projetos, pois consiste na realização de um diagnóstico completo sobre o negócio e o ambiente que o cerca, permitindo, assim, um embasamento para formular estratégias de gestão e marketing com mais segurança.

O resultado da análise é a criação da matriz, também chamada de Matriz SWOT, que ajuda a identificar os principais fatores internos a serem trabalhados e os pontos externos que demandam atenção. Segue abaixo a Matriz SWOT do Embeleza Mais.

<img src="https://raw.githubusercontent.com/wiki/Software-Design-2017/EmbelezaMais/image/FOFA.png">


# 4. Análise quantitativa dos riscos

A análise quantitativa dos riscos será feita através da matriz de
probabilidade e impacto, cada risco é classificado de acordo com a sua
probabilidade de ocorrência e impacto em um objetivo, se ele realmente
ocorrer. A organização deve determinar que combinações de probabilidade
e impacto resultam em uma classificação de alto risco, risco moderado e
baixo risco.

## 4.1 Probabilidade

  |**Probabilidade**   |**Intervalo(%)**  | **Peso**|
  |------------------- |----------------- |----------|
  |Muito Baixa         |0 - 20           |  1|
  |Baixa               |21 - 40         |   2|
  |Média               |41 - 60        |    3|
  |Alta                |61 - 80       |     4|
  |Muito Alta          |81 - 100     |      5|

## 4.2 Impacto

  |**Impacto**   |**Descrição**                                       |**Peso**|
  |------------- |--------------------------------------------------- |----------|
  |Muito Baixo   |Quase imperceptível para o projeto                  |1|
  |Baixo         |Emite pouco impacto sobre o projeto                 |2|
  |Médio         |Existe um impacto considerável, mas é recuperável   |3|
  |Alto          |Existe grande impacto no projeto                    |4|
  |Muito Alto    |Impede o prosseguimento do projeto                  |5|

### 

### 4.3 Prioridade

 | **P / I**    | Muito Baixo  | Baixo  | Médio   |Alto   |Muito Alto|
 | -------------| -------------| -------| ------- |------ |------------|
 | Muito Baixa |  1            | 2      | 3       |4      |5|
 | Baixa       |  2            | 4      | 6       |8      |10|
 | Média       |  3            | 6      | 9       |12     |15|
 | Alta        |  4            | 8      | 12      |16     |20|
 | Muito Alta  |  5            | 10     | 15      |20     |25|

# 5. Registro dos Riscos Identificados

## 5.1 Riscos Técnicos
<table class="table table-bordered table-hover table-condensed">
<tbody>
<td><b>Risco</b></td>
<td><b>Impacto</b></td>
<td><b>Probabilidade</b></td>
<td><b>Prevenção</b></td>
<td><b>Resposta</b></td>
<td><b>Prioridade</b></td>
</tr>
<tr>
<td>Dificuldade com as tecnologias utilizadas</td>
<td>Muito Alto</td>
<td>Média</td>
<td>Realização de treinamentos e pareamento</td>
<td>Pareamento</td>
<td>15</td>
</tr>
<tr>
<td>Dificuldade de Identificar requisitos</td>
<td>Muito Alto</td>
<td>Muito Baixa</td>
<td>Utilizar técnicas para elicitar requisitos</td>
<td>Refinar e replanejar obtenção de requisitos</td>
<td>5</td>
</tr>
<tr>
<td>Dificuldade na rastreabilidade de requisitos</td>
<td>Alto</td>
<td>Baixa</td>
<td>Definir rastreabilidade</td>
<td>Inspecionar requisito</td>
<td>8</td>
</tr>
<tr>
<td>Complexidade na manutenção do código</td>
<td>Alto</td>
<td>Baixa</td>
<td>Definir padrões</td>
<td>Revisar código e utilização do pareamento</td>
<td>8</td>
</tr>
</tbody></table>

## 5.2 Riscos Externos
<table class="table table-bordered table-hover table-condensed">
<tbody><tr>
<td><b>Risco</b></td>
<td><b>Impacto</b></td>
<td><b>Probabilidade</b></td>
<td><b>Prevenção</b></td>
<td><b>Resposta</b></td>
<td><b>Prioridade</b></td>
</tr>
<tr>
<td>Ausência de cliente</td>
<td>Médio</td>
<td>Média</td>
<td>Definir o escopo utilizando técnicas</td>
<td>Revisar escopo</td>
<td>9</td>
</tr>
<tr>
<td>Professores da Universidade de Brasília entrarem em greve</td>
<td>Muito Alto</td>
<td>Alta</td>
<td>-</td>
<td>-</td>
<td>20</td>
</tr>
</tbody></table>
  
## 5.3 Riscos de Organização
<table class="table table-bordered table-hover table-condensed">
<tbody><tr>
<td><b>Risco</b></td>
<td><b>Impacto</b></td>
<td><b>Probabilidade</b></td>
<td><b>Prevenção</b></td>
<td><b>Resposta</b></td>
<td><b>Prioridade</b></td>
</tr>
<tr>
<td>Falta de comprometimento ou desistência da disciplina por algum integrante da equipe</td>
<td>Muito Alto</td>
<td>Baixa</td>
<td>Motivar membros</td>
<td>Re-distribuir tarefas</td>
<td>10</td>
</tr>
<tr>
<td>Falta de comunicação entre os membros da equipe</td>
<td>Alto</td>
<td>Muito Baixo</td>
<td>Utilizar meios de comunicação online</td>
<td>Incorporar novos meios de comunicação</td>
<td>4</td>
</tr>
<tr>
<td>Dependência entre tarefas</td>
<td>Muito Alto</td>
<td>Alto</td>
<td>Utilizar pareamento</td>
<td>Reanalisar tarefas</td>
<td>20</td>
</tr>
</tbody></table>

## 5.4 Riscos de Gerência do Projeto
<table class="table table-bordered table-hover table-condensed">
<tbody><tr>
<td><b>Risco</b></td>
<td><b>Impacto</b></td>
<td><b>Probabilidade</b></td>
<td><b>Prevenção</b></td>
<td><b>Resposta</b></td>
<td><b>Prioridade</b></td>
</tr>
<tr>
<td>Escopo muito grande</td>
<td>Médio</td>
<td>Muito Alta</td>
<td>Delimitar e priorizar escopo</td>
<td>Replanejar escopo</td>
<td>15</td>
</tr>
<tr>
<td>Escopo mal definido</td>
<td>Muito Alto</td>
<td>Baixo</td>
<td>Identificar requisitos utilizando técnicas de elicitação</td>
<td>Redefinir Escopo</td>
<td>10</td>
</tr>
<tr>
<td>Estimativa de esforço erroneamente</td>
<td>Alto</td>
<td>Alto</td>
<td>-</td>
<td>Re-atribuição de pontos sobre histórias de usuário</td>
<td>16</td>
</tr>
<tr>
<td>Atraso na entrega de tarefas</td>
<td>Muito Alto</td>
<td>Muito alto</td>
<td>Utilização de um cronograma com atribuição de tempo suficiente</td>
<td>Reavaliar cronograma</td>
<td>25</td>
</tr>
</tbody></table>


# 6. Referências

> PMI. Um guia do conhecimento em gerenciamento de projetos. Guia PMBOK 5a. ed. - _EUA: Project Management Institute_, 2013.