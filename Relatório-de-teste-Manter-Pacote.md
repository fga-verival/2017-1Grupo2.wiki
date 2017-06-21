## Relatório de execução dos testes de aceitação

Neste relatório é descrito a execução dos testes de aceitação com a utilização da ferramenta escolhida, [Selenium IDE](http://www.seleniumhq.org/projects/ide/).

### Descrição dos testes

A funcionalidade de manter pacote tem como pré-condição, estar logado no sistema. A partir desse ponto, cada caso de teste pode ser elaborado na mesma suite de teste, ou seja, o teste deste caso de uso todo foi feito em um único arquivo, [test_25.py](https://github.com/fga-verival/2017-1Grupo2/blob/devel/backend/game/tests/acceptance/test_25.py).

Cada caso de teste dessa funcionalidade é executada uma após a outra dentro da mesma suite, o que poupa tempo e processamento já que não é necessário o *Selenium* reabrir o browser a cada caso de teste.

O teste desta funcionalidade foi feito de forma fácil com o auxilio da ferramenta, porém várias atualizações nos arquivos gerados tiveram que ser feitas.

### Problemas encontrados

1. Todos os arquivos gerados pelo *Selenium* possuem a rota inicial errada, de forma que é necessário alterar a linha 14 dos arquivos e remover a **/**, como mostrado nesse [commit](https://github.com/fga-verival/2017-1Grupo2/commit/a55b55a1efa2fca70d8410fd808d3cf682f0a054).

2. A ferramenta gera vários códigos duplicados, e vários desses impedem o comportamento correto do teste. As seguintes mudanças foram necessárias para que os testes fosse executados corretamente, [mudanças](https://github.com/fga-verival/2017-1Grupo2/commit/5dc98fecbc06c7ca6dd6e195585fbe1770a04c11).

3. A qualidade do código não segue os padrões definidos pela comunidade python, vários erros foram encontrados pela ferramenta de análise estática [Flake8](http://flake8.pycqa.org/en/latest/).

4. Os problemas de folha de estilo e erros de implementação podem ser verificados [aqui](data/analise.txt).

## Conclusão de analise da funcionalidade

A ferramenta *Selenium* é de muita qualidade e realmente facilita imensamente a criação de testes de aceitação. Porém apenas utilizar o código gerado não é suficiente para testar a aplicação, necessário ter conhecimento de testes e do código gerado para corrigir erros de comportamento, duplicação de código, qualidade de código e erro em urls.
