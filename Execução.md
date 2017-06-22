## Sumário

[1. Introdução ](#1-introdução)

[2. Descrição do Contexto](#2-descrição-do-contexto)

[3. Testes de Aceitação automatizados](#3-testes-de-aceitação-automatizados)

[4. Checklist](#4-checklist)

[5. Planejamentos Futuros](#5-planejamentos-futuros)

## 1. Introdução

Este artefato é referente ao primeiro contato do grupo com o contexto do projeto, pesquisa-ação e elaboração de testes com a ferramenta *Selenium IDE*.

Aqui está documentado todas as atividades e artefatos elaborados para o primeiro ponto de controle.

## 2. Descrição do Contexto

A pesquisa-ação será aplicada no contexto das disciplinas de GPP e MDS, onde alunos do campus de Engenharias da UnB do curso de Engenharia de Software formam um grupo para produzir um software.

A aplicação em questão se trata da [Games UnB](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB) aplicação web que conterá todos os jogos já desenvolvidos por alunos da Universidade de Brasília.

O Software é dividido em 2 partes, **Django** como backend e **React** como frontend. Para o contexto da disciplina os testes de aceitação serão implementados apenas em uma das camadas, sendo esta o backend.

## 3. Testes de Aceitação automatizados

A implementação dos testes de aceitação foram feitos usando a ferramenta escolhida, e podem ser encontradas [Repositório do grupo](https://github.com/fga-verival/2017-1Grupo2).

Os testes de aceitação foram feitos de acordo com a descrição e definição dos testes de aceitação manual feitos pela própria equipe de desenvolvimento do projeto. Estes testes podem ser encontrados na [Wiki](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/wiki/Relat%C3%B3rio-de-Testes) do projeto original.

## 4. Checklist
Os checklists foram dividos em 2 categorias: Os específicos e os gerais. Sendo os gerais, os itens que todas as funcionalidades devem atender. E os específicos, os itens que somente a funcionalidade deve atender. Esse é representado por passos a passos do que deve ser feito.

### Checklist Geral
* [ ] O código gerado pela ferramenta condiz com os passos determinados na interface da mesma.
* [ ] O código gerado pela ferramenta realmente testa a funcionalidade, ou seja, o retorno do teste feito pela ferramenta e o mesmo do esperado.
* [ ] O código gerado pela ferramenta é de boa qualidade, ou seja, utiliza de boas técnicas de programação.

### Checklist Específicos

Encontram se na página de cada relatório de checklist.
## 5. Planejamentos Futuros

De acordo com as métricas definidas, checklist definido e dados coletados do projeto, após o ponto de controle a equipe vai focar em finalizar a coleta de informações do projeto, e também interpretar todas essas informações para garantir que a pesquisa-ação alcance seu objetivo.

### 5.1. Análise dos testes de aceitação

Após todos os testes de aceitação serem feitos com a utilização da ferramenta **Selenium** foi executado análise desses artefatos com a utilização de uma ferramenta de análise estática chamada [flake8](http://flake8.pycqa.org/en/latest/).

A ferramenta indicou no total alguns erros, que podem ser conferidos no seguinte arquivo:

* [issues](data/analise.txt)

A análise e interpretação desses erros vão ser feitas ao longo da execução do trabalho.
