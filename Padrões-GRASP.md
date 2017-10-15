---

## 1. Padrões Grasp

<p align="justify">Padrões são princípios e soluções usados durante a criação do software, codificados em um formato estruturado, descrevendo o problema e a respectiva solução adotada.
</p>
<p align="justify">Eles podem ser aplicados a novos contextos, e trazem orientações sobre como podem ser utilizados e suas implicações (como deve ser implementado, análise de custo-benefício).
</p>
<p align="justify">Os padrões seguem um formato típico, com um nome, problema onde deve ser utilizado e detalhamento da solução, como implementá-la e suas variações e vantagens.</p>

<p align="justify">Os princípios e o raciocínio utilizado para atribuir responsabilidades (fazer e conhecer) de objetos podem ser descritos de modo metódico, explicável e repetível. Esses princípios são os <b>Padrões Grasp</b>.</p>

<p align="justify">Durante o desenvolvimento dos padrões GoF são necessários a utilização de vários dos padrões GRASP.</p>

---

## 2. Criador
<p align="justify"> O padrão criador faz a atribuição a uma classe a responsabilidade de criação de objetos de outra classe.</p>

<p align="justify"> O padrão do criador foi utilizado na criação de objetos usuário em um momento específico, ou seja, a classe <i>UserManager</i> é responsável por criar o objeto do tipo <i>User</i> ou suas filhas, <i>Company</i> ou <i>Client</i>, através do registro na camada de persistência e retorno deste objeto, caso o cadastro tenha sido feito de forma correta.</p>

## 3. Especialista da Informação

## 4. Alta coesão

<p align="justify">Trata-se do conceito onde uma classe deve fazer apenas o que é faz sentido para ela.</p>
<p align="justify">A alta coesão no projeto foi garantida através da grande modularização em suas classes, garantindo assim que cada classe tem a responsabilidade única de comunicar os dados da sua entidade referente da aplicação para o banco de dados e vice-versa. Como por exemplo, na camada <i>view</i> do <i>app user</i> são criadas as classes: </p>

* <i>ClientProfile:</i> Que cuida exclusivamente das atividades de edição e visão do <i>profile</i> do cliente.
* <i>CompanyAction: </i> Que cuida exclusivamente das atividades do CRUD da companhia.
* <i>LoginView: </i> Que cria uma classe que será herdada pelos <i>logins</i> da companhia e do cliente.
* <i>LoginClientView: </i> Que cuida do <i>login</i> do cliente.
* <i>LoginCompanyView: </i> Que cuida do <i>login</i> da compania.
* <i>LogoutView: </i> Que cuida exclusivamente do <i>logout</i> do usuário.

<p align="justify">Assim como nos exemplos citados acima, seguiu-se o padrão de criar classes com responsabilidades únicas durante todo o desenvolvimento do sistema.</p>

## 5. Baixo Acoplamento

<p align="justify">O conceito de baixo acoplamento nos diz que uma classe deve depender o mínimo possível de outras classes.</p>
<p align="justify">Durante o desenvolvimento de um sistema, ao se utilizar a arquitetura MVC é conseguido tirar o acoplamento entra as camadas de modelo e de interface com o usuário, criando as classes controladoras que fazem uma interface entre essas duas camadas. Logo é possível enxergar o padrão GRASP de baixo acoplamento nas classes <i>views</i> que no <i>Django</i> fazem o papel de <i>controller</i> entre as camadas <i>template</i> e <i>model</i>.</p>

## 6. Polimorfismo

<p align="justify"> Polimorfismo é o princípio do qual as subclasses de uma hierarquia são capazes de invocar métodos com mesma assinatura mas com comportamentos diferentes. Atribuir responsabilidades as classes usando o polimorfismo é indicado quando o comportamento varia de acordo com as classes.</p>

<p align="justify"> Esse padrão foi utilizado em várias partes do projeto, como na hierarquia de usuários, serviços, pesquisas, formulários, login, etc. Algumas já são implementadas pelo próprio <i>framework</i> como a hierarquia das <i>models</i>, <i>forms</i> e das classes <i>generic</i> onde pode-se sobrescrever apenas o que é necessário, como validações dos campos, formas de receber requisições e tratá-las, etc. Para fins práticos não serão explicitadas todos os lugares onde este padrão foi usado.</p>

* **Exemplo**: Pesquisa
<p align="justify"> A classe <i>Search</i> determina o método <i>get_type_search</i> onde é analisado qual a pesquisa será analisada. As classes <i>SearchLocation</i>, <i>SearchParking</i>, <i>SearchTargetGenre</i> e <i>SearchMany</i> implementam esse método de forma específica para o seu contexto, dessa forma que o polimorfismo é utilizado.</p>

## 7. Indireção

<p align="justify">Criação de classes auxiliares, que façam o contato entre duas outras classes. Com o intuito de melhorar a coesão e abaixar o acoplamento.</p>

<p align="justify">Craig Larman cita em seu livro “Utilizando UML e padrões” que o objetivo do padrão indireção é “atribuir responsabilidade a um objeto intermediário para ser o mediador entre outros componentes ou serviços, para que eles não sejam diretamente acoplados." O intermediário cria uma indireção entre os outros componentes.</p>

<p align="justify">O padrão de indireção auxilia o baixo acoplamento entre dois elementos, atribuindo a um objeto intermediário a responsabilidade de ser o mediador entre eles. Um exemplo clássico de indireção é a introdução do componente controlador para mediação entre dados (camada <i>model</i>) e sua representação (camada <i>view</i>) no padrão MVC.</p>

<p align="justify">No <i>Django</i> temos o MTV <i>(Model-Template-View)</i> a camada <i>view</i> age como uma camada <i>controller</i>. E essas controladoras implementam o padrão GRASP indireção. Logo as classes <i>ClientProfile, CompanyAction, LoginView, LoginCompanyView, LoginClientView</i> e <i>LogoutView</i> da camada <i>view</i> do <i>app user</i> aplicam o padrão de indireção. Existem outras aplicações similares nos oustros <i>apps</i> do sistema.</p>

## 8. Controlador

<p align="justify">Assim como dito no item <a href="#7-indire%C3%A7%C3%A3o">7. Indireção</a>
 a camada <i>view</i> que implementa as classes <i>views</i> age como uma controladora e estas implementam o padrão controlador.</p>