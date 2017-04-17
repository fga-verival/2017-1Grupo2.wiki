# Ferramentas

De acordo com o objetivo proposto, foram pesquisadas ferramentas para realizar testes automatizados, de forma a avaliar sua viabilidade à ser aplicada no contexto do projeto, desenvolvido utilizando o framework Django. Dentre elas, já com as respectivas análises, podemos citar:

1. **Selenium Web Driver** - API que permite a automação em testes de aplicativos WEB para os principais navegadores. É possível automatizar utilizando HTML, CSS ou XPATH. É compatível com diversas linguagens de programação como Java, C# e Ruby. Apresenta vasta  documentação e disponibilidade de informação gerada pela comunidade para integração com Django.

2. **Cucumber** - Ferramenta que torna possível especificar o comportamento esperado do software durante a codificação e posteriormente usar esses cenários de testes para averiguar o comportamento obtido. As informações acerca da integração da ferramenta ao framework utilizado no contexto ilustram que é necessário rodar um interpretador Python dentro de um processo Ruby, o que pode ser prejudicial às conclusões propostas no trabalho.

3. **BadBoy** - Ferramenta de automação de testes funcionais e performance para aplicações WEB. A ferramenta roda na plataforma Windows, logo, não adere aos requisitos do projeto.

4. **Lettuce** - Ferramenta baseada no Cucumber que permite a escritura de estórias utilizando linguagem mais próxima da área de negócios do que da área técnica. Segundo alguns desenvolvedores, essa ferramenta pode apresentar algumas inconsistências em casos específicos.

5. **Behave** - Biblioteca Python que permite a escrita de specs em linguagem humana, e a execução dos cenários através de asserts em "linguagem de programação". Agnóstico de framework, é um engine promissor, fácil de usar, e que possui uma boa comunidade dando suporte.

Uma revisão pode ser definida como sendo uma leitura crítica do artefato e da documentação complementar, podendo anotar os defeitos encontrados, as omissões, as dúvidas e dificuldades de compreensão e as possibilidades de melhoria.

> Têm-se duas técnicas de revisões em Software, review-then-commit (RTC) e commit-then-review (CTR).  A primeira, tem a característica de sempre revisar as modificações antes de alterar o produto final, já a segunda, aplica o processo contrário.
    


REFERÊNCIAS
AUTOR. TITULO. LOCAL. ANO. Disponível em:  [convergecom](http://convergecom.com.br/tiinside/services/14/10/2016/5-ferramentas-de-automacao-de-testes-para-projetos-digitais/). Acesso em: 16 de abril de 2017. 

http://www.qualister.com.br/blog/automacao-de-testes-com-badboy-parte-1-introducao

https://django-selenium.readthedocs.io/en/latest/

https://lincolnloop.com/blog/introduction-django-selenium-testing/

https://www.reddit.com/r/django/comments/1kfdie/bdd_with_django_behave_or_lettuce/

https://pythonhosted.org/behave/comparison.html

http://klauslaube.com.br/2016/02/03/bdd-com-django-e-behave.html
