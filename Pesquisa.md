## Sumário
[1. Tema](#1---tema)  
[2. Problema](#2---problema)  
[3. Objetivos](#3---objetivos)  
[4. Questões de pesquisa](#4---quest%C3%B5es-de-pesquisa)  
[5. Referencial teórico](#5---referencial-te%C3%B3rico)  
[6. Proposta de solução](#6---proposta-de-solu%C3%A7%C3%A3o)  
[7. Artefatos](#7---artefatos)

## 1 - Tema
```Verificação da efetividade de uma ferramenta de automatização de teste de aceitação através de revisões técnicas formais```

## 2 - Problema

A problemática levantada é saber sobre a efetividade de determinada ferramenta de automatização de testes de aceitação, bem como, a possibilidade da utilização  de revisões técnicas formais para aumentar a irrefutabilidade da ferramenta.

## 3 - Objetivos

O objetivo central da pesquisa é atestar se determinada ferramenta de automatização de testes de aceitação consegue gerar resultados significativos para verificar se determinada funcionalidade do sistema está de acordo com o desejado.
 
Para atingir este objetivo será utilizado como parâmetro de comparação a técnica de revisões formais, na qual, analisaremos os resultados gerados tanto pela ferramenta quanto pela técnica de revisão. A partir dessas responderemos a seguintes questões levantadas no tópico seguinte

--------------------------------------------------------------------------------------------------------------

O objetivo geral da pesquisa é atestar o grau de qualidade na utilização de revisões técnicas formais a fim de garantir a efetividade de uma ferramenta de automatização de testes de aceitação.

Tendo como base esse objetivo, os objetivos específicos podem ser elencados abaixo:

* Aferir se as revisões técnicas são válidas para verificar a efetividade de uma ferramenta de automatização de testes de aceitação

---------------------------------------------------------------------------------------------------------------

## 4 - Questões de pesquisa

1. **É possível garantir que uma funcionalidade está validada com o resultado de uma ferramenta de teste de aceitação automatizado?**

2. A aplicação de revisões técnicas formais sobre o mesmo escopo da execução de testes de aceitação automatizados garante a efetividade da ferramenta?

3. As revisões técnicas formais conseguem aferir sobre o resultado de uma ferramenta de teste de aceitação automatizado?

4. A utilização de ferramentas automatizadas para a execução de testes de aceitação garantem a efetividade de tal tipo de teste?

5. A ferramenta deve utilizar a técnica de revisões como complemento para garantir que a funcionalidade está de acordo com o desejado?

6. Quais são as features e métricas da ferramenta na aplicação de testes de aceitação automatizados?


## 5 - Referencial teórico

A forma convencional em que são desenvolvidos os softwares, em sua grande maioria, resume-se em estudar o problema, pensar em sua solução e posteriormente implementá-la (BERNARDO; KON, 2008). Com o passar dos anos e surgimento de novas metodologias de desenvolvimento notou-se um avanço na forma de desenvolver os softwares (na metodologia ágil com o uso cada vez mais frequente de vários tipos de testes), bem como garantir a qualidade deste sistema - com a presença do cliente, programadores, gerentes e equipe de homologação (BERNARDO; KON, 2008).

 O teste de aceitação, segundo (FILHO; DA SILVA, 2010), envolvem a escrita de testes a partir das indagações realizadas aos interessados no negócio. Tais testes são escritos em uma linguagem comum (Português, Inglês, Espanhol, etc) que seja dominada pela equipe, podendo ser facilmente interpretados sem a necessidade de conhecimentos avançados, especificamente sobre como testar (FILHO; DA SILVA, 2010).

Pode-se então afirmar que testes de aceitação são uma confirmação de que os requisitos foram aceitos de acordo com as expectativas e necessidades do cliente (MEYERS, 1979). Atualmente é possível encontrar uma abordagem sistemática dos testes de aceitação (HSIA, 1997). E as definições e especificações de testes são encontradas na ISO/IEC/IEEE 29119.

Uma alternativa para a realização de testes de aceitação é realizá-los de forma automatizada. Isso porque testes automatizados aumentam a qualidade e permitem melhor uso dos recursos principalmente quando os testes são para um produto padronizado, quando não tem muitas características únicas (TAIPALE, 2011). Taipale destaca que os testes automatizados aumentam a qualidade, velocidade e reuso. Apesar de também ter seus pontos negativos como novos custos, o tipo do produto pode influenciar na aplicabilidade do teste, a automação não elimina todos os custos com pessoal e é preciso implementar uma cultura de testes automatizados nos funcionários.

Além disso, uma área da Engenharia de Software, também conhecida como Verificação e Validação, preocupa-se em revisar processos e artefatos inerentes ao desenvolvimento de software (PRESSMAN, 2010). Uma das técnicas, conhecida como Revisão Técnica Formal (RTF) é uma atividade de garantia de qualidade de software realizada por engenheiros de software e outros profissionais. Seu objetivo limita-se a perceber erros de implementação de software, verificar se o software satisfaz seus requisitos, garantir a padronização, desenvolvimento uniforme e tornar projetos mais administráveis (PRESSMAN, 2010).

## 6 - Proposta de solução

A solução proposta pela equipe é a utilização de formas variadas de efetuar a aceitação da funcionalidade do software de forma a verificar se os resultados gerados por ferramentas automatizadas são realmente efetivos.

## 7 - Artefatos

Foi dividido os artefatos que serão gerados em duas realidades diferentes. A primeira, abrange ferramentas, onde para fazer toda a verificação e validação de testes de aceitação de um software, será utilizado uma ferramenta que possa de certa forma “navegar" entre o sistema, garantindo ou não objetivos baseados em regras e/ou requisitos associados à uma ação do usuário. A segunda, abrange a fase das revisões técnicas formais, onde se irá avaliar, inspecionar e obter uma afirmação se os resultados da ferramenta é correto ou não.


### Artefatos da Ferramenta

As ferramentas partem do princípio que deverão existir reações satisfatórias para determinadas ações no comportamento do software, como por exemplo, o sucesso em um redirecionamento a partir de um botão clicado, a validação de um formulário, se o pagamento de um produto foi confirmado, se o produto foi adicionado ao carrinho corretamente, etc. Com isso, existe etapas para que um usuário percorra para atingir aquele objetivo. As ferramentas foram construídas em volta desse cenário, onde o artefato gerado envolve:

* **Objetivo**
	* Os passos;
	* As entradas;
	* As saídas;
	* Os resultados em métricas numéricas dos cenários obtidos com sucesso ou não;
	* Dependendo da ferramenta, o tempo que levou para obtenção ou não do resultado;

Sendo assim, vários cenários podem ser criados, e consequentemente resultados gerados. Esses resultados que se tornam o artefato produzido pela ferramenta, que friamente podem ser resumidos aos seguintes dados:

* Quantos cenários foram e não foram passados com êxito
* Quais etapas foram não foram passadas com êxito
* Tempo de resposta do sistema
* Organização separado por cenário de forma facilmente lida

### Artefatos da Revisão Técnica Formal

A revisão técnica, neste caso, tem um objetivo claro de analisar o artefato gerado pela ferramenta. Acredita-se que podem existir uma grande quantidade de casos e possíveis caminhos em cada cenário analisado. Sendo assim, foi definido dois artefatos para a execução da revisão. A primeira, é uma checklist categorizada, e a segunda, um relatório.

#### Checklist Categorizada

A checklist categorizada listará de forma completa os objetivos, possíveis acertos, possíveis erros e casos de fluxos de exceções que podem não ser agregados por uma ferramenta. Ela será categorizada de uma forma que abrange cada feature ou cenário a ser analisado de forma individual, pois cada um tem seu fluxo diferente. Ou seja, será formado uma grande checklist, que será um conjunto de checklists objetivas e claras para que podemos sentir confortável em concluir a nossa análise.

Um exemplo disso, é ao analisar a feature de login do usuário em uma rede social, ou analisar uma mudança de perfil de imagem de um usuário. Ambos esses casos têm fluxos completamente diferentes, onde o primeiro caso, tem até a dependência de uma API externa, mas o resultado esperado pelo usuário é bem claro e pode ser afetado diretamente. Com isso, a checklist categorizada tem o claro objetivo de documentar cada cenário, e listar seus itens de inspeção de forma separada.

Caso haja necessidade de abranger pontos que podem ser comuns em diversos cenários ou features, terá uma parte da checklist com sua titulação devida que terá esses itens descritos. Esses itens, mesmo que universais, serão analisadas diversas vezes de acordo com cada item, pois os resultados podem ser diferentes, mesmo que inputs e outputs sejam parecidos ou até iguais.


#### Relatório

Com a escolha bem definida da ferramenta, e com uma checklist bem definida acerca de todos os fluxos e pontos abordados por cada cenário, a revisão será efetuada separadamente. Para finalizar, todos os resultados gerados serão abordados em um relatório geral. Esse artefato é importante para mostrar as métricas colhidas, e se os objetivos da checklist foram alcançados, além de comparações e afirmações.

Como a checklist foi categorizada, o relatório mostrará os resultados separados por cenário. E então, ao final da análise de todo seu contexto, terá os resultados e um relatório de forma completa e geral, colocando na balança todas as comparações efetuadas de acordo com a ferramenta, e a revisão da checklist. No final do relatório, será dado uma conclusão final acerca de todo o projeto e se os testes cobertos pela ferramenta realmente cobriram os objetivos cuidadosamente elaborados pela checklist.

## Referências 

BERNARDO, Paulo C; KON, Fabio. A Importância dos Testes Automatizados. Engenharia de Software Magazine, volume 1, p54-57. 2008. Disponível em:  <https://www.ime.usp.br/~kon/papers/EngSoftMagazine-IntroducaoTestes.pdf>. Acesso em: 16 de abril de 2017.

PRESSMAN, Roger S. Engenharia de Software, 6ª ed. Editora MCGrawHill: Porto Alegre, 2010.

FILHO, José I. Ferreira; DA SILVA, Olissea Artiaga. Desenvolvimento Orientado a Testes de Aceitação. Pontifícia Universidade Católica de Goiás: Goiânia, 2010. Disponível em: <http://www.cpgls.pucgoias.edu.br/7mostra/Artigos/AGRARIAS%20EXATAS%20E%20DA%20TERRA/Desenvolvimento%20Orientado%20a%20Testes%20de%20Aceita%C3%A7%C3%A3o.pdf>. Acesso em: 16 de Abril de 2017.
