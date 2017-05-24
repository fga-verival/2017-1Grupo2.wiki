# Processo de escolha das ferramentas
Abaixo temos o processo definido pelo grupo para a escolha das ferramentas.

![Processo para escolha das ferramentas](images/processo_ferramentas_verival.png)

As atividades do processo consistem basicamente em: <br>
**Pesquisar Ferramentas:** consiste em pesquisar ferramentas para testes de aceitação utilizadas no python web (django python) por sua comunidade.<br>
**Listar Ferramentas:** identificar as ferramentas encontradas na pesquisa.<br>
**Analisar Ferramentas:** fazer uma análise sobre as principais ferramentas.<br>
**Testar Ferramentas:** testar as melhores ferramentas analisadas. <br>
**Escolher e justificar a escolha:** escolher a ferramenta e justificar sua escolha, elucidando o motivo dela ser mais adequada para o projeto em questão.<br>

## Análise das Ferramentas
De acordo com o objetivo proposto, foram pesquisadas ferramentas para realizar testes automatizados, de forma a avaliar sua viabilidade à ser aplicada no contexto do projeto, desenvolvido utilizando o framework Django. Dentre elas, já com as respectivas análises, podemos citar:

1. **Selenium Web Driver** - O Selenium é uma ferramenta para automatização de teste de interface, tendo o apoio de alguns dos maiores fornecedores de navegadores, fazendo com que essa ferramenta seja uma parte nativa de navegadores. Ela suporta várias linguagens inclusive a linguagem python,  utilizada no projeto. Com ela é possível criar:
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
O Selenium foi a ferramenta escolhida por além de ter suporte por vários browser, (Opera, Safari, Chrome, IE 6, 7, 8 e Mozilla Firefox), suportar várias linguagens de programação (Python, Pearl, Ruby, PHP, C# e Java), podendo ser escrito em uma linguagem e ser transportada para outra linguagem sem fazer alterações no script, ser software livre, ele também tem uma comunidade de desenvolvedores muito dinâmica que é apoiada pelo Google. Esse último fator foi essencial para a escolha da ferramenta, pois quando uma ferramenta é apoiada por uma grande empresa como o Google, ela tem uma maior prosperidade no mercado. Além das justificativas alucidadas acima o principal motiva para a escolha do Selenium foi a fato da ferramenta gerar parte dos testes de forma automatizada e o mais importantes, com qualidade consideravel. Isso ajuda bastante o time de desenvolvimento pois os testes "repetitivos" e cansativos de serem feitos não são mais um problema para o equipe que agora pode dedicar um tempo maior para o desenvolvimento de funcionalidades, e/ou outros tipos de testes. Isso implica em uma vantagem considerável contra o tempo, que é o maior obstáculo para a emtrega completa do produto ao final do semestre.


## Referências

http://convergecom.com.br/tiinside/services/14/10/2016/5-ferramentas-de-automacao-de-testes-para-projetos-digitais/

http://www.qualister.com.br/blog/automacao-de-testes-com-badboy-parte-1-introducao

https://django-selenium.readthedocs.io/en/latest/

https://lincolnloop.com/blog/introduction-django-selenium-testing/

https://www.reddit.com/r/django/comments/1kfdie/bdd_with_django_behave_or_lettuce/

https://pythonhosted.org/behave/comparison.html

http://klauslaube.com.br/2016/02/03/bdd-com-django-e-behave.html
