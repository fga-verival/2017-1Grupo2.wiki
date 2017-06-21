## Planejamento de analise da funcionalidade

A funcionalidade a ser verificada através da ferramenta será o de "Login no sistema". Neste relatório, é apresentado o checklist utilizado para a verificação da ferramenta. Assim como, o resultado obtido nesta verificação. 

### Checklist Geral
Representa informações gerais que a equipe de Verificação e Validação de Software deseja aferir sobre a ferramenta. Sendo esses:

* [x] O código gerado pela ferramenta condiz com os passos determinados na interface da mesma.
* [x] O código gerado pela ferramenta é de boa qualidade, ou seja, utiliza de boas técnicas de programação.
* [x] O código gerado pela ferramenta realmente testa a funcionalidade, ou seja, o retorno do teste feito pela ferramenta e o mesmo do esperado.

### Checklist Específico
#### Passos a serem verificados

TS01: Usuário válido
* [x] - Acessar a página de login
* [x] - No campo de username inserir: “admin”. Sendo equivalente ao usuário correto.
* [x] - No campo de password inserir: “qwert123”. Sendo equivalente a senha correta.
* [x] - Apertar no botão de “submit”
* [x] - Ter acesso ao sistema, usuário logado.
 
TS02: Usuário não cadastrado no sistema
* [x] - Acessar a página de login
* [x] - No campo de username inserir: “usuarioNaoCadastrado”. Sendo equivalente ao usuário correto.
* [x] - No campo de password inserir: “qwert123”. Sendo equivalente a senha correta.
* [x] - Apertar no botão de “submit”
* [x] - Aparecer mensagem de erro, informando que o usuário não está cadastrado no sistema.
 
TS03: Campo “username” vazio
* [x] - Acessar a página de login
* [x] - No campo de username não inserir nenhum dado.
* [x] - No campo de password inserir: “qwert123”.
* [x] - Apertar no botão de “submit”
* [x] - Aparecer mensagem de erro, informando que o campo “username” é obrigatório.
 
TS04: Nome do usuario invalido
* [x] - Acessar a página de login
* [x] - No campo de username inserir: “usuarioInvalido”. Sendo equivalente ao usuário correto.
* [x] - No campo de password inserir: “qwert123”. Sendo equivalente a senha incorreta.
* [x] - Apertar no botão de “submit”
* [x] - Aparecer mensagem de erro, informando que o campo “username” não existe.
 
TS05: Campo “password” vazio
* [x] - Acessar a página de login
* [x] - No campo de username inserir: “admin”. Sendo equivalente ao usuário correta.
* [x] - No campo de password não inserir nenhum dado.
* [x] - Apertar no botão de “submit”
* [x] - Aparecer mensagem de erro, informando que o campo “password” é obrigatório.
 
TS06: Senha incorreta
* [x] - Acessar a página de login
* [x] - No campo de username inserir: “admin”. Sendo equivalente ao usuário correto.
* [x] - No campo de password inserir: “essaSenhaEhErrada”. Sendo equivalente a senha incorreta.
* [x] - Apertar no botão de “submit”
* [x] - Aparecer mensagem de erro, informando que a senha inserida não está correta.

#### Parâmetros de qualidade de código

Colocar aqui o checklist dos parâmetros do flake

## Conclusão de análise da funcionalidade

Para a execução do checklist foi verificado cada item listado acima, seguindo o passo a passo determinado e conferindo se os resultados obtidos eram de acordo com o esperado. Desta forma os resultados aferiram foram:
* O código gerado pela ferramenta condiz sim com os passos determinados na interface da mesma. Porém a ferramenta gera, em alguns casos, código duplicado o que causou dúvida nos executores do checklist.

* O retorno do teste gerado pela ferramenta é o mesmo do esperado.

* Em relação ao o código gerado pela ferramenta é de boa qualidade, foi atestado em [Relatório de teste do login](https://github.com/fga-verival/2017-1Grupo2/wiki/Relat%C3%B3rio-de-teste-Login). Que o código não respeita folha de estilo e como citado anteriormente esta gera código duplicado.

Desta forma, nota se que quase todos os itens do checklist foram atendidos sendo o único que não foi em relação a qualidade do código gerado. O que demonstra que a ferramenta executa os passos determinados corretamente e que os resultados esperados são equivalentes ao esperado. Porém, quando se trata da qualidade do código gerado a ferramenta falha.


