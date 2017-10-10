**Número da Sprint**: 3

**Data de Início**: 24/09/2017

**Data de Término**: 07/10/2017

**Duração**: Quatorze dias (Duas Semanas)

**Pontos Planejados**: 17

**Pontos Adicionados**: 21

**Pontos Totais**: 38

-------

[1. Papéis](#1-papéis)

[2. Pareamento](#2-pareamento)

[3. Planejamento das Histórias](#3-planejamento-das-histórias)

[4. Histórias da _Sprint_](#4-histórias-da-sprint)

-------

## 1. Papéis

![Imagem](https://raw.githubusercontent.com/wiki/Software-Design-2017/EmbelezaMais/image/Sprint3/ScrumMaster3.png)

## 2. Pareamento 

Assim como na _Sprint 2_, não haverá pareamento entre os membros, porém em algumas histórias o pareamento será necessário, pois as histórias que serão desenvolvidas tem um certo grau de dependência.


## 3. Planejamento das Histórias  
Para essa _sprint_ foram priorizadas duas novas _features_: Filtrar Estabelecimento e Manter Promoção. Deste modo, cinco histórias foram derivadas dessas _features_  

Contudo, a _sprint_ passada deixou oito histórias de dívida técnica, que são as US02, US06, US11, US15, US16, US17, US18 e a TS03, que serão realizadas nessa _sprint_. Apenas uma história técnica foi priorizada para essa _sprint_, que é de filtrar estabelecimento por localização, além da divida da _sprint_ passada.


## 4. Histórias da _Sprint_
----------

**US02** - Eu, como cliente, desejo editar meu perfil para atualizar meus dados.  

**Critérios de Aceitação**:  
- Criar página de edição de dados.
- Mostrar os dados pessoais na tela (pré-carregar os dados do banco).
- Dados que podem ser editados : email, senha e nome.
- Validar os campos da edição. 

**Pontos**: 2

**Responsável**: Hugo Alves  

----------

**US06** - Eu, como responsável pelo estabelecimento, desejo editar os dados do estabelecimento para atualizar os dados do estabelecimento.  

**Critérios de Aceitação**:  
- Criar página de edição de dados.
- Mostrar os dados do estabelecimento na tela (pré-carregar os dados do banco).
- Dados que podem ser editados : email, senha, nome, horário de funcionamento, formas de pagamento, localização, imagem(ns),etc. (Olhar diagrama de classes).
- Validar os campos da edição.

**Pontos**: 2

**Responsável**: Igor Gabriel

----------

**US11** - Eu, como responsável pelo estabelecimento, desejo editar um serviço para atualizar esses dados.  

**Critérios de Aceitação**:  
- Criar página de edição de serviços.
- Mostrar os dados dos serviços na tela (pré-carregar os dados do banco).
- Todos os dados de serviço podem ser editados.
- Validar campos de edição.

**Pontos**: 2

**Responsável**: Thiago Nogueira    

----------

**US15** - Eu, como responsável pelo estabelecimento, desejo cadastrar funcionário para divulgá-los aos clientes. 

**Critérios de Aceitação**:  
- Criar página para o dono do estabelecimento registrar seus funcionários, com nome do funcionário, especialidade, horário que ele atende e os serviços que ele realiza.
- Validar campos do registro.

**Pontos**: 2 

**Responsável**: Marcelo Augusto    

----------

**US16** - Eu, como responsável pelo estabelecimento, desejo editar dados do funcionário para atualizar esses dados.  

**Critérios de Aceitação**:  
- Criar página de edição de funcionários.
- Mostrar os dados dos funcionários na tela (pré-carregar os dados do banco).
- Todos os dados do funcionário podem ser editados.
- Validar campos de edição.

**Pontos**: 2

**Responsável**: Marcelo Augusto e Thiago Nogueira

----------

**US17** - Eu, como responsável pelo estabelecimento, desejo excluir um funcionário para desvinculá-lo ao estabelecimento.  

**Critérios de Aceitação**:  
- Criar botão de deleção de funcionário.
- Exibir mensagem confirmando a exclusão de um funcionário.
- Excluir funcionário.

**Pontos**: 1 

**Responsável**: Marcelo Augusto e Thiago Nogueira

----------

**US18** - Eu, como responsável pelo estabelecimento, desejo listar funcionários para ter controle sobre eles.

**Critérios de Aceitação**:  
- Criar página para listar os funcionários.
- Listar os funcionários. 

**Pontos**: 1 

**Responsável**: Marcelo Augusto   

----------

**TS03** - Eu, como desenvolvedor, desejo implementar localização automatizada para facilitar o filtro de busca por localização.  

**Critérios de Aceitação**:  
- Adicionar a API do Google Maps.
- Realizar busca por endereço.
- Realizar busca por CEP.
- Marcar localização no mapa. 


**Pontos**: 8 

**Responsável**: Allan Jefrey    

----------

**US09** - Eu, como cliente, desejo visualizar a página do estabelecimento para ter acesso as informações do estabelecimento.

**Critérios de Aceitação**:  
- Criar página para que o cliente possa visualizar as informações e serviços do estabelecimento.
- Listar todos os serviços fornecidos pelo estabelecimento. 

**Pontos**: 2 

**Responsável**: Ronyell Henrique

----------

**US04** - Eu, como cliente, desejo visualizar meu perfil para ter acesso às informações pessoais.

**Critérios de Aceitação**:  
- Criar página de perfil do cliente.
- Mostrar as informações do cliente carregados do banco de dados. 

**Pontos**: 1 

**Responsável**: Hugo Alves

----------

**US14** - Eu, como cliente, desejo visualizar serviços para saber os serviços disponíveis em um estabelecimento.

**Critérios de Aceitação**:  
- Criar pop-up para que o cliente possa visualizar um dos serviços disponíveis pelo estabelecimento.
- Criar botão no pop-up para voltar para a página de serviços.

**Pontos**: 2 

**Responsável**: Ronyell Henrique

----------

**US22** - Eu, como cliente, desejo filtrar estabelecimento por localização para encontrar um estabelecimento em determinada localidade.

**Critérios de Aceitação**:  
- Comparar localização informada com a localização do estabelecimento.
- Listar estabelecimentos em ordem de mais próximos.

**Pontos**: 5 

**Responsável**: Allan Jefrey e Ronyell Henrique

----------

**US23** - Eu, como responsável pelo estabelecimento, desejo criar uma promoção para divulgá-la aos clientes.

**Critérios de Aceitação**:  
- Criar página para o dono do estabelecimento registrar promoções, com os campos de nome, descrição e preço.
- Validar os campos de registro.

**Pontos**: 2 

**Responsável**: João Paulo

----------

**US24** - Eu, como responsável pelo estabelecimento, desejo editar uma promoção para atualizar esses dados.

**Critérios de Aceitação**:  
- Criar página de edição de promoções.
- Mostrar os dados da promoção na tela (dados pré-carregados do banco).
- Os campos de nome, descrição e preço devem ser editados.
- Validar campos de edição.

**Pontos**: 2 

**Responsável**: João Paulo

----------

**US25** - Eu, como responsável pelo estabelecimento, desejo excluir uma promoção para desvinculá-la ao estabelecimento.

**Critérios de Aceitação**:  
- Criar botão para deleção de promoção.
- Exibir mensagem confirmando a deleção de uma promoção.
- Excluir promoção.

**Pontos**: 1 

**Responsável**: João Paulo

----------

**US26** - Eu, como responsável pelo estabelecimento, desejo listar promoções para ter o controle sobre minhas promoções.

**Critérios de Aceitação**:  
- Criar página para listar promoção.
- Listar promoções.

**Pontos**: 1 

**Responsável**: João Paulo

----------

**TS04** - Eu, como desenvolvedor, desejo integrar as páginas da aplicação para possibilitar a navegabilidade do site.

**Critérios de Aceitação**:  
- Verificar todas as páginas que necessitam de integração.
- Integrar todas as páginas.

**Pontos**: 2 

**Responsável**: Hugo Alves

----------