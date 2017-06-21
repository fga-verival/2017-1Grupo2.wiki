## Planejamento de analise da funcionalidade

A funcionalidade a ser verificada através da ferramenta será o de "Manter Pacote". Neste relatório, é apresentado o checklist utilizado para a verificação da ferramenta. Assim como o resultado obtido nesta verificação. 

### Checklist Geral

* [x] O código gerado pela ferramenta condiz com os passos determinados na interface da mesma.
* [ ] O código gerado pela ferramenta é de boa qualidade, ou seja, utiliza de boas técnicas de programação.
* [x] O código gerado pela ferramenta realmente testa a funcionalidade, ou seja, o retorno do teste feito pela ferramenta e o mesmo do esperado.

### Checklist Específico
#### Passos a serem verificados
 
TC01 - Campo 'Package' vazio
* [x] Acessar a página de cadastrar game
* [x] No campo 'Package' não inserir nenhum dado
* [x] Solicitar alguma ação
* [x] Aparecer uma mensagem de erro informando informando que nenhum foi pacote foi adicionado no campo 'Package' e a ação não será realizada
 
TC02 - Campo 'Platforms' vazio
* [x] Acessar a página de cadastrar game
* [x] No campo 'Platforms' não inserir nenhum dado
* [x] Solicitar alguma ação
* [x] Aparecer uma mensagem de erro informando informando que nenhum foi pacote foi adicionado no campo 'Platforms' e a ação não será realizada
 
TC03 - Campo 'Platform name' vazio
* [x] Acessar a página de cadastrar game
* [x] No campo 'Platform name' não inserir nenhum dado
* [x] Solicitar alguma ação
* [x] Aparecer uma mensagem de erro informando informando que nenhum foi pacote foi adicionado no campo 'Platform name' e a ação não será realizada
 
TC04 - Campo 'Platform icon' vazio
* [x] Acessar a página de cadastrar game
* [x] No campo 'Platform icon' não inserir nenhum dado
* [x] Solicitar alguma ação
* [x] Aparecer uma mensagem de erro informando informando que nenhum foi pacote foi adicionado no campo 'Platform icon' e a ação não será realizada
 
TC05 - Adicionar outro(a) Package
* [x] Acessar a página de cadastrar game
* [x] O campo ‘Package’ está com uma quantidade de submissões insuficiente ao administrador.
* [x] Apresentar uma nova submissão de 'Package' seguida da anterior.

#### Parâmetros de qualidade de código

**Código de acordo com a folha de estilo (pep8):**

* [x] A identação segue ao padrão de estilo? Ex: Não mistura tabulações e espaços? existe identação nos lugares esperados? Existe identação onde não deveria ter?

* [x] Os espaços em branco seguem ao padrão de estilo? Ex: Existem espaços antes ou depois de “(” , “)”   e “:”  ? Existem múltiplos espaços antes ou depois de um operador? Existem múltiplas tabulações antes ou depois de um operador?

* [ ] As linhas em branco seguem ao padrão de estilo? Ex: Era esperado uma linha em branco mas não tem. Existem linhas em branco depois de um decorador de função? Existem as duas linhas em branco depois do fim de uma declaração de classe?

* [ ] Os imports seguem ao padrão de estilo? Ex: Existem múltiplos imports em uma linha? Os imports estão no início do arquivo?

* [ ] O tamanho da linha segue ao padrão de estilo? Ex: As linhas não são muito longas (menos de 79 caracteres)?

* [ ] As declarações seguem ao padrão de estilo? Ex: Existem múltiplas declarações em uma linha? As declarações terminam com “ ;” ? Não existem comparação de tipos, usa-se o “ isinstance()” ? Comparações buleanas seguem o padrão?

* [x] Não existe erros de runtime? Ex: SyntaxError, IndentationError ou IOError?


**Código sem erros de lógica e sintaxe (pyflakes):**
* [ ] Não existem erros relativos a imports? Ex: Um modulo é importado e nunca usado?

* [x] Não existe repetição de dados? Ex: Chaves de um dicionário ou valores? Muitas expressões na atribuição de valores de uma só vez?

* [x] Não existem expressões usadas de forma errada? Ex: Existem algum break ou continue fora de um loop? Existem um continue dentro de um bloco finaly? Existe um return fora de uma função?

* [x] Não existem erros na atribuição de variáveis? Ex: Existem variáveis referenciadas antes da definição? Existem variáveis declaradas e nunca usadas? Há duplicação no argumento de funções?

## Conclusão de analise da funcionalidade

Para a execução do checklist foi verificado cada item listado acima, seguindo o passo a passo determinado e conferindo se os resultados obtidos eram de acordo com o esperado. Desta forma os resultados aferiram foram:

* O código gerado pela ferramenta condiz sim com os passos determinados na interface da mesma. Porém a ferramenta gera, em alguns casos, código duplicado o que causou dúvida nos executores do checklist. Caso semelhante a funcionalidade de Login.

* O retorno do teste gerado pela ferramenta é o mesmo do esperado.

* Em relação ao o código gerado pela ferramenta é de boa qualidade, foi atestado em [Relatório de teste do Manter Pacote](https://github.com/fga-verival/2017-1Grupo2/wiki/Relat%C3%B3rio-de-teste-Manter-Pacote). Que o código não respeita folha de estilo e como citado anteriormente esta gera código duplicado.

Desta forma, assim como na funcionalidade de "Login no sistema", nota se que quase todos os itens do checklist foram atendidos. Permanecendo, o único que não atendeu foi em relação a qualidade do código gerado. O que demonstra que a ferramenta executa os passos determinados corretamente e que os resultados esperados são equivalentes ao esperado. Porém, quando se trata da qualidade do código gerado a ferramenta falha.