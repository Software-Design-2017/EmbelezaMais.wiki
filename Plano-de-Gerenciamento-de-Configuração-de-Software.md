### Histórico de Revisões

| Data      | Versão | Descrição     | Autor   |
|:---------:|:------:|:-------------:|:-------:|
|23/08/2017 |  1.0   | Ferramentas e Políticas| Ronyell Henrique|

-----
  
[1. Introdução](#1-introdução)  
[2. Ferramentas](#2-ferramentas)  
[3. Políticas](#3-políticas)  
[4. Configuração de Ambiente](#4-configuração-de-ambiente)

-----

## 1. Introdução

<p align="justify">O objetivo deste documento é definir as ferramentas utilizadas para o desenvolvimento do sistema, assim como os procedimentos de gerência de configuração de <i>software</i>.

## 2. Ferramentas

| Ferramenta | Versão | Descrição     |
|:---------:|:------:|:-------------:|
| _Python_ |  3.5.2  | Linguagem de programação utilizada como base do projeto | 
| _Django_ |  1.10.6  | _Framework_ para o desenvolvimento de aplicações _web_ | 
| _GitHub_ |   -  | Sistema de versionamento em nuvem | 
| _Travis CI_ |  -   | Serviço de Integração Contínua conectado ao repositório | 
| _Coveralls_ |  -   | Fornece relatórios relacionados a cobertura do código | 
| _Heroku_ |  -   | Serviço de _deploy_ | 
| _Drive_ |  -   | Compartilhamento de arquivos | 
| _Atom_ |  1.11.2   | Editor de texto | 
| _Flake 8_ |  3.4.1   | Ferramenta de análise estática de código| 
| _ZenHub_ |  -   | Ferramenta para controle e distribuição de _issues_/histórias/épicos | 
| _Hangouts_ |  -   | Comunicação por videoconferência | 
| _Telegram_ |  -   | Comunicação via mensagens | 

## 3. Políticas

### 3.1 Política de _Commits_

<p align="justify">Os <i>commits</i> devem ser atômicos, representando uma funcionalidade ou parte dela. A mensagem deve descrever o que foi produzido de forma sucinta. Além disso, o <i>commit</i> deve ser iniciado com um <i>hash</i> com o número, informando de qual <i>issue</i> o <i>commit</i> faz parte.  O <i>commit</i> deve ser em inglês respeitando o seguinte padrão: <b>< #Número da <i>issue</i> - Texto com a primeira letra da frase maiúscula, verbo no gerúndio, terminando com ponto final. ></b> .

Exemplo: 
* “<i>#1 - Adding makefile.</i>”
* "<i>#2 - Creating user structure.</i>"

### 3.2 Política de _Branches_

<p align="justify">Haverá <b>apenas um repositório</b> com uma <i>branch</i> principal <b>(master)</b> e uma <i>branch</i> auxiliar de desenvolvimento <b>(devel)</b>. Será necessária a criação de <i>branches</i> auxiliares para o desenvolvimento de cada história de usuário ou história técnica, essas serão ramificações da devel. Não será permitido que o desenvolvedor “<i>committe</i>” nas <i>branches</i> devel ou master, caso isso ocorra o <i>commit</i> será excluído e a <i>branch</i> voltará a sua última versão mais estável. 
Após o término da funcionalidade, os desenvolvedores responsáveis deverão mesclar o conteúdo da <i>branch</i> auxiliar na qual a funcionalidade foi desenvolvida com a <i>branch</i> auxiliar de desenvolvimento (devel). Essa tarefa deve ser realizada com o comando  <i>merge</i>. A funcionalidade deverá ser integrada a master através do <i>pull request</i>, onde o qualidade do código será analisada.

As <i>branches</i> auxiliares deverão ser criadas a partir do padrão a seguir: <b>US<Número da <i>User story</i>>-<Descrição (em inglês)> ou TS<Número da <i>Technical story</i>>-<Descrição (em inglês)></b>. Onde US representa as histórias de usuário e TS histórias técnicas. 

Exemplos: 
* “US01-<i>Login</i>” 
* “TS01-<i>RestructureDatabase</i>”

### 3.3 Política de Aprovação do Código

<p align="justify">O código será aprovado caso seja funcional e siga todas as especificações da folha de estilo com a aplicação das técnicas de programação, tais como: indentação, presença de <i>loggings</i>, comentários, ou seja, o uso de programação defensiva. Além disso o código deverá conter uma cobertura de testes mínima determinada pelo time.
O <i>Scrum master</i> da <i>sprint</i> em questão deverá revisar o código presente em cada <i>pull request</i>. Caso não obedeça às regras e não seja explicado o não uso de uma das especificações estabelecidas acima o <i>Scrum master</i> <b>deverá recusar o <i>pull request</i></b> a <i>branch master</i> e voltar a <i> branch devel</i> para a última versão estável.

## 4.0 Utilização de _Issues_

<p align="justify">As <i>issues</i> do github serão utilizadas para que haja uma maior rastreabilidade entre as histórias de usuário e a implementação da funcionalidade. Como as <i>issues</i> tem números únicos, os <i>commits</i> podem ser relacionados a uma <a  href="https://github.com/Software-Design-2017/EmbelezaMais/wiki/Plano-de-Gerenciamento-de-Configura%C3%A7%C3%A3o-de-Software#3-pol%C3%ADticas"><i>issue</i> específica</a>.<p>