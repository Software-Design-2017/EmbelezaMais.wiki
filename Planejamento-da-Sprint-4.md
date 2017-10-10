**Número da Sprint**: 4

**Data de Início**: 08/10/2017

**Data de Término**: 14/10/2017

**Duração**: Sete Dias (Uma Semana)

**Pontos Planejados**: 39

**Pontos Adicionados**: 1

**Pontos Totais**: 40

-------

[1. Papéis](#1-papéis)

[2. Pareamento](#2-pareamento)

[3. Planejamento das Histórias](#3-planejamento-das-histórias)

[4. Histórias da _Sprint_](#4-histórias-da-sprint)

-------

## 1. Papéis

![Imagem](https://raw.githubusercontent.com/wiki/Software-Design-2017/EmbelezaMais/image/Sprint4/ScrumMaster4.png)

## 2. Pareamento 

![Imagem](https://raw.githubusercontent.com/wiki/Software-Design-2017/EmbelezaMais/image/Sprint4/Pareamento4.jpeg)

## 3. Planejamento das Histórias  

Para essa _sprint_ foi priorizada uma nova _feature_: Reservar Serviço, de modo que duas histórias foram derivadas e priorizadas a partir dela.

Contudo, a _Sprint_ passada deixou seis histórias de dívida técnica, sendo elas: US03, US15, US16, US17, US18 e US19. Apesar de ser, aparentemente, um número elevado, apresentou uma melhora em relação as sprints anteriores. Dessa seis dívidas, 5 pertencem a um _CRUD_ de Funcionário, de modo que não será implementada devido a prioridade de escopo ter sido alterada para essa _Sprint_, contudo a US03 foi re-priorizada devido a simplicidade de implementação e por estar sendo arrastada a muito em sprints anteriores.

O restante das histórias priorizadas deram-se visando o fechamento de um escopo inicial do projeto para a próxima entrega, além da implementação de possíveis padrões de projeto devido à avaliação da disciplina.

## 4. Histórias da _Sprint_

**US03** - Eu, como cliente, desejo excluir meu perfil para me desvincular da aplicação.

**Critérios de Aceitação**:

- Mostrar o botão para deletar conta.
- Mensagem informando se o usuário deseja deletar sua conta.
- Pedir senha para confirmar deleção da conta.
- Deletar conta.

**Pontos**: 1

**Responsáveis**: João, Thiago.

----------

**US27** - Eu, como cliente, desejo filtrar estabelecimento por gênero alvo para encontrar um estabelecimento com o gênero alvo desejado.

**Critérios de Aceitação**:  
- Aplicar padrão de projeto _composite_.
- Escolher opção de pesquisa.
- Mostrar os estabelecimentos de acordo com a opção de pesquisa escolhida.

**Pontos**: 5

**Responsáveis**: Allan, Ronyell.

----------

**US28** - Eu, como cliente, desejo filtrar estabelecimento por disponibilidade de estacionamento para encontrar um estabelecimento que possua estacionamento caso seja necessário. 

**Critérios de Aceitação**:  
- Aplicar padrão de projeto _composite_.
- Escolher opção de pesquisa.
- Mostrar os estabelecimentos de acordo com a opção de pesquisa escolhida.

**Pontos**: 5

**Responsáveis**:  Allan, Ronyell.    

----------

**US29** - Eu, como, cliente desejo filtrar estabelecimento pelo nome para encontrar um estabelecimento específico com o nome desejado.

**Critérios de Aceitação**:  
- Aplicar padrão de projeto _composite_.
- Escolher opção de pesquisa.
- Mostrar os estabelecimentos de acordo com a opção de pesquisa escolhida.

**Pontos**: 8

**Responsável**:  Marcelo.

----------

**US30** - Eu, como, cliente desejo agendar um serviço para usufruir deste em um estabelecimento sem preocupações com filas e esperas.

**Critérios de Aceitação**:  
- Somente cliente logado pode fazer agendamento.
- Abrir tela - ou Pop-Up, ou no próprio modal - de agendamento de um serviço ao clicar no botão "Reservar" do Serviço.
- Informar se o serviço feito será a domicílio ou no próprio estabelecimento, dependendo se o serviço pode ser feito a domicílio ou não.
- Informar horário e data desejados com campos específicos de data e horário, sem ser escrito como String.
- Quando clicar em agendar aparecer uma mensagem de feedback de agendamento efetuado.

**Pontos**: 13

**Responsável**:  Hugo, Igor.

----------

**US31** - Eu, como, cliente desejo acessar meus serviços agendados para saber quais destes foram marcados recentemente.

**Critérios de Aceitação**:  
- Criar tela pra ver os agendamentos efetuados.
- Os agendamento devem aparecer com os seguintes dados: Estabelecimento, Serviço, Data, Horário, se Será a Domicílio ou não, Preço.

**Pontos**: 3

**Responsável**:  Hugo, Igor.

----------

**TS05** - Eu, como desenvolvedor, desejo padronizar a linguagem do sistema para possibilitar a portabilidade deste em diferentes línguas.

**Critérios de Aceitação**:  
- Identificar todas as palavras que aparecerão ao usuário e colocar em inglês no código.
- Criar o interpretador para passar as palavras em inglês no código para português.
- No html, as palavras em inglês devem estar em português.

**Pontos**: 5 

**Responsável**: João, Thiago

----------