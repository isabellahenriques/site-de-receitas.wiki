#  Cenários de Teste — API BellaCook
## Linguagem: Gherkin
---

## ÉPICO-01: Gestão de Conta do Usuário

---

### US-01: Cadastro de usuário
**Endpoint:** `POST /api/users`

---

**Cenário: Realizar cadastro de usuário**

CT-01: Cadastro com sucesso com todos os campos válidos
```gherkin
Dado que estou com o Swagger aberto na url http://localhost:3000/api/docs
E acesso o endpoint POST /api/users
E preencho o body com:
  {
    "name": "Isabella Henriques",
    "email": "isabella@email.com",
    "password": "12345678"
  }
Quando realizo a requisição no endpoint POST /api/users
Então o sistema deve retornar o status code 201
E o body de resposta deve conter os dados do usuário cadastrado
E o body de resposta não deve conter o campo "password"
```

CT-02: Cadastro com e-mail já existente
```gherkin
Dado que estou com o Swagger aberto na url http://localhost:3000/api/docs
E já existe um usuário cadastrado com o e-mail "isabella@email.com"
E acesso o endpoint POST /api/users
E preencho o body com:
  {
    "name": "Isabella Henriques",
    "email": "isabella@email.com",
    "password": "12345678"
  }
Quando realizo a requisição no endpoint POST /api/users
Então o sistema deve retornar o status code 409
E o body de resposta deve conter uma mensagem de erro informando que o e-mail já está cadastrado
```

CT-03: Cadastro sem o campo "name"
```gherkin
Dado que estou com o Swagger aberto na url http://localhost:3000/api/docs
E acesso o endpoint POST /api/users
E preencho o body sem o campo "name":
  {
    "email": "isabella@email.com",
    "password": "12345678"
  }
Quando realizo a requisição no endpoint POST /api/users
Então o sistema deve retornar o status code 400
E o body de resposta deve conter uma mensagem de erro informando o campo obrigatório ausente
```

CT-04: Cadastro sem o campo "email"
```gherkin
Dado que estou com o Swagger aberto na url http://localhost:3000/api/docs
E acesso o endpoint POST /api/users
E preencho o body sem o campo "email":
  {
    "name": "Isabella Henriques",
    "password": "12345678"
  }
Quando realizo a requisição no endpoint POST /api/users
Então o sistema deve retornar o status code 400
E o body de resposta deve conter uma mensagem de erro informando o campo obrigatório ausente
```

CT-05: Cadastro sem o campo "password"
```gherkin
Dado que estou com o Swagger aberto na url http://localhost:3000/api/docs
E acesso o endpoint POST /api/users
E preencho o body sem o campo "password":
  {
    "name": "Isabella Henriques",
    "email": "isabella@email.com"
  }
Quando realizo a requisição no endpoint POST /api/users
Então o sistema deve retornar o status code 400
E o body de resposta deve conter uma mensagem de erro informando o campo obrigatório ausente
```

CT-06: Cadastro com senha menor que 8 caracteres
```gherkin
Dado que estou com o Swagger aberto na url http://localhost:3000/api/docs
E acesso o endpoint POST /api/users
E preencho o body com senha inválida:
  {
    "name": "Isabella Henriques",
    "email": "isabella@email.com",
    "password": "123"
  }
Quando realizo a requisição no endpoint POST /api/users
Então o sistema deve retornar o status code 400
E o body de resposta deve conter uma mensagem de erro informando que a senha deve ter no mínimo 8 caracteres
```

CT-07: Cadastro com body vazio
```gherkin
Dado que estou com o Swagger aberto na url http://localhost:3000/api/docs
E acesso o endpoint POST /api/users
E envio o body vazio:
  {}
Quando realizo a requisição no endpoint POST /api/users
Então o sistema deve retornar o status code 400
E o body de resposta deve conter uma mensagem de erro informando os campos obrigatórios ausentes
```

---

### US-02: Login de usuário
**Endpoint:** `POST /api/auth/login`

---

CT-08: Login com sucesso com credenciais válidas
```gherkin
Dado que estou com o Swagger aberto na url http://localhost:3000/api/docs
E existe um usuário cadastrado com e-mail "isabella@email.com" e senha "12345678"
E acesso o endpoint POST /api/auth/login
E preencho o body com:
  {
    "email": "isabella@email.com",
    "password": "12345678"
  }
Quando realizo a requisição no endpoint POST /api/auth/login
Então o sistema deve retornar o status code 200
E o body de resposta deve conter um token JWT válido
E o body de resposta não deve conter o campo "password"
```

CT-09: Login com e-mail não cadastrado
```gherkin
Dado que estou com o Swagger aberto na url http://localhost:3000/api/docs
E acesso o endpoint POST /api/auth/login
E preencho o body com e-mail inexistente:
  {
    "email": "naoexiste@email.com",
    "password": "12345678"
  }
Quando realizo a requisição no endpoint POST /api/auth/login
Então o sistema deve retornar o status code 401
E o body de resposta deve conter uma mensagem de erro de credenciais inválidas
```

CT-10: Login com senha incorreta
```gherkin
Dado que estou com o Swagger aberto na url http://localhost:3000/api/docs
E existe um usuário cadastrado com e-mail "isabella@email.com"
E acesso o endpoint POST /api/auth/login
E preencho o body com senha errada:
  {
    "email": "isabella@email.com",
    "password": "senhaerrada"
  }
Quando realizo a requisição no endpoint POST /api/auth/login
Então o sistema deve retornar o status code 401
E o body de resposta deve conter uma mensagem de erro de credenciais inválidas
```

CT-11: Login sem o campo "email"
```gherkin
Dado que estou com o Swagger aberto na url http://localhost:3000/api/docs
E acesso o endpoint POST /api/auth/login
E preencho o body sem o campo "email":
  {
    "password": "12345678"
  }
Quando realizo a requisição no endpoint POST /api/auth/login
Então o sistema deve retornar o status code 400
E o body de resposta deve conter uma mensagem de erro informando o campo obrigatório ausente
```

CT-12: Login sem o campo "password"
```gherkin
Dado que estou com o Swagger aberto na url http://localhost:3000/api/docs
E acesso o endpoint POST /api/auth/login
E preencho o body sem o campo "password":
  {
    "email": "isabella@email.com"
  }
Quando realizo a requisição no endpoint POST /api/auth/login
Então o sistema deve retornar o status code 400
E o body de resposta deve conter uma mensagem de erro informando o campo obrigatório ausente
```

---

### US-03: Logout de usuário
**Endpoint:** `POST /api/auth/logout`

---

CT-13: Logout com sucesso com token válido
```gherkin
Dado que estou com o Swagger aberto na url http://localhost:3000/api/docs
E estou autenticado com um token JWT válido
E acesso o endpoint POST /api/auth/logout
E informo o token no header Authorization: Bearer {token}
Quando realizo a requisição no endpoint POST /api/auth/logout
Então o sistema deve retornar o status code 200
E o token deve ser invalidado
```

CT-14: Logout sem token no header
```gherkin
Dado que estou com o Swagger aberto na url http://localhost:3000/api/docs
E acesso o endpoint POST /api/auth/logout
E não informo o token no header Authorization
Quando realizo a requisição no endpoint POST /api/auth/logout
Então o sistema deve retornar o status code 401
E o body de resposta deve conter uma mensagem de erro informando que o token é obrigatório
```

CT-15: Logout com token já invalidado
```gherkin
Dado que estou com o Swagger aberto na url http://localhost:3000/api/docs
E possuo um token JWT que já foi invalidado por um logout anterior
E acesso o endpoint POST /api/auth/logout
E informo o token invalidado no header Authorization: Bearer {token}
Quando realizo a requisição no endpoint POST /api/auth/logout
Então o sistema deve retornar o status code 401
E o body de resposta deve conter uma mensagem de erro informando que o token é inválido
```

---

### US-04: Exclusão de conta
**Endpoint:** `DELETE /api/users/:id`

---

CT-16: Exclusão de conta com sucesso
```gherkin
Dado que estou com o Swagger aberto na url http://localhost:3000/api/docs
E estou autenticado com um token JWT válido do usuário de id "123"
E acesso o endpoint DELETE /api/users/123
E informo o token no header Authorization: Bearer {token}
Quando realizo a requisição no endpoint DELETE /api/users/123
Então o sistema deve retornar o status code 200 ou 204
E a conta do usuário deve ser removida
E todas as receitas associadas ao usuário devem ser removidas
```

CT-17: Exclusão de conta de outro usuário
```gherkin
Dado que estou com o Swagger aberto na url http://localhost:3000/api/docs
E estou autenticado com um token JWT do usuário de id "123"
E acesso o endpoint DELETE /api/users/456
E informo o token no header Authorization: Bearer {token}
Quando realizo a requisição no endpoint DELETE /api/users/456
Então o sistema deve retornar o status code 403
E o body de resposta deve conter uma mensagem de erro informando que não é permitido excluir a conta de outro usuário
```

CT-18: Exclusão de conta com id inexistente
```gherkin
Dado que estou com o Swagger aberto na url http://localhost:3000/api/docs
E estou autenticado com um token JWT válido
E acesso o endpoint DELETE /api/users/999999
E informo o token no header Authorization: Bearer {token}
Quando realizo a requisição no endpoint DELETE /api/users/999999
Então o sistema deve retornar o status code 404
E o body de resposta deve conter uma mensagem de erro informando que o usuário não foi encontrado
```

CT-19: Exclusão de conta sem token no header
```gherkin
Dado que estou com o Swagger aberto na url http://localhost:3000/api/docs
E acesso o endpoint DELETE /api/users/123
E não informo o token no header Authorization
Quando realizo a requisição no endpoint DELETE /api/users/123
Então o sistema deve retornar o status code 401
E o body de resposta deve conter uma mensagem de erro informando que o token é obrigatório
```

---

## ÉPICO-02: Gestão de Receitas

---

### US-05: Cadastro de receita
**Endpoint:** `POST /api/recipes`

---

CT-20: Cadastro de receita com sucesso
```gherkin
Dado que estou com o Swagger aberto na url http://localhost:3000/api/docs
E estou autenticado com um token JWT válido
E acesso o endpoint POST /api/recipes
E informo o token no header Authorization: Bearer {token}
E preencho o body com:
  {
    "title": "Bolo de cenoura",
    "ingredients": "3 cenouras, 3 ovos, 1 xícara de óleo",
    "instructions": "Bater no liquidificador e assar por 40 minutos",
    "visibility": "public"
  }
Quando realizo a requisição no endpoint POST /api/recipes
Então o sistema deve retornar o status code 201
E o body de resposta deve conter os dados da receita criada
E a receita deve estar associada ao usuário autenticado
```

CT-21: Cadastro de receita com visibilidade privada
```gherkin
Dado que estou com o Swagger aberto na url http://localhost:3000/api/docs
E estou autenticado com um token JWT válido
E acesso o endpoint POST /api/recipes
E informo o token no header Authorization: Bearer {token}
E preencho o body com:
  {
    "title": "Receita secreta",
    "ingredients": "Ingredientes secretos",
    "instructions": "Modo de preparo secreto",
    "visibility": "private"
  }
Quando realizo a requisição no endpoint POST /api/recipes
Então o sistema deve retornar o status code 201
E o body de resposta deve conter os dados da receita criada com visibility "private"
```

CT-22: Cadastro de receita sem token
```gherkin
Dado que estou com o Swagger aberto na url http://localhost:3000/api/docs
E acesso o endpoint POST /api/recipes
E não informo o token no header Authorization
E preencho o body com os dados válidos da receita
Quando realizo a requisição no endpoint POST /api/recipes
Então o sistema deve retornar o status code 401
E o body de resposta deve conter uma mensagem de erro informando que o token é obrigatório
```

CT-23: Cadastro de receita sem o campo "title"
```gherkin
Dado que estou com o Swagger aberto na url http://localhost:3000/api/docs
E estou autenticado com um token JWT válido
E acesso o endpoint POST /api/recipes
E informo o token no header Authorization: Bearer {token}
E preencho o body sem o campo "title":
  {
    "ingredients": "3 cenouras, 3 ovos",
    "instructions": "Bater e assar",
    "visibility": "public"
  }
Quando realizo a requisição no endpoint POST /api/recipes
Então o sistema deve retornar o status code 400
E o body de resposta deve conter uma mensagem de erro informando o campo obrigatório ausente
```

CT-24: Cadastro de receita com visibilidade inválida
```gherkin
Dado que estou com o Swagger aberto na url http://localhost:3000/api/docs
E estou autenticado com um token JWT válido
E acesso o endpoint POST /api/recipes
E informo o token no header Authorization: Bearer {token}
E preencho o body com visibilidade inválida:
  {
    "title": "Bolo de cenoura",
    "ingredients": "3 cenouras, 3 ovos",
    "instructions": "Bater e assar",
    "visibility": "qualquer"
  }
Quando realizo a requisição no endpoint POST /api/recipes
Então o sistema deve retornar o status code 400
E o body de resposta deve conter uma mensagem de erro informando que a visibilidade aceita apenas os valores "public" ou "private"
```

---

### US-06: Edição de receita
**Endpoint:** `PUT /api/recipes/:id`

---

CT-25: Edição de receita com sucesso
```gherkin
Dado que estou com o Swagger aberto na url http://localhost:3000/api/docs
E estou autenticado com um token JWT válido
E existe uma receita de id "10" pertencente ao usuário autenticado
E acesso o endpoint PUT /api/recipes/10
E informo o token no header Authorization: Bearer {token}
E preencho o body com os dados atualizados:
  {
    "title": "Bolo de cenoura com cobertura",
    "ingredients": "3 cenouras, 3 ovos, chocolate",
    "instructions": "Bater, assar e cobrir com chocolate",
    "visibility": "public"
  }
Quando realizo a requisição no endpoint PUT /api/recipes/10
Então o sistema deve retornar o status code 200
E o body de resposta deve conter os dados atualizados da receita
```

CT-26: Edição de receita de outro usuário
```gherkin
Dado que estou com o Swagger aberto na url http://localhost:3000/api/docs
E estou autenticado com um token JWT do usuário "A"
E existe uma receita de id "10" pertencente ao usuário "B"
E acesso o endpoint PUT /api/recipes/10
E informo o token no header Authorization: Bearer {token}
E preencho o body com dados válidos
Quando realizo a requisição no endpoint PUT /api/recipes/10
Então o sistema deve retornar o status code 403
E o body de resposta deve conter uma mensagem de erro informando que não é permitido editar a receita de outro usuário
```

CT-27: Edição de receita com id inexistente
```gherkin
Dado que estou com o Swagger aberto na url http://localhost:3000/api/docs
E estou autenticado com um token JWT válido
E acesso o endpoint PUT /api/recipes/999999
E informo o token no header Authorization: Bearer {token}
E preencho o body com dados válidos
Quando realizo a requisição no endpoint PUT /api/recipes/999999
Então o sistema deve retornar o status code 404
E o body de resposta deve conter uma mensagem de erro informando que a receita não foi encontrada
```

CT-28: Edição de receita sem token
```gherkin
Dado que estou com o Swagger aberto na url http://localhost:3000/api/docs
E acesso o endpoint PUT /api/recipes/10
E não informo o token no header Authorization
E preencho o body com dados válidos
Quando realizo a requisição no endpoint PUT /api/recipes/10
Então o sistema deve retornar o status code 401
E o body de resposta deve conter uma mensagem de erro informando que o token é obrigatório
```

CT-29: Edição de receita com campo obrigatório ausente
```gherkin
Dado que estou com o Swagger aberto na url http://localhost:3000/api/docs
E estou autenticado com um token JWT válido
E existe uma receita de id "10" pertencente ao usuário autenticado
E acesso o endpoint PUT /api/recipes/10
E informo o token no header Authorization: Bearer {token}
E preencho o body sem o campo "title":
  {
    "ingredients": "3 cenouras",
    "instructions": "Bater e assar",
    "visibility": "public"
  }
Quando realizo a requisição no endpoint PUT /api/recipes/10
Então o sistema deve retornar o status code 400
E o body de resposta deve conter uma mensagem de erro informando o campo obrigatório ausente
```

---

### US-07: Exclusão de receita
**Endpoint:** `DELETE /api/recipes/:id`

---

CT-30: Exclusão de receita com sucesso
```gherkin
Dado que estou com o Swagger aberto na url http://localhost:3000/api/docs
E estou autenticado com um token JWT válido
E existe uma receita de id "10" pertencente ao usuário autenticado
E acesso o endpoint DELETE /api/recipes/10
E informo o token no header Authorization: Bearer {token}
Quando realizo a requisição no endpoint DELETE /api/recipes/10
Então o sistema deve retornar o status code 200 ou 204
E a receita não deve mais existir na plataforma
```

CT-31: Exclusão de receita de outro usuário
```gherkin
Dado que estou com o Swagger aberto na url http://localhost:3000/api/docs
E estou autenticado com um token JWT do usuário "A"
E existe uma receita de id "10" pertencente ao usuário "B"
E acesso o endpoint DELETE /api/recipes/10
E informo o token no header Authorization: Bearer {token}
Quando realizo a requisição no endpoint DELETE /api/recipes/10
Então o sistema deve retornar o status code 403
E o body de resposta deve conter uma mensagem de erro informando que não é permitido excluir a receita de outro usuário
```

CT-32: Exclusão de receita com id inexistente
```gherkin
Dado que estou com o Swagger aberto na url http://localhost:3000/api/docs
E estou autenticado com um token JWT válido
E acesso o endpoint DELETE /api/recipes/999999
E informo o token no header Authorization: Bearer {token}
Quando realizo a requisição no endpoint DELETE /api/recipes/999999
Então o sistema deve retornar o status code 404
E o body de resposta deve conter uma mensagem de erro informando que a receita não foi encontrada
```

CT-33: Exclusão de receita sem token
```gherkin
Dado que estou com o Swagger aberto na url http://localhost:3000/api/docs
E acesso o endpoint DELETE /api/recipes/10
E não informo o token no header Authorization
Quando realizo a requisição no endpoint DELETE /api/recipes/10
Então o sistema deve retornar o status code 401
E o body de resposta deve conter uma mensagem de erro informando que o token é obrigatório
```

CT-34: Verificar que receita excluída não é mais acessível
```gherkin
Dado que estou com o Swagger aberto na url http://localhost:3000/api/docs
E uma receita de id "10" foi excluída com sucesso
E acesso o endpoint GET /api/recipes/10
Quando realizo a requisição no endpoint GET /api/recipes/10
Então o sistema deve retornar o status code 404
E o body de resposta deve conter uma mensagem de erro informando que a receita não foi encontrada
```

---

### US-08: Controle de visibilidade da receita

---

CT-35: Receita privada não aparece na listagem pública
```gherkin
Dado que estou com o Swagger aberto na url http://localhost:3000/api/docs
E existe uma receita com visibility "private" cadastrada na plataforma
E acesso o endpoint GET /api/recipes
Quando realizo a requisição no endpoint GET /api/recipes
Então o sistema deve retornar o status code 200
E a receita privada não deve aparecer na lista de resultados
```

CT-36: Acesso a receita privada por outro usuário autenticado
```gherkin
Dado que estou com o Swagger aberto na url http://localhost:3000/api/docs
E estou autenticado com um token JWT do usuário "A"
E existe uma receita de id "10" com visibility "private" pertencente ao usuário "B"
E acesso o endpoint GET /api/recipes/10
E informo o token no header Authorization: Bearer {token}
Quando realizo a requisição no endpoint GET /api/recipes/10
Então o sistema deve retornar o status code 403
E o body de resposta deve conter uma mensagem de erro informando que a receita é privada
```

CT-37: Acesso a receita privada por visitante não autenticado
```gherkin
Dado que estou com o Swagger aberto na url http://localhost:3000/api/docs
E existe uma receita de id "10" com visibility "private"
E acesso o endpoint GET /api/recipes/10
E não informo o token no header Authorization
Quando realizo a requisição no endpoint GET /api/recipes/10
Então o sistema deve retornar o status code 401
E o body de resposta deve conter uma mensagem de erro informando que autenticação é necessária
```

CT-38: Listagem de receitas do próprio usuário retorna públicas e privadas
```gherkin
Dado que estou com o Swagger aberto na url http://localhost:3000/api/docs
E estou autenticado com um token JWT válido
E o usuário possui receitas públicas e privadas cadastradas
E acesso o endpoint GET /api/recipes/my
E informo o token no header Authorization: Bearer {token}
Quando realizo a requisição no endpoint GET /api/recipes/my
Então o sistema deve retornar o status code 200
E a lista deve conter todas as receitas do usuário incluindo as privadas
```

---

## ÉPICO-03: Busca e Descoberta de Receitas

---

### US-09: Listagem de receitas públicas
**Endpoint:** `GET /api/recipes`

---

CT-39: Listagem de receitas públicas com sucesso
```gherkin
Dado que estou com o Swagger aberto na url http://localhost:3000/api/docs
E existem receitas públicas cadastradas na plataforma
E acesso o endpoint GET /api/recipes
Quando realizo a requisição no endpoint GET /api/recipes
Então o sistema deve retornar o status code 200
E a lista deve conter apenas receitas com visibility "public"
E cada item da lista deve conter os campos: id, título e nome do autor
```

CT-40: Listagem de receitas sem nenhuma receita cadastrada
```gherkin
Dado que estou com o Swagger aberto na url http://localhost:3000/api/docs
E não existem receitas públicas cadastradas na plataforma
E acesso o endpoint GET /api/recipes
Quando realizo a requisição no endpoint GET /api/recipes
Então o sistema deve retornar o status code 200
E o body de resposta deve conter uma lista vazia
```

CT-41: Listagem de receitas públicas sem autenticação
```gherkin
Dado que estou com o Swagger aberto na url http://localhost:3000/api/docs
E acesso o endpoint GET /api/recipes
E não informo o token no header Authorization
Quando realizo a requisição no endpoint GET /api/recipes
Então o sistema deve retornar o status code 200
E a lista deve conter apenas receitas com visibility "public"
```

---

### US-10: Busca de receitas por nome
**Endpoint:** `GET /api/recipes?search=termo`

---

CT-42: Busca de receita com termo válido
```gherkin
Dado que estou com o Swagger aberto na url http://localhost:3000/api/docs
E existe uma receita pública com o título "Bolo de cenoura"
E acesso o endpoint GET /api/recipes?search=bolo
Quando realizo a requisição no endpoint GET /api/recipes?search=bolo
Então o sistema deve retornar o status code 200
E a lista deve conter a receita "Bolo de cenoura"
```

CT-43: Busca case insensitive
```gherkin
Dado que estou com o Swagger aberto na url http://localhost:3000/api/docs
E existe uma receita pública com o título "Bolo de cenoura"
E acesso o endpoint GET /api/recipes?search=BOLO
Quando realizo a requisição no endpoint GET /api/recipes?search=BOLO
Então o sistema deve retornar o status code 200
E a lista deve conter a receita "Bolo de cenoura"
```

CT-44: Busca sem resultado
```gherkin
Dado que estou com o Swagger aberto na url http://localhost:3000/api/docs
E acesso o endpoint GET /api/recipes?search=xyzinexistente
Quando realizo a requisição no endpoint GET /api/recipes?search=xyzinexistente
Então o sistema deve retornar o status code 200
E o body de resposta deve conter uma lista vazia
```

CT-45: Busca não retorna receitas privadas
```gherkin
Dado que estou com o Swagger aberto na url http://localhost:3000/api/docs
E existe uma receita com visibility "private" e título "Receita secreta"
E acesso o endpoint GET /api/recipes?search=secreta
Quando realizo a requisição no endpoint GET /api/recipes?search=secreta
Então o sistema deve retornar o status code 200
E a receita privada não deve aparecer na lista de resultados
```

---

### US-11: Visualização de receita pública
**Endpoint:** `GET /api/recipes/:id`

---

CT-46: Visualização de receita pública com sucesso
```gherkin
Dado que estou com o Swagger aberto na url http://localhost:3000/api/docs
E existe uma receita pública de id "10"
E acesso o endpoint GET /api/recipes/10
Quando realizo a requisição no endpoint GET /api/recipes/10
Então o sistema deve retornar o status code 200
E o body de resposta deve conter todos os dados da receita: título, autor, ingredientes e modo de preparo
```

CT-47: Visualização de receita inexistente
```gherkin
Dado que estou com o Swagger aberto na url http://localhost:3000/api/docs
E acesso o endpoint GET /api/recipes/999999
Quando realizo a requisição no endpoint GET /api/recipes/999999
Então o sistema deve retornar o status code 404
E o body de resposta deve conter uma mensagem de erro informando que a receita não foi encontrada
```

CT-48: Visualização de receita pública sem autenticação
```gherkin
Dado que estou com o Swagger aberto na url http://localhost:3000/api/docs
E existe uma receita pública de id "10"
E acesso o endpoint GET /api/recipes/10
E não informo o token no header Authorization
Quando realizo a requisição no endpoint GET /api/recipes/10
Então o sistema deve retornar o status code 200
E o body de resposta deve conter todos os dados da receita
```

CT-49: Visualização de receita privada pelo próprio dono
```gherkin
Dado que estou com o Swagger aberto na url http://localhost:3000/api/docs
E estou autenticado com o token JWT do dono da receita
E existe uma receita de id "10" com visibility "private" pertencente ao usuário autenticado
E acesso o endpoint GET /api/recipes/10
E informo o token no header Authorization: Bearer {token}
Quando realizo a requisição no endpoint GET /api/recipes/10
Então o sistema deve retornar o status code 200
E o body de resposta deve conter todos os dados da receita
```