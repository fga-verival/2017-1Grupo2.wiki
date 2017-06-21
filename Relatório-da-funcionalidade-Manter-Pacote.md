## Planejamento de analise da funcionalidade

A funcionalidade a ser verificada através da ferramenta será o de "Manter Pacote". Neste relatório, é apresentado o checklist utilizado para a verificação da ferramenta. Assim como, o resultado obtido nesta verificação. 

### Checklist Geral

* [ ] O código gerado pela ferramenta condiz com os passos determinados na interface da mesma.
* [ ] O código gerado pela ferramenta é de boa qualidade, ou seja, utiliza de boas técnicas de programação.
* [ ] O código gerado pela ferramenta realmente testa a funcionalidade, ou seja, o retorno do teste feito pela ferramenta e o mesmo do esperado.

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

Colocar aqui o checklist dos parâmetros do flake

## Conclusão de analise da funcionalidade

Para a execução do checklist foi verificado cada item listado acima, seguindo o passo a passo determinado e conferindo se os resultados obtidos eram de acordo com o esperado. Desta forma os resultados aferiram foram:

* O código gerado pela ferramenta condiz sim com os passos determinados na interface da mesma. Porém a ferramenta gera, em alguns casos, código duplicado o que causou dúvida nos executores do checklist. Caso semelhante a funcionalidade de Login.

* O retorno do teste gerado pela ferramenta é o mesmo do esperado.

* Em relação ao o código gerado pela ferramenta é de boa qualidade, foi atestado em [Relatório de teste do Manter Pacote](https://github.com/fga-verival/2017-1Grupo2/wiki/Relat%C3%B3rio-de-teste-Manter-Pacote). Que o código não respeita folha de estilo e como citado anteriormente esta gera código duplicado.

Desta forma, assim como na funcionalidade de "Login no sistema", nota se que quase todos os itens do checklist foram atendidos. Permanecendo, o único que não atendeu foi em relação a qualidade do código gerado. O que demonstra que a ferramenta executa os passos determinados corretamente e que os resultados esperados são equivalentes ao esperado. Porém, quando se trata da qualidade do código gerado a ferramenta falha.

