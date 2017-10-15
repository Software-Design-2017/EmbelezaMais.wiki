# Padrões GOF
## Introdução
Padrões de projeto relacionados a Engenharia de Software são boas soluções que já foram aplicadas e mostraram ser eficiente. Essas soluções se consolidam por resolverem problemas recorrentes relacionados ao contexto do software, tanto no seu desenvolvimento quanto sua manutenção. O padrão de projeto não é algo concreto que já está pronto e só basta utilizar no código. Padrões são boas párticas que estão formalizadas, ou seja, há um modelo genérico de como resolver determinado problema.

Alguns padrões de projetos bem conhecidos são os GOF(Gang of Four). Esses padrões receberam este nome porque o livro que documentou eles a primeira vez possuíam quatro autores. Exitem 23 padrões GOF, estes 23 padrões são divididos em três subcategorias. As categorias são: criacional, estrutural e comportamental.

**Criacional:** Os padrões criacionais estão voltados criação de objetos. Esse padrão visa abstrair o processo de criação de objetos, ou seja, sua instanciação. 

**Estrutural:** Os padrões estruturais são voltados para como as classes e objetos são estruturado. Ele trata das associações entre objetos, identificando a melhor forma de realizar o relacionamento entre as entidades e de combinar estes elementos.

**Comportamental:** Os padrões comportamentais auxiliam sobre como responsabilidades são delegadas as entidades, definindo como cada entidades deve se comportar. Estes padrões facilitam a comunicação entre os objetos, distribuindo as responsabilidades e definindo a comunicação interna.


## Criacionais
### Factory Method

**Quem implementou:** Equipe de desenvolvimento e Django

<p align="justify">Certamente a criação de usuário na maioria das aplicações é um gargalo. Portanto o <i>django</i> implementa uma forma de controle da criação destes, dessa forma, existe um módulo responsável por essa criação. O django também implementa a criação de usuários padrão, no entanto, para a criação da aplicação, no contexto da aplicação não seria o suficiente, dessa forma este foi sobrescrito da mesma forma do gerenciador de criação de contas.</p>

**Onde foi encontrado:**

<p align="justify">A utilização desse padrão no <i>Software</i> se deu pelo fato do gargalo da criação de objetos do tipo usuário. A utilização do padrão não está de forma purista, outra singularidade é a forma de como é implementada, as <i>models</i> contém um objeto do tipo <i>ManagerUser</i> que seria o <i>concrete method</i>, as classes <i>Client e Company</i> representam o <i>concrete product</i> e a classe <i>User</i> representa o <i>product</i>.</p>

## Estruturais
### Composite

**Quem implementou:** Equipe de desenvolvimento

<p align="justify"> A equipe de desenvolvimento utilizou do <i>composite</i> para definir algumas models. Como o <i>framwork</i> Django tem sua implementação de <i>models</i>, mapeando-as para tabelas relacionais no banco de dados, não foi possível utilizar o purismo do <i>composite</i>. Além disso, existem alguns métodos padrões já implementados pelas <i>models</i> no Django, como o save, o updade e o delete, é possível sobrescrevê-las em alguns casos isso foi necessário, mas no <i>composite</i> não se fez necessário.</p>

**Onde foi encontrado:**
<p align="justify">Foi necessário utilizar o <i>composite</i> duas vezes no desenvolvimento da aplicação. A primeira está relacionada as <i>models</i> de Serviços. Observou-se a necessidade de um hierarquia de serviços onde um desses detém uma coleção de outros serviços. Dessa forma foram criadas as <i>models</i> ServiceMakeUp, ServiceNail, ServiceHair e ServiceBeard, além das citadas anteriormente existe um serviço <i>Combo</i> onde este contém uma coleção dos outros serviços. Portanto, a partir desse contexto foi usado o <i>composite</i>.</p>

### Decorator
**Quem implementou:** Equipe de desenvolvimento e Django
	
<p align="justify">Ao utilizarmos as <i>Class-based generic views</i> importada do próprio <i>framework Django</i>,o padrão estrutural <i>Decorator</i> já vem implementado em alguns pontos. Entretanto foi necessário a equipe de desenvolvimento construir alguns decoradores, pois era necessário decorar instâncias de classes com alguns pontos específicos que o <i>Django</i> não oferece suporte nativo, por isso foi necessário sobreescrever e criar alguns métodos no arquivo <i>decorator.py</i> do app de user.</p>

**Onde foi encontrado:**

<p align="justify">A utilização no projeto ocorreu no arquivo decorators.py onde foi necessário criar alguns métodos de verificação para verificar o tipo de usuário. Na classe decorators.py também foi necessário criar o decorator de login de usuário, pois na aplicação os usuários foram sobreescritos da classe User e o decorator padrão verifica apenas se o <i>User</i> está logado e no nosso contexto era necessário saber se o usuário que está logado é uma Companhia ou um Cliete.</p>

### Facade
**Quem implementou:** Django
	
<p align="justify">Ao utilizarmos da estrutura do próprio <i>framework Django</i>,o padrão estrutural <i>Facade</i> já vem implementado. O <i>framwork</i> cria um arquivo chamado <i>urls.py</i> que fica responsável por gerenciar todo o controle de rota entre os arquivos criados no projeto, ou seja, é a fachada criada para o gerenciamento de rotas.</p>

**Onde foi encontrado:**

<p align="justify">A utilização no projeto ocorreu nos arquivos <i>urls.py</i>. Cada <i>app</i> possui seu arquivo responsável por gerenciar as rotas e o projeto possui um arquivo mais externo <i>urls.py</i>  que fica responsável por realizar a interligação das diferentes fachadas de cada app.</p>


## Comportamentais
### Template method
**Quem implementou:** Django
	
<p align="justify">Ao utilizarmos as Class-based generic views importada do próprio framework Django,o padrão estrutural <i>Templete</i> preciso ser implementado. Entretanto em Python/Django o padrão não é aplicado em sua essência purista, pois permite sobreescrita do método que realiza a função do template.</p>

**Onde foi encontrado:**

<p align="justify">A utilização no projeto da Class-based generic views ocorreu nas models onde foi necessário a criar, editar e listar objetos. Na classe models de serviço é possível verificar a implementação deste método. O método responsável por definir a ordem na qual os outros métodos da classe devem ser chamados é o método as_view() que é chamando no arquivo <i>urls.py.</i></p>

### Strategy
**Quem implementou:** Equipe de desenvolvimento
	
<p align="justify">Ao utilizarmos as Class-based generic views importada do próprio framework Django,o padrão estrutural <i>Strategy</i> foi aplicado. Entretanto não foi aplicado em sua essência purista, pois não ouve a herança para implementar novos métodos. Isso aconteceu porque ao utilizarmos a UpdateView das classes genéricas não é necessário criar uma herança para sobreescrever os métodos para implementá-los de uma forma diferente. A classe UpdateView permite que apenas setando nas variáveis definir qual model e qual formulário será renderizado para ser editado, utilizando isso a equipe de desenvolvimento criou uma adaptação do <i>Strategy</i>.</p>

**Onde foi encontrado:**

<p align="justify">A utilização no projeto da ocorreu nas service.views onde foi necessário em tempo de execução definir qual serviço seria editado. Como ServiceMakeUp, ServiceNail, ServiceHair, ServiceBeard herdam de Service. Quando é realizado uma requisição de edição de um serviço é passado como parâmetro uma instância de algum dos filhos de Service e é necessário realizar a verificação a qual classe pertence esse service. Com a definição de qual classe filha pertence a instância é possível renderizar a página de edição, pois cada filho tem seus atributos particulares. </i></p>

### Observer

**Quem implementou:** Equipe de Desenvolvimento e API Google Maps

<p align="justify"> Foi necessário o uso da <i>API Google Maps</i> para determinar o local do estabelecimento ou onde o usuário deseja pesquisar. Foi uma forma encontrada para facilitar a implementação da localização. O observer é feito através de <i>listeners</i> verificando mudanças no mapa ou na pesquisa por algum local específico.</p>

**Onde foi encontrado:**
<p align="justify">O <i>observer</i> foi implementado em <i>Java Script</i>, sendo que muitas das funções já estavam implementadas na própria API, cabendo à equipe de desenvolvimento apenas adaptar ao contexto da aplicação. Um <i>listener</i> foi introduzido para definir a marcação da localização no mapa e estes dados (latitude e longitude) são redirecionados para campos de latitude e longitude do formulário.</p>


# Referências
` - Django Design Patterns and Best Practices. Edtion 2015. ISBN 978-1-78398-664-4`<br>
` - Padrões de Projetos - Soluções Reutilizáveis - Gamma Erich`