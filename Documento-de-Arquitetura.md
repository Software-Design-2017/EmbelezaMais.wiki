**Histórico de Revisão**

| **Data** | **Versão** | **Descrição** | **Autor(es)** |
| --- | --- | --- | --- |
| 19/08/2017 | 1.0 | Introdução | João Paulo |
| 19/08/2017 | 2.0 | Representação da Arquitetura | João Paulo |
| 19/08/2017 | 3.0 | Versão inicial do Diagrama de Pacotes | João Paulo |
| 19/08/2017 | 4.0 | Versão inicial do Diagrama de Arquitetura | Ronyell |
| 03/09/2017 | 5.0 | Atualização do diagrama de classes | Ronyell |

# Índice
[1. Introdução](#1-introdução)  
&nbsp;&nbsp;[1.1. Finalidade](#11-finalidade)  
&nbsp;&nbsp;[1.2. Escopo](#12-escopo)   
[2. Representação da Arquitetura](#2-representação-da-arquitetura)   
[3. Visão Lógica](#3-visão-lógica)  
&nbsp;&nbsp;[3.1. Diagrama de Pacotes](#31-diagrama-de-pacotes)  
&nbsp;&nbsp;[3.2. Diagrama de Sequências](#32-diagrama-de-sequências)   
[4. Visão de implementação](#4-visão-de-implementação)

&nbsp;&nbsp;[4.1. Diagrama de Classes](#31-diagrama-de-classes)  
[5. Referências](#4-referências) 

----

# **1. Introdução**

  ### **1.1. Objetivos**

<p align = "justify">Este documento tem como objetivo apresentar uma visão da arquitetura escolhida para o software. Para isso são utilizadas abordagens diversas em diferentes aspectos do sistema, de modo a explicitar as decisões arquiteturais que foram tomadas pela equipe durante a definição do escopo.</p>

  ### **1.2. Escopo**

<p align = "justify">O documento explora a arquitetura do aplicativo Missão Nascente, para sistemas Android, explicitando suas características, metas e restrições arquiteturais.<p>

# **2. Representação da Arquitetura**

<p align = "justify">	A arquitetura que será adotado no projeto será a arquitetura padrão para projetos django, o MTV.Esse padrão é baseado em três componentes: Model,template e view.</p>

<p align = "justify">	A arquitetura do Django, de acordo com o DjangoBook, é uma framework que segue o MVC da sua própria maneira como MTV. Na arquitetura MTV as os pacotes funcionam da seguinte maneira:</p>

* Model: A Model não se altera de acordo com a representação descrita no MVC.

* Template: A Template é implementação da View.

* View: A View é implementação da Controller.

<p align = "justify"> A principal diferença entre os dois padrões é que o próprio Django cuida da parte Controladora (Código de Software que controla as interações entre o Modelo e a Vista), deixando-nos com o modelo. O modelo é um arquivo HTML misturado com Django Template Language (DTL).</p>

# **3. Visão Lógica**

  ### **3.1. Diagrama de Pacotes**

![](https://raw.githubusercontent.com/wiki/Software-Design-2017/EmbelezaMais/image/diagrama_de_pacotes.png)

  ### **3.1. Diagrama de Sequências**

# **4. Visão de Implementação**

  ### **4.1. Diagrama de Classes**



![](https://raw.githubusercontent.com/wiki/Software-Design-2017/EmbelezaMais/image/classesmodel.png)
[Imagem](https://raw.githubusercontent.com/wiki/Software-Design-2017/EmbelezaMais/image/classesmodel.png)
![](https://raw.githubusercontent.com/wiki/Software-Design-2017/EmbelezaMais/image/classesview.png)
[Imagem](https://raw.githubusercontent.com/wiki/Software-Design-2017/EmbelezaMais/image/classesview.png)


# **5. Referências**