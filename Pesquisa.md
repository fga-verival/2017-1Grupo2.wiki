## Sumário

[1. Introdução](#1-tema)  
[2. Metodologia](#2-metodologia)   
[3. Questões de pesquisa](#3-quest%C3%B5es-de-pesquisa)   
[4. Proposta de solução](#5-proposta-de-solu%C3%A7%C3%A3o)   
[5. Artefatos](#6-artefatos)   
[6. Geração dos artefatos](#7-gera%C3%A7%C3%A3o-dos-artefatos)   
[7. Referencial teórico](#7-referencial-te%C3%B3rico)   
[8. Referências](#8-referências)    

--------

## 1. Introdução

### 1.1 Tema

**Pesquisa-ação da validação da confiabilidade dos resultados de uma ferramenta de automatização de testes de aceitação através de revisões técnicas formais.**
<p align="justify"> A partir do uso de ferramentas que geram testes de aceitação de forma automatizada, na disciplina de GPP, o nosso grupo vem com a proposta de validar a confiabilidade desses testes. 

### 1.2. Contexto
	
<p align="justify">O projeto em questão trata-se de um trabalho desenvolvido na disciplina de GPP/MDS em que há um desenvolvimento de uma plataforma de jogos. Atualmente a Universidade de Brasília (UnB) oferece aos seus alunos diversas disciplinas em diferentes áreas que são integradas umas com as outras com o fim de desenvolver um jogo digital completo. Nessas disciplinas, alunos de design que cursam a disciplina de Design de Jogos, são encarregados por desenvolver a parte artística visual do jogo, como o desenho de telas e personagens. Os alunos de programação que cursam a disciplina Tópicos especiais em jogos digitais, desenvolvem toda a lógica para o funcionamento dos jogos. Os alunos da disciplina Música para jogos, são responsáveis por todos os efeitos sonoros dos jogos. Desta forma, sentiu-se a necessidade de se criar um portfólio para os jogos criados pelos alunos dessas disciplinas, dando origem a plataforma de jogos. Essa plataforma está sendo desenvolvimeda nas disciplinas de GPP e MDS, e entre os vários pré-requisitos que o projeto deve atender ao longo do desenvolvimento um deles é a realização dos testes de aceitação, nos quais além de terem que atigir uma determinada cobertura os testes devem realmente testar a aplicação.


### 1.3 Problema

<p align="justify"> A problemática levantada é saber sobre a confiabilidade dos resultados de determinada ferramenta de automatização de testes de aceitação, bem como, a possibilidade da utilização de revisões técnicas formais para aumentar a irrefutabilidade da ferramenta.

## 2. Metodologia

<p align="justify"> A metodologia definida para a pesquisa será a pesquisa-ação. De acordo com as características do projeto e interação entre a equipe de Verificação e Validação com o grupo pesquisado, esta metodologia fornece uma forma mais adequada de coleta e dados para o trabalho.

<p align="justify"> “A pesquisa-ação é um tipo de pesquisa social com base empírica que é concebida e realizada em estreita associação com uma ação ou com a resolução de um problema coletivo e no qual os pesquisadores e os participantes representativos da situação ou do problema estão envolvidos de modo cooperativo ou participativo.” (Thiollent, 1986).

<p align="justify"> A pesquisa-ação se diferencia da pesquisa participante principalmente no que se refere forma de agir do pesquisador. Para (Marconi, 2016), na observação participante o pesquisador se insere na realidade do grupo pesquisado e vivencia a experiência em questão. Já na pesquisa-ação, além dessa inserção, é feita uma ação planejada de acordo com as propostas da pesquisa (Thiollent, 1986). Logo, além do contato e envolvimento direto dos pesquisadores com o grupos pesquisado, deve haver um desempenho de atividades explícitas que influenciam no meio da pesquisa.

<p align="justify"> Um dos benefícios diretos da pesquisa-ação em relação a pesquisa convencional é no tipo de dados obtidos. Em uma pesquisa convencional, o pesquisado é apenas um executor das ações pre-determinadas e seus dados são obtidos de forma estática com questionários ou entrevistas. Já na pesquisa-ação, é possível obter dados de comportamentos e decisões de maneira dinâmica. Esses dados não são só em relação aos fatos que ocorreram, mas também em relação ao processo de tomada de decisão ou conflitos envolvidos (Thiollent, 1986).

### 2.1. Justificativa da Metodologia

<p align="justify">A pesquisa ação tem uma forte vertente na área social. Tendo em vista a área da educação, ela pode promover o desenvolvimento de conhecimento por parte dos pesquisados e também seu uso de uma forma mais efetiva (Thiollent, 1986). 
<p align="justify">Essa metodologia permite, não só a observação de um grupo específico em um contexto de pesquisa, mas permite conceber uma pesquisa com uma finalidade prática. Ou seja, pretende-se fazer a pesquisa e executar uma determinada ação, sendo seu resultado tão importante quanto a pesquisa em si. O grupo de Verificação e Validação (Ver&Val) tem o objetivo específico de pesquisa. Já o grupo de Gestão de Portfólios e Projetos (GPP), que também tem integrantes de Ver&Val, atua como orientador do grupo de Métodos de Desenvolvimento de Software (MDS) com o objetivo do desenvolvimento efetivo das técnicas propostas. Dessa forma, a pesquisa ação é uma escolha adequada para se usar.
<p align="justify">Alguns tópicos relativos a pesquisa ação que justificaram sua escolha (Thiollent, 1986):

* **Há uma ampla e explícita integração entre pesquisadores e pesquisados:** Isso se dá pelo envolvimento dos membros da equipe de Ver&Val serem orientadores  de MDS na disciplina GPP;
* **Objetivo de pesquisa:** Proposto pela equipe de Ver&Val;
* **Objetivo específico de resolução do problema:** O resultado dos testes de aceitação que a equipe de MDS e GPP vai gerar é importante no domínio do problema;
* **Há durante a pesquisa um acompanhamento dos atores:** O grupo de pesquisa tem uma influência direta nas ações tomadas pelos pesquisados.
* **A pesquisa não se limita a uma forma de ação:** O objetivo além da pesquisa é aumentar o conhecimento sobre determinado tema, no caso, testes de aceitação e seus resultados;

<p align="justify">Levando em conta a forma como estão relacionados pesquisadores (Ver&Val), orientadores (GPP) e pesquisados (MDS), entende-se que uma boa abordagem de pesquisa seja a pesquisa ação. Esse envolvimento das partes pode possibilitar melhores resultados para os objetivos das partes envolvidas.

### 2.2 Objetivos

#### 2.2.1 Objetivo geral
<p align="justify"> O objetivo geral da pesquisa é atestar se determinada ferramenta de automatização de testes de aceitação consegue gerar resultados significativos para validar se determinada funcionalidade do sistema está de acordo com o desejado, ou seja, se o testes gerados automaticamente realmente testam a funcionalidade.

<p align="justify"> Para atingir este objetivo será utilizado como parâmetro de comparação a técnica de revisões formais, na qual, analisaremos os resultados gerados tanto pela ferramenta quanto pela técnica de revisão. A partir dessas responderemos a seguintes questões levantadas no tópico seguinte para analisarmos o resultado gerado pela ferramenta e o resultado gerado pela técnica de revisão.

#### 2.2.2 Objetivo específicos
<p align="justify">Levantar possíveis ferramentas de teste de aceitação para a pesquisa
Levantar parâmetros para comparar as ferramentas de **teste de aceitação**
Averiguar a mais indica para a aplicação selecionada, no caso a plataforma de jogos
Definir a atuação das revisões técnicas formais na validação dos resultados da ferramenta
Escolher os mecanismos de revisões técnicas formais
Aplicação das revisões técnicas formais no resultado gerado pela ferramenta
Verificar se o mecanismos (checklist) escolhidos se adequaram para a validação dos resultados da ferramenta.

### 2.3. Papéis

<p align="justify">Em nossa pesquisa-ação utilizaremos dos recursos de 3 papéis. Sendo esses:

* **Testador**: Tem como objetivo fazer os testes de aceitação na ferramenta determinada pelos pesquisadores.

* **Pesquisador**: Tem como objetivos definir as ferramentas que serão utilizadas para a obtenção dos dados e para avaliação dos mesmos. Assim como, coletar os dados aplicando as revisões técnicas formais e analisado os mesmos para confirmar se os objetivos da pesquisa-ação foram alcançados.

* **Orientador**: Tem como objetivo auxiliar a equipe de pesquisadores no processo de pesquisa-ação.

<p align="justify">Os papéis de pesquisador e testador serão executados pelos membros da equipe de alunos da disciplina de Verificação e Validação de Software. A equipe de testadores será constituída também dos membros da disciplina de Metodologias de Desenvolvimento de Software. Enquanto, o papel de orientador será executado pelo professor e monitor da disciplina.

## 3. Questões de pesquisa

1. **É possível garantir que uma funcionalidade está validada com o resultado de uma ferramenta de teste de aceitação automatizado?**

2. A aplicação de revisões técnicas formais sobre o escopo do resultado da execução de testes de aceitação automatizados garantem a confiabilidade da ferramenta? 

3. As revisões técnicas formais conseguem aferir sobre o resultado de uma ferramenta de teste de aceitação automatizado?

A Validação de uma ferramenta de automatização de testes de aceitação gera resultados "significativos" para o que se é esperado utilizando mecanismos de revisões de técnicas formais.

## 4. Proposta de solução

<p align="justify"> A fim de conseguir discorrer sobre o problema para chegar a resposta às questões elencadas, um possível caminho seria reunir dados de sistemas que utilizaram ferramentas automatizadas nos testes de aceitação. E a partir desses dados, aplicar alguma técnica para comprovar a efetividade da ferramenta. Entretanto, isso não abrangeria o outro aspecto do problema levantado, que é a utilização de revisões técnicas formais. 

<p align="justify"> Assim, a proposta de solução corrente é adentrar em um processo de desenvolvimento incremental de software que utilizará os testes de aceitação periodicamente. Tal fato, contribui para que as RTF sejam aplicadas em um contexto menor, o que proporciona uma análise mais resumida sobre o efeito da ferramenta. 

<p align="justify"> Para conseguir ter uma proximidade em um processo de desenvolvimento foi escolhido a aplicação Plataforma de Jogos UnB como objeto da pesquisa, que está sendo desenvolvida na integração das disciplinas da Universidade de Brasília de Métodos de Desenvolvimento de Software e de Gestão de Portfólios e Projetos. A equipe se encontra disposta a colaborar com a presente pesquisa, pois é de valor para eles o objetivo proposto.
  
<p align="justify"> Então, o caminho de investigação para a pesquisa decorrerá da seguinte maneira:

1. A equipe de desenvolvimento de software construirá a funcionalidade.

2. A mesma equipe produzirá os testes de aceitação em uma ferramenta. Contudo, isso não restringe a possibilidade da equipe da pesquisa, a evolução desses testes para melhor utilização da ferramenta.

3. A equipe da presente pesquisa realizará a revisão técnica formal sobre a funcionalidade observando os resultados produzidos pela ferramenta. Nessa etapa serão produzidos os artefatos descritos no tópico seguinte.

4. Os passos de 1 à 3 serão realizados por algumas iterações para que seja possível coletar mais informações.

5. Por fim, será elaborado um relatório com a execução e a conclusão a respeito dos questionamentos levantados.


## 5. Artefatos

Foi dividido os artefatos que serão gerados em duas realidades diferentes. A primeira, abrange ferramentas, onde para fazer toda a verificação e validação de testes de aceitação de um software, será utilizado uma ferramenta que possa de certa forma “navegar" entre o sistema, garantindo ou não objetivos baseados em regras e/ou requisitos associados à uma ação do usuário. A segunda, abrange a fase das revisões técnicas formais, onde se irá avaliar, inspecionar e obter uma afirmação se os resultados da ferramenta é correto ou não.


### 5.1. Artefatos da Ferramenta

<p align="justify"> As ferramentas partem do princípio que deverão existir reações satisfatórias para determinadas ações no comportamento do software, como por exemplo, o sucesso em um redirecionamento a partir de um botão clicado, a validação de um formulário, se o pagamento de um produto foi confirmado, se o produto foi adicionado ao carrinho corretamente, etc. Com isso, existe etapas para que um usuário percorra para atingir aquele objetivo. As ferramentas foram construídas em volta desse cenário, onde o artefato gerado envolve:

* **Objetivo**
	* Os passos;
	* As entradas;
	* As saídas;
	* Os resultados em métricas numéricas dos cenários obtidos com sucesso ou não;
	* Dependendo da ferramenta, o tempo que levou para obtenção ou não do resultado.

<p align="justify"> Sendo assim, vários cenários podem ser criados, e consequentemente resultados gerados. Esses resultados que se tornam o artefato produzido pela ferramenta, que friamente podem ser resumidos aos seguintes dados:

* Quantos cenários foram e não foram passados com êxito.
* Quais etapas foram não foram passadas com êxito.
* Tempo de resposta do sistema.
* Organização separado por cenário de forma facilmente lida.

### 5.2. Artefatos da Revisão Técnica Formal

<p align="justify"> A revisão técnica, neste caso, tem um objetivo claro de analisar o artefato gerado pela ferramenta. Acredita-se que podem existir uma grande quantidade de casos e possíveis caminhos em cada cenário analisado. Sendo assim, foi definido dois artefatos para a execução da revisão. A primeira, é uma checklist categorizada, e a segunda, um relatório.

#### 5.2.1. Checklist Categorizada

<p align="justify"> A checklist categorizada listará de forma completa os objetivos, possíveis acertos, possíveis erros e casos de fluxos de exceções que podem não ser agregados por uma ferramenta. Ela será categorizada de uma forma que abrange cada feature ou cenário a ser analisado de forma individual, pois cada um tem seu fluxo diferente. Ou seja, será formado uma grande checklist, que será um conjunto de checklists objetivas e claras para que podemos sentir confortável em concluir a nossa análise.

<p align="justify"> Um exemplo disso, é ao analisar a feature de login do usuário em uma rede social, ou analisar uma mudança de perfil de imagem de um usuário. Ambos esses casos têm fluxos completamente diferentes, onde o primeiro caso, tem até a dependência de uma API externa, mas o resultado esperado pelo usuário é bem claro e pode ser afetado diretamente. Com isso, a checklist categorizada tem o claro objetivo de documentar cada cenário, e listar seus itens de inspeção de forma separada.

<p align="justify"> Caso haja necessidade de abranger pontos que podem ser comuns em diversos cenários ou features, terá uma parte da checklist com sua titulação devida que terá esses itens descritos. Esses itens, mesmo que universais, serão analisadas diversas vezes de acordo com cada item, pois os resultados podem ser diferentes, mesmo que inputs e outputs sejam parecidos ou até iguais.


#### 5.2.2. Relatório

<p align="justify"> Com a escolha bem definida da ferramenta, e com uma checklist bem definida acerca de todos os fluxos e pontos abordados por cada cenário, a revisão será efetuada separadamente. Para finalizar, todos os resultados gerados serão abordados em um relatório geral. Esse artefato é importante para mostrar as métricas colhidas, e se os objetivos da checklist foram alcançados, além de comparações e afirmações.

<p align="justify"> Como a checklist foi categorizada, o relatório mostrará os resultados separados por cenário. E então, ao final da análise de todo seu contexto, terá os resultados e um relatório de forma completa e geral, colocando na balança todas as comparações efetuadas de acordo com a ferramenta, e a revisão da checklist. No final do relatório, será dado uma conclusão final acerca de todo o projeto e se os testes cobertos pela ferramenta realmente cobriram os objetivos cuidadosamente elaborados pela checklist.

## 6. Geração dos artefatos

<p align="justify"> Como resultado de todo o trabalho elucidado acima, a pesquisa tem como proposta entregar os artefatos listados anteriormente, checklist e relatório. Cada artefato será confeccionado seguindo o seu respectivo processo.

### 6.1. Processo do Checklist

<p align="justify"> O checklist é criado individualmente para cada cenário, considerando que uma feature possui vários cenários (fluxo principal, fluxos alternativos e fluxos de exceção). Cada cenário é escrito com o objetivo de descrever um passo a passo de uma das etapas da funcionalidade em questão, assim a checklist de um cenário deve ser elaborada de forma que seja correspondente à esses objetivos. 

Exemplo: 

**Feature - login de usuário**

**Cenário 01**
* Fluxo principal (usuário consegue fazer login)

     * FP01 - Usuário encontrou a página de login?

     * FP02 - Usuário teve facilidade para preencher os campos de login?

     * FP03 - Ao clicar no botão de realizar login os dados foram validados?

     * FP04 - Já com os dados validados e aprovados, o usuário conseguiu fazer o login?

**Cenário 02**
* Fluxo de exceção (campos inválidos)

    * FP03 - Ao clicar no botão de realizar login os dados foram validados?

    * FA01 - Com os dados inválidos, o usuário recebe um feedback a respeito da validação?

    * O feedback é útil?

    * O usuário consegue realizar o login depois do feedback?

<p align="justify"> Como podemos ver o exemplo acima é um checklist voltado completamente para o usuário em relação a feature, ou seja, se o passo a passo de cada cenário atende as expectativas do usuário de forma tal que ele consiga alcançar o seu objetivo final (no exemplo acima o objetivo é realizar o login).

### 6.2. Processo do Relatório

<p align="justify"> O relatório é o artefato final sobre a feature que contém os objetivos que devem ser atingidos, quais foram atingidos, como foram atingidos, as métricas relacionadas com cada um dos objetivos.

<p align="justify"> Para a confecção do relatório é necessário que a feature tenha sua checklist definida, que a checklist tenha sido usada (preenchida) e que as métricas relacionadas àquela feature já tenham sido coletadas. 
Seguindo a proposta citada acima, o relatório esperado deve seguir o template abaixo:

**Template - Um relatório para cada Feature**

1. Descrição da feature e cenários

2. Descrição dos objetivos

   * Objetivos para cada cenário

3. Como os objetivos vão ser alcançados

   * Para cada cenário

4. Quais objetivos foram alcançados (justificativa para cada)

   * Para cada cenário

5. Métricas

   * Como as métricas influenciaram em cada objetivo

6. Considerações finais

   * Conclusão
   * Comparações e afirmações



## 7. Referencial teórico

<p align="justify"> A forma convencional em que são desenvolvidos os softwares, em sua grande maioria, resume-se em estudar o problema, pensar em sua solução e posteriormente implementá-la (BERNARDO; KON, 2008). Com o passar dos anos e surgimento de novas metodologias de desenvolvimento notou-se um avanço na forma de desenvolver os softwares (na metodologia ágil com o uso cada vez mais frequente de vários tipos de testes), bem como garantir a qualidade deste sistema - com a presença do cliente, programadores, gerentes e equipe de homologação (BERNARDO; KON, 2008).

<p align="justify"> O teste de aceitação, segundo (FILHO; DA SILVA, 2010), envolvem a escrita de testes a partir das indagações realizadas aos interessados no negócio. Tais testes são escritos em uma linguagem comum (Português, Inglês, Espanhol, etc) que seja dominada pela equipe, podendo ser facilmente interpretados sem a necessidade de conhecimentos avançados, especificamente sobre como testar (FILHO; DA SILVA, 2010).

<p align="justify"> Pode-se então afirmar que testes de aceitação são uma confirmação de que os requisitos foram aceitos de acordo com as expectativas e necessidades do cliente (MEYERS, 1979). Atualmente é possível encontrar uma abordagem sistemática dos testes de aceitação (HSIA, 1997). E as definições e especificações de testes são encontradas na ISO/IEC/IEEE 29119.

<p align="justify"> Uma alternativa para a realização de testes de aceitação é realizá-los de forma automatizada. Isso porque testes automatizados aumentam a qualidade e permitem melhor uso dos recursos principalmente quando os testes são para um produto padronizado, quando não tem muitas características únicas (TAIPALE, 2011). Taipale destaca que os testes automatizados aumentam a qualidade, velocidade e reuso. Apesar de também ter seus pontos negativos como novos custos, o tipo do produto pode influenciar na aplicabilidade do teste, a automação não elimina todos os custos com pessoal e é preciso implementar uma cultura de testes automatizados nos funcionários.

<p align="justify"> Além disso, uma área da Engenharia de Software, também conhecida como Verificação e Validação, preocupa-se em revisar processos e artefatos inerentes ao desenvolvimento de software (PRESSMAN, 2010). Uma das técnicas, conhecida como Revisão Técnica Formal (RTF) é uma atividade de garantia de qualidade de software realizada por engenheiros de software e outros profissionais. Seu objetivo limita-se a perceber erros de implementação de software, verificar se o software satisfaz seus requisitos, garantir a padronização, desenvolvimento uniforme e tornar projetos mais administráveis (PRESSMAN, 2010).

## 8. Referências 

BERNARDO, Paulo C; KON, Fabio. A Importância dos Testes Automatizados. Engenharia de Software Magazine, volume 1, p54-57. 2008. Disponível em:  [ime](https://www.ime.usp.br/~kon/papers/EngSoftMagazine-IntroducaoTestes.pdf). Acesso em: 16 de abril de 2017.

PRESSMAN, Roger S. Engenharia de Software, 6ª ed. Editora MCGrawHill: Porto Alegre, 2010.

FILHO, José I. Ferreira; DA SILVA, Olissea Artiaga. Desenvolvimento Orientado a Testes de Aceitação. Pontifícia Universidade Católica de Goiás: Goiânia, 2010. Disponível em: [cpgls](http://www.cpgls.pucgoias.edu.br/7mostra/Artigos/AGRARIAS%20EXATAS%20E%20DA%20TERRA/Desenvolvimento%20Orientado%20a%20Testes%20de%20Aceita%C3%A7%C3%A3o.pdf). Acesso em: 16 de Abril de 2017.

THIOLLENT, Michel. Metodologia da pesquisa-ação. Coleção “Temas básicos de …”. Editora Cortez. 2ª Edição (1986).

MARCONI, Marina de .A; LAKATOS, Eva M. Fundamentos de metodologia científica. Editora Atlas. 7ª Edição (2016).  