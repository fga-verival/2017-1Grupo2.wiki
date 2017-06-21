## Planejamento de analise da funcionalidade

COLOCAR O LINK PARA o relatorio de teste
Colocar aqui o checklist geral e os específicos (Explicar diferença entre esses)
### Checklist Geral

### Checklist Específico
#### Passos a serem verificados

TS01: Usuário válido
* [ ] - Acessar a página de login
* [ ] - No campo de username inserir: “admin”. Sendo equivalente ao usuário correto.
* [ ] - No campo de password inserir: “qwert123”. Sendo equivalente a senha correta.
* [ ] - Apertar no botão de “submit”
* [ ] - Ter acesso ao sistema, usuário logado.
 
TS02: Usuário não cadastrado no sistema
* [ ] - Acessar a página de login
* [ ] - No campo de username inserir: “admin”. Sendo equivalente ao usuário correto.
* [ ] - No campo de password inserir: “qwert123”. Sendo equivalente a senha correta.
* [ ] - Apertar no botão de “submit”
* [ ] - Aparecer mensagem de erro, informando que o usuário não está cadastrado no sistema.
 
TS03: Campo “username” vazio
* [ ] - Acessar a página de login
* [ ] - No campo de username não inserir nenhum dado.
* [ ] - No campo de password inserir: “qwert123”.
* [ ] - Apertar no botão de “submit”
* [ ] - Aparecer mensagem de erro, informando que o campo “username” é obrigatório.
 
TS04: Nome do usuario invalido
* [ ] - Acessar a página de login
* [ ] - No campo de username inserir: “usuarioInvalido”. Sendo equivalente ao usuário correto.
* [ ] - No campo de password inserir: “qwert123”. Sendo equivalente a senha incorreta.
* [ ] - Apertar no botão de “submit”
* [ ] - Aparecer mensagem de erro, informando que o campo “username” não existe.
 
TS05: Campo “password” vazio
* [ ] - Acessar a página de login
* [ ] - No campo de username inserir: “admin”. Sendo equivalente ao usuário correta.
* [ ] - No campo de password não inserir nenhum dado.
* [ ] - Apertar no botão de “submit”
* [ ] - Aparecer mensagem de erro, informando que o campo “password” é obrigatório.
 
TS06: Senha incorreta
* [ ] - Acessar a página de login
* [ ] - No campo de username inserir: “admin”. Sendo equivalente ao usuário correto.
* [ ] - No campo de password inserir: “essaSenhaEhErrada”. Sendo equivalente a senha incorreta.
* [ ] - Apertar no botão de “submit”
* [ ] - Aparecer mensagem de erro, informando que a senha inserida não está correta.

#### Parâmetros de qualidade de código

Colocar aqui o checklist dos parâmetros do flake

## Execução do checklist

Mostrar quais foram os resultados obtidos (Imagem do flake, checklists marcados..., )

## Conclusão de analise da funcionalidade

colocar observações