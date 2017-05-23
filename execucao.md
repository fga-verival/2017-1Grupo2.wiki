## Execução

### Sumário

[1. Descrição do Contexto](#1-descrição-do-contexto) 

[2. Ferramenta escolhida](#2-ferramenta-escolhida) 

[3. Testes de Aceitação automatizados](#3-testes-de-aceitação-automatizados) 

[4. Checklist](#4-checklist) 

[5. Planejamentos Futuros](#5-planejamentos-futuros) 

### 1. Descrição do Contexto

A pesquisa-ação seŕa aplicada no contexto das disciplinas de GPP e MDS, onde alunos do campus de Engenharias da UnB do curso de Engenharia de Software formam um grupo para produzir um software.

A aplicação em questão se trata da [Games UnB](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB) aplicação web que irá conter todos os jogos já desenvolvidos por alunos da Universidade de Brasília. 

O Software é difividido em 2 partes, **Django** como backend e **React** como frontedn. Para o contexto da disciplina os testes de aceitação serão implementados apenas em uma das camadas.

### 2. Ferramenta escolhida

### 3. Testes de Aceitação automatizados

A implementação dos testes de aceitação foram feitos usando a ferramenta escolhida, e podem ser encontradas [Respositório do grupo](https://github.com/fga-verival/2017-1Grupo2). 

Os testes de aceitação foram feitos de acordo com a descrição e definição dos testes de aceitação manual feitos pela própria equipe de desenvolvimento do projeto. Estes testes podem ser encontrados na [Wiki](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/wiki/Relat%C3%B3rio-de-Testes) do projeto original.

### 4. Checklist

### 5. Planejamentos Futuros

De acordo com as métricas definidas, checklist definido e dados coletados do projeto, após o ponto de controle a equipe vai focar em finalizar a coleta de informações do projeto, e também interpretar todas essas infromações para garantir que a pesquia-ação alcance seu objetivo.

#### 5.1. Análise dos testes de aceitação

Após todos os testes de aceitação serem feitos com a utilização da ferramenta **selenium** foi executado análise desses artefatos com a utilização de uma ferramenta de análise estática chamada [flake8](http://flake8.pycqa.org/en/latest/).

A ferramenta indicou vários erros, que podem ser conferidos no seguinte arquivo:

* [issues](data/issues.txt)

A análise desses erros e interpretação dessas informações vão ser feitas ao longo da execução do trabalho.
