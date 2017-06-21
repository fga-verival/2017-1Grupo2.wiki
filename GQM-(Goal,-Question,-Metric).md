# Objetivos Estratégicos

## Objetivo 1 (O.1)

<p align="justify">
O principal objetivo da medição no contexto de [Verificação e Validação] de Software é validar os resultados obtidos a partir de uma ferramenta automatizada de criação e avaliação de testes de aceitação conhecida como Selenium.
</p>

# Questões

## _Abstraction Sheet_

| Foco na Qualidade | Fatores de Variação |
| ---  | --- |
| <ul><li><b>Q1: </b>Os testes do Selenium irão ser executados e irão se comportar da mesma forma, independente de <i>hardware, software</i> ou sistema operacional?</li>  <li><b>Q2: </b>Os testes implementados no Selenium cobrem as especificações de fluxos normais e de exceção?</li><li><b>Q3: </b>Os testes gerados pela ferramenta seguem os padrões da linguagem?</li></ul> | <ul><li>Ferramenta não dar suporte a diferentes sistemas operacionais e navegadores</li> <li>A equipe não saber como utilziar a ferramenta (escrita de código de testes)</li></ul> |
| **Hipóteses de Baseline** | **Impacto nas hipóteses de Baseline** |
| <ul><li>Ter um backlog de funcionalidades que serão testadas</li><li>Os requisitos já passaram por validação (Coaches e Stakeholders)</li><li>Não possuir testes de aceitação, previamente realizados na aplicação</li><li>Possuir navegadores diferentes e sistemas operacionais distintos</li></ul> | <ul><li>Implementação incorreta de testes que buscam validar requisitos não validados previamente.</li><li>Retrabalho de executar o mesmo teste sob visões diferentes</li></ul> |

# Métricas

## Adaptabilidade ao Ambiente de Hardware

| Métrica | Adaptabilidade ao Ambiente de Hardware |
| :---: | :---: |
| **Objetivo de Medição** | Garantir que os testes realizados na ferramenta Selenium vão se comportar da mesma forma, independente do hardware que são executados.|
| **Fórmula** | **NoI / NoT**. NoI = (Número de funções operacionais cujas tarefas não foram concluídas ou não resultaram suficientes para atender os níveis adequados durante os testes operacionais combinados com hardware ambiental). NoT = (Número total de funções que foram testadas).|
| **Escala de Medição** | Racional |
| **Coleta** | <b>Responsável: </b><br></br><b>Periodicidade ou Evento: </b>Semanalmente (ou a cada Sprint realizada pela equipe de Gerência de Projetos e Portfólio<br></br><b>Ferramenta: </b>Selenium;<br></br><b>Armazenamento: </b> Os dados da execução dos testes serão armazenados em uma planilha Excel disponível no Google Drive para os integrantes das Equipes de Verificação e Validação e também para a Equipe de Gerência de Projetos e Portfólio. |
| **Análise** | <b>Responsável:</b>Pedro Ivo <br></br>A equipe de validação julga que um número razoável de testes que falhem estejam em torno de 10% levando em conta as diferenças de resoluções dos monitores, e que podem influenciar na aprovação destes testes pela ferramenta.</br> Portanto, se a razão **NoI / NoT** for _maior ou igual_ a 0.1, considera-se que a ferramenta não tem uma boa margem de adaptabilidade à diferentes hardwares, ou os testes não foram escritos corretamente. Se a razão **NoI / NoT** for _menor_ que 0.1, os testes se adaptam bem em diferentes configurações de hardware. |
| **Meta** | Estabelecer uma razão de no máximo 0.1 (ou 10%) de testes que não funcionam em diferentes computadores com diferentes configurações de hardware. |


## Adaptabilidade ao Ambiente de Software

| Métrica | Adaptabilidade ao Ambiente de Software |
| :---: | :---: |
| **Objetivo de Medição** | Garantir que os testes realizados pela ferramenta irão se comportar da mesma maneira, independente do navegador web em que são utilizados. |
| **Fórmula** | **NoI / NoT**. NoI = (Número de funções operacionais cujas tarefas não foram concluídas ou não resultaram suficientes para atender os níveis adequados durante os testes operacionais combinados com hardware ambiental). NoT = (Número total de funções que foram testadas). |
| **Escala de Medição** | Racional |
| **Coleta** | <b>Responsável: </b><br></br><b>Periodicidade ou Evento: </b>Semanalmente (ou a cada Sprint realizada pela equipe de Gerência de Projetos e Portfólio<br></br><b>Ferramenta: </b>Selenium;<br></br><b>Armazenamento: </b> Os dados da execução dos testes serão armazenados em uma planilha Excel disponível no Google Drive para os integrantes das Equipes de Verificação e Validação e também para a Equipe de Gerência de Projetos e Portfólio. |
| **Análise** | <b>Responsável:</b>Pedro Ivo <br></br>A equipe de validação julga que um número razoável de testes que falhem estejam em torno de 10% levando em conta as diferenças de bibliotecas utilizadas nos navegadores (interpretador de HTML), e que pode influenciar na aprovação destes testes pela ferramenta.</br> Portanto, se a razão **NoI / NoT** for _maior ou igual_ a 0.1, considera-se que a ferramenta não tem uma boa margem de adaptabilidade à diferentes tipos de software, ou os testes não foram escritos corretamente. Se a razão **NoI / NoT** for _menor_ que 0.1, os testes se adaptam bem em diferentes configurações de hardware.|
| **Meta** | Estabelecer uma razão de no máximo 0.1 (ou 10%) de testes que não funcionam em diferentes navegadores web. |

## Adaptabilidade ao Ambiente Organizacional

| Métrica | Adaptabilidade ao Ambiente Organizacional |
| :---: | :---: |
| **Objetivo de Medição** | Garantir que os testes realizados pela ferramenta irão se comportar da mesma maneira, independente do sistema operacional em que são executados. |
| **Fórmula** | **NoI / NoT**. NoI = (Número de funções operacionais cujas tarefas não foram concluídas ou não resultaram suficientes para atender os níveis adequados durante os testes operacionais combinados com hardware ambiental). NoT = (Número total de funções que foram testadas). |
| **Escala de Medição** | Racional |
| **Coleta** | <b>Responsável: </b><br></br><b>Periodicidade ou Evento: </b>Semanalmente (ou a cada Sprint realizada pela equipe de Gerência de Projetos e Portfólio<br></br><b>Ferramenta: </b>Selenium;<br></br><b>Armazenamento: </b> Os dados da execução dos testes serão armazenados em uma planilha Excel disponível no Google Drive para os integrantes das Equipes de Verificação e Validação e também para a Equipe de Gerência de Projetos e Portfólio. |
| **Análise** | <b>Responsável:</b>Pedro Ivo <br></br>A equipe de validação julga que um número razoável de testes que falhem estejam em torno de 10% levando em conta as diferenças de sistemas operacionais, <i>kernel</i>, bibliotecas e compatibilidade dos softwares e que pode influenciar na aprovação destes testes pela ferramenta.</br> Portanto, se a razão **NoI / NoT** for _maior ou igual_ a 0.1, considera-se que a ferramenta não tem uma boa margem de adaptabilidade à diferentes tipos de sistemas operacionais, ou os testes não foram escritos corretamente. Se a razão **NoI / NoT** for _menor_ que 0.1, os testes se adaptam bem em diferentes sistemas operacionais. |
| **Meta** | Estabelecer uma razão de no máximo 0.1 (ou 10%) de testes que não funcionam em diferentes sistemas operacionais. |

## Integridade Funcional das Funções de Teste Incorporadas

| Métrica | Integridade Funcional das Funções de Teste Incorporadas |
| :---: | :---: |
| **Objetivo de Medição** | Garantir que os testes sejam implementados, de modo, a cobrir toda a implementação realizada, testando tanto os fluxos normais, quanto os de exceção. |
| **Fórmula** | **NFI / NFN**. NFI = (Número de funções de teste implementadas conforme a especificação). NFN = (Número de funções de teste necessárias). |
| **Escala de Medição** | Racional |
| **Coleta** | <b>Responsável: </b><br></br><b>Periodicidade ou Evento: </b>Semanalmente (ou a cada Sprint realizada pela equipe de Gerência de Projetos e Portfólio<br></br><b>Ferramenta: </b>Selenium;<br></br><b>Armazenamento: </b> Os dados da execução dos testes serão armazenados em uma planilha Excel disponível no Google Drive para os integrantes das Equipes de Verificação e Validação e também para a Equipe de Gerência de Projetos e Portfólio. |
| **Análise** | <b>Responsável: </b>Pedro Ivo <br></br> Verificar os requisitos que foram especificados e quais foram testados. Se a razão for menor que 75% (visto que talvez não seja possível testar todos os fluxos de exceção), então precisa-se rever quais testes não foram implementados implementados, ou se a especificação foi feita incorretamente. Caso contrário, houve implementação correta de fluxos normais e de exceção. |
| **Meta** | Garantir no máximo 25% de testes não implementados conforme a especificação. |

