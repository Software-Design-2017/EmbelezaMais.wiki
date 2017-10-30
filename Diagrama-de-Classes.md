**Histórico de Revisão**

| **Data** | **Versão** | **Descrição** | **Autor(es)** |
| --- | --- | --- | --- |
| 29/10/2017 | 1.0 | Versão inicial do diagrama de classes | Ronyell Henrique |
| 29/10/2017 | 2.0 | Versão proposta do diagrama de classes | Allan Nobre |
| 29/10/2017 | 3.0 | Padrões de Projeto | Ronyell Henrique |

## Diagrama de Classes 
![](https://raw.githubusercontent.com/wiki/Software-Design-2017/EmbelezaMais/image/framework_diagram.png)

## Padrões de Projeto

### Decorator


### Strategy

<p align="justify"></p>

### Composite

<p align="justify"> Assim como na fase inicial do projeto existe a . Como o <i>framework</i> Django tem sua implementação de <i>models</i>, mapeando-as para tabelas relacionais no banco de dados, não foi possível utilizar o purismo do <i>composite</i>. Além disso, existem alguns métodos padrões já implementados pelas <i>models</i> no Django, como o save, o updade e o delete, é possível sobrescrevê-las em alguns casos isso foi necessário, mas no <i>composite</i> não se fez necessário.</p>

**Onde foi encontrado:**
<p align="justify">A implementação está relacionada as <i>models</i> de Serviços. Observou-se a necessidade de um hierarquia de serviços onde um desses detém uma coleção de outros serviços. Dessa forma foram criadas as <i>models</i> ServiceMakeUp, ServiceNail, ServiceHair e ServiceBeard, além das citadas anteriormente existe um serviço <i>Combo</i> onde este contém uma coleção dos outros serviços. Portanto, a partir desse contexto foi usado o <i>composite</i>.</p>

