## Relatório de execução dos testes de aceitação

Neste relatório é descrito a execução dos testes de aceitação com a utilização da ferramenta escolhida, [Selenium IDE](http://www.seleniumhq.org/projects/ide/) para a funcionalidade de criar jogo.

### Descrição dos testes

A funcionalidade de gerenciar jogo tem como pré-condição, estar logado no sistema. A partir de então é possível criar um jogo.

Para os testes de aceitação foram escolhidos principalmente os fluxos de exceção, ou seja, os campos que são requeridos obrigatoriamente para que o jogo seja criado. Assim sendo, foi testado se realmente não era possível salvar as informações. 

Além do teste de criação foram realizados testes para a alteração e deleção de um jogo. Todos os testes para essa funcionalidade podem ser encontrados [aqui](https://github.com/fga-verival/2017-1Grupo2/commit/889d313529f24290b68db984703b2c2d2317d090)

### Problemas encontrados

1. Todos os arquivos gerados pelo *Selenium* possuem a rota inicial errada, de forma que é necessário remover a **/**, como mostrado no exemplo desse [commit](https://github.com/fga-verival/2017-1Grupo2/commit/a55b55a1efa2fca70d8410fd808d3cf682f0a054).

2. A qualidade do código não segue os padrões definidos pela comunidade python, vários erros foram encontrados pela ferramenta de análise estática [Flake8](http://flake8.pycqa.org/en/latest/).

3. Os problemas de folha de estilo e erros de implementação podem ser verificados [aqui](https://github.com/fga-verival/2017-1Grupo2/blob/9a53fa133c04d42af6efc72f18d856aed7e8e1d5/backend/game/tests/acceptance/flake8_jogo.txt).

## Conclusão de análise da funcionalidade

A ferramenta *Selenium* é de muita qualidade e realmente facilita imensamente a criação de testes de aceitação. Ela é bastante útil quando se deseja validar de forma visual as mensagens de erro e a exibição de componentes na tela. 

Porém apenas utilizar o código gerado não é suficiente para testar a aplicação, necessário ter conhecimento de testes e do código gerado para corrigir erros de comportamento, duplicação de código, qualidade de código e erro em urls.
