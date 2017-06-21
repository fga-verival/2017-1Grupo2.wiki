## Sumário

[1. Descrição do Contexto](#1-descrição-do-contexto) 

[2. Testes de Aceitação automatizados](#3-testes-de-aceitação-automatizados) 

[3. Checklist](#4-checklist) 

[4. Planejamentos Futuros](#5-planejamentos-futuros) 

## 1. Descrição do Contexto

A pesquisa-ação será aplicada no contexto das disciplinas de GPP e MDS, onde alunos do campus de Engenharias da UnB do curso de Engenharia de Software formam um grupo para produzir um software.

A aplicação em questão se trata da [Games UnB](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB) aplicação web que conterá todos os jogos já desenvolvidos por alunos da Universidade de Brasília. 

O Software é dividido em 2 partes, **Django** como backend e **React** como frontend. Para o contexto da disciplina os testes de aceitação serão implementados apenas em uma das camadas, sendo esta o backend.

## 2. Testes de Aceitação automatizados

A implementação dos testes de aceitação foram feitos usando a ferramenta escolhida, e podem ser encontradas [Repositório do grupo](https://github.com/fga-verival/2017-1Grupo2). 

Os testes de aceitação foram feitos de acordo com a descrição e definição dos testes de aceitação manual feitos pela própria equipe de desenvolvimento do projeto. Estes testes podem ser encontrados na [Wiki](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/wiki/Relat%C3%B3rio-de-Testes) do projeto original.

## 3. Checklist
* [ ] O código gerado pela ferramenta condiz com os passos determinados na interface da mesma.
* [ ] O código gerado pela ferramenta realmente testa a funcionalidade, ou seja, o retorno do teste feito pela ferramenta e o mesmo do esperado.
* [ ] O código gerado pela ferramenta e de boa leitura, ou seja, o programador consegue entender o que foi gerado.
* [ ] O sistema de software é capaz de se adaptar ao ambiente de hardware?
* [ ] O sistema de software é capaz de se adaptar ao ambiente de software?
* [ ] O sistema de software é capaz de se adaptar ao ambiente operacional?
* [ ] As funções de teste implementadas são completas?

## 4. Planejamentos Futuros

De acordo com as métricas definidas, checklist definido e dados coletados do projeto, após o ponto de controle a equipe vai focar em finalizar a coleta de informações do projeto, e também interpretar todas essas informações para garantir que a pesquisa-ação alcance seu objetivo.

### 4.1. Análise dos testes de aceitação

Após todos os testes de aceitação serem feitos com a utilização da ferramenta **Selenium** foi executado análise desses artefatos com a utilização de uma ferramenta de análise estática chamada [flake8](http://flake8.pycqa.org/en/latest/).

A ferramenta indicou no total **256** erros, que podem ser conferidos no seguinte arquivo:

* [issues](data/issues.txt)

A análise e interpretação desses erros vão ser feitas ao longo da execução do trabalho.