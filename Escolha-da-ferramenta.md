## Processo de escolha da ferramenta
Abaixo temos o processo definido pelo grupo para a escolha da ferramenta.

![Processo para escolha das ferramentas](images/processo_ferramentas_verival.png)

As atividades do processo consistem basicamente em: <br>
**Pesquisar Ferramentas:** consiste em pesquisar ferramentas para testes de aceitação utilizadas no python web (django python) por sua comunidade.<br>
**Listar Ferramentas:** identificar as ferramentas encontradas na pesquisa.<br>
**Analisar Ferramentas:** fazer uma análise sobre as principais ferramentas.<br>
**Testar Ferramentas:** testar as melhores ferramentas analisadas. <br>
**Escolher e justificar a escolha:** escolher a ferramenta e justificar sua escolha, elucidando o motivo dela ser mais adequada para o projeto em questão.<br>

## Análise das Ferramentas
De acordo com o objetivo proposto, foram pesquisadas ferramentas para realizar testes automatizados, de forma a avaliar sua viabilidade à ser aplicada no contexto do projeto, desenvolvido utilizando o framework Django. Dentre elas, já com as respectivas análises, podemos citar:

1. **Selenium WebDriver** - O Selenium é uma ferramenta para automatização de teste de interface, tendo o apoio de alguns dos maiores fornecedores de navegadores, fazendo com que essa ferramenta seja uma parte nativa de navegadores. Ela suporta várias linguagens inclusive a linguagem python,  utilizada no projeto. Com ela é possível criar:
Conjuntos de automação de regressão baseados em navegador e testes;
Escalar e distribuir scripts em vários ambientes;
Crie scripts rápidos de reprodução de erros;
Criar scripts para auxiliar em testes exploratórios auxiliados por automação.


2. **Cucumber** - Ferramenta que torna possível especificar o comportamento esperado do software durante a codificação e posteriormente usar esses cenários de testes para averiguar o comportamento obtido. As informações acerca da integração da ferramenta ao framework utilizado no contexto ilustram que é necessário rodar um interpretador Python dentro de um processo Ruby, o que pode ser prejudicial às conclusões propostas no trabalho.

3. **BadBoy** - Ferramenta de automação de testes funcionais e performance para aplicações WEB. A ferramenta roda na plataforma Windows, logo, não adere aos requisitos do projeto.

4. **Lettuce** - Ferramenta baseada no Cucumber que permite a escritura de estórias utilizando linguagem mais próxima da área de negócios do que da área técnica. Segundo alguns desenvolvedores, essa ferramenta pode apresentar algumas inconsistências em casos específicos.

5. **Behave** - O Behave é uma biblioteca/ferramenta Python que permite a escrita de specs em linguagem humana, e a execução dos cenários através de asserts em "linguagem de programação".  A ferramenta é baseada no Behavior Driven Development (BDD) assim os cenários podem ser escritos por extenso, como se fossem textos. Exemplo:
```feature
Feature: Logged in page
    Scenario: Access index page
        Given an authenticated user
        When I access the home page
        Then I see my username printed
```
## Escolha da ferramenta

Após a execução do processo, a ferramenta escolhida foi:

* **Selenium WebDriver**

O Selenium foi a ferramenta escolhida pois:
* Tem suporte por vários browsers (Opera, Safari, Chrome, IE 6, 7, 8 e Mozilla Firefox);

* Dá suporte para várias linguagens de programação (Python, Pearl, Ruby, PHP, C# e Java);

* É software livre;

* Possui uma comunidade de desenvolvedores muito dinâmica e ativa que é apoiada pelo Google.

Esse último fator foi essencial para a escolha da ferramenta, pois se uma ferramenta é apoiada por uma grande empresa, como o Google, ela normalmente tem prosperidade no mercado. Logo, encontram-se facilmente também referências, guias práticos, estudos de caso usando esta ferramenta.
Além das justificativas elucidadas acima, outro motivo para a escolha do Selenium WebDriver foi o fato da ferramenta gerar parte dos testes de forma automatizada, com a utilização da **Selenium IDE**. Tal recurso ajuda bastante o time de desenvolvimento, pois agiliza a execução dos testes de aceitação automatizados. Isso implica em uma vantagem considerável em questão de tempo e consequentemente, na diminuição do custo. 
Tal ponto foi alvo de discussão na <i>Malaysian Conference in Software Engineering (MySEC), 2011 5th</i> pelos autores Rosnisa Abdull Razak e Fairul Rizal Fahrurazi, engenheiros envolvidos com a qualidade e confiabilidade de produto. 

## Referências

http://convergecom.com.br/tiinside/services/14/10/2016/5-ferramentas-de-automacao-de-testes-para-projetos-digitais/

http://www.qualister.com.br/blog/automacao-de-testes-com-badboy-parte-1-introducao

https://django-selenium.readthedocs.io/en/latest/

https://lincolnloop.com/blog/introduction-django-selenium-testing/

https://www.reddit.com/r/django/comments/1kfdie/bdd_with_django_behave_or_lettuce/

https://pythonhosted.org/behave/comparison.html

http://klauslaube.com.br/2016/02/03/bdd-com-django-e-behave.html

http://ieeexplore.ieee.org/abstract/document/6140672/

https://books.google.com.br/books?hl=en&lr=&id=ORqxAgAAQBAJ&oi=fnd&pg=PT11&dq=selenium+webdriver&ots=wsSbtGr7u5&sig=b58laZJZf3qybHNNGPq7F8XtmzE#v=onepage&q=selenium%20webdriver&f=false

AVASARALA, Satya. Selenium WebDriver Practical Guide. 2014.
