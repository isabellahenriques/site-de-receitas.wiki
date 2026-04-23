# User Stories — Site de Receitas

---

## ÉPICO-01: Gestão de Conta do Usuário

---

### US-01: Cadastro de usuário

**Como** visitante do site,..
**Quero** criar uma conta com nome, e-mail e senha,..
**Para que** eu possa acessar as funcionalidades da plataforma.

#### Front-end
**Critérios de Aceitação:**
- [ ] Exibir formulário com os campos: nome, e-mail e senha
- [ ] Validar campos obrigatórios antes de enviar a requisição
- [ ] Validar formato de e-mail no campo (ex: usuario@email.com)
- [ ] Exibir mensagem de erro caso o e-mail já esteja cadastrado
- [ ] Exibir mensagem de erro caso a senha tenha menos de 8 caracteres
- [ ] Após cadastro com sucesso, redirecionar para a página inicial logado
- [ ] Exibir feedback visual de carregamento enquanto aguarda resposta da API

#### Back-end / API
**Critérios de Aceitação:**
- [ ] Endpoint: `POST /api/users`
- [ ] Validar que todos os campos foram enviados (nome, e-mail, senha)
- [ ] Validar que o e-mail é único — retornar erro 409 se já existir
- [ ] Validar que a senha tem no mínimo 8 caracteres — retornar erro 400 se inválida
- [ ] Armazenar a senha criptografada (hash) no banco de dados
- [ ] Retornar status 201 com os dados do usuário criado (sem a senha)
- [ ] Retornar mensagens de erro claras e padronizadas no corpo da resposta

**Prioridade:** Alta
**Épico relacionado:** ÉPICO-01

---

### US-02: Login de usuário

**Como** usuário cadastrado,

**Quero** fazer login com meu e-mail e senha,

**Para que** eu possa acessar minha conta e minhas receitas.

#### Front-end
**Critérios de Aceitação:**
- [ ] Exibir formulário com os campos: e-mail e senha
- [ ] Validar campos obrigatórios antes de enviar a requisição
- [ ] Exibir mensagem de erro genérica para credenciais inválidas (sem especificar qual campo)
- [ ] Após login com sucesso, armazenar o token de autenticação (ex: localStorage ou cookie)
- [ ] Redirecionar para a página inicial autenticada após login com sucesso
- [ ] Exibir feedback visual de carregamento enquanto aguarda resposta da API

#### Back-end / API
**Critérios de Aceitação:**
- [ ] Endpoint: `POST /api/auth/login`
- [ ] Validar que e-mail e senha foram enviados
- [ ] Verificar se o e-mail existe no banco — retornar erro 401 se não existir
- [ ] Comparar a senha enviada com o hash armazenado — retornar erro 401 se inválida
- [ ] Retornar status 200 com token JWT válido em caso de sucesso
- [ ] O token deve ter tempo de expiração definido (ex: 24h)
- [ ] Não retornar a senha em nenhuma hipótese na resposta

**Prioridade:** Alta
**Épico relacionado:** ÉPICO-01

---

### US-03: Logout de usuário

**Como** usuário logado,

**Quero** sair da minha conta,

**Para que** minha sessão seja encerrada com segurança.

#### Front-end
**Critérios de Aceitação:**
- [ ] Exibir opção de logout visível para o usuário autenticado (ex: menu ou botão)
- [ ] Ao clicar em logout, remover o token de autenticação do armazenamento local
- [ ] Redirecionar para a página de login após o logout
- [ ] Após logout, páginas autenticadas não devem ser acessíveis sem novo login

#### Back-end / API
**Critérios de Aceitação:**
- [ ] Endpoint: `POST /api/auth/logout`
- [ ] Requisição deve conter o token JWT no header Authorization
- [ ] Invalidar o token no servidor (blacklist ou expiração imediata)
- [ ] Retornar status 200 confirmando o logout
- [ ] Requisições com token invalidado devem retornar erro 401

**Prioridade:** Alta
**Épico relacionado:** ÉPICO-01

---

### US-04: Exclusão de conta

**Como** usuário cadastrado,

**Quero** excluir minha conta permanentemente,

**Para que** meus dados sejam removidos da plataforma.

#### Front-end
**Critérios de Aceitação:**
- [ ] Exibir opção de exclusão de conta nas configurações do perfil
- [ ] Exibir modal de confirmação antes de executar a exclusão
- [ ] Após exclusão com sucesso, redirecionar para a página inicial deslogado
- [ ] Remover o token de autenticação do armazenamento local após exclusão
- [ ] Exibir mensagem de feedback confirmando que a conta foi excluída

#### Back-end / API
**Critérios de Aceitação:**
- [ ] Endpoint: `DELETE /api/users/:id`
- [ ] Requisição deve conter o token JWT no header Authorization
- [ ] Validar que o usuário autenticado só pode excluir a própria conta
- [ ] Excluir todas as receitas associadas ao usuário antes de excluir a conta
- [ ] Retornar status 200 ou 204 após exclusão bem-sucedida
- [ ] Retornar erro 403 se o usuário tentar excluir a conta de outro usuário
- [ ] Retornar erro 404 se o usuário não for encontrado

**Prioridade:** Alta
**Épico relacionado:** ÉPICO-01

---

## ÉPICO-02: Gestão de Receitas

---

### US-05: Cadastro de receita

**Como** usuário logado,

**Quero** cadastrar uma nova receita com título, ingredientes, modo de preparo e visibilidade,

**Para que** eu possa guardar e compartilhar minhas receitas na plataforma.

#### Front-end
**Critérios de Aceitação:**
- [ ] Exibir formulário com os campos: título, ingredientes, modo de preparo e visibilidade (pública/privada)
- [ ] O campo de visibilidade deve ser um seletor com as opções "Pública" e "Privada", padrão "Privada"
- [ ] Validar campos obrigatórios antes de enviar a requisição
- [ ] Após cadastro com sucesso, exibir mensagem de confirmação e redirecionar para a lista de receitas do usuário
- [ ] O formulário só deve ser acessível para usuários logados

#### Back-end / API
**Critérios de Aceitação:**
- [ ] Endpoint: `POST /api/recipes`
- [ ] Requisição deve conter o token JWT no header Authorization
- [ ] Validar que todos os campos obrigatórios foram enviados (título, ingredientes, modo de preparo, visibilidade)
- [ ] Associar a receita ao usuário autenticado automaticamente
- [ ] Aceitar visibilidade apenas com os valores: `public` ou `private`
- [ ] Retornar status 201 com os dados da receita criada
- [ ] Retornar erro 400 para campos inválidos ou ausentes
- [ ] Retornar erro 401 para requisições sem token válido

**Prioridade:** Alta
**Épico relacionado:** ÉPICO-02

---

### US-06: Edição de receita

**Como** usuário logado,

**Quero** editar uma receita que eu cadastrei,

**Para que** eu possa corrigir ou atualizar as informações.

#### Front-end
**Critérios de Aceitação:**
- [ ] Exibir botão de edição apenas nas receitas do próprio usuário
- [ ] Pré-preencher o formulário com os dados atuais da receita ao abrir a edição
- [ ] Todos os campos devem ser editáveis, incluindo a visibilidade
- [ ] Validar campos obrigatórios antes de enviar a requisição
- [ ] Após salvar com sucesso, exibir mensagem de confirmação e atualizar os dados na tela

#### Back-end / API
**Critérios de Aceitação:**
- [ ] Endpoint: `PUT /api/recipes/:id`
- [ ] Requisição deve conter o token JWT no header Authorization
- [ ] Validar que a receita pertence ao usuário autenticado — retornar erro 403 se não pertencer
- [ ] Retornar erro 404 se a receita não for encontrada
- [ ] Validar campos obrigatórios — retornar erro 400 se inválidos
- [ ] Retornar status 200 com os dados atualizados da receita

**Prioridade:** Alta
**Épico relacionado:** ÉPICO-02

---

### US-07: Exclusão de receita

**Como** usuário logado,

**Quero** excluir uma receita que eu cadastrei,

**Para que** ela não fique mais disponível na plataforma.

#### Front-end
**Critérios de Aceitação:**
- [ ] Exibir botão de exclusão apenas nas receitas do próprio usuário
- [ ] Exibir modal de confirmação antes de executar a exclusão
- [ ] Após exclusão com sucesso, remover a receita da listagem sem recarregar a página
- [ ] Exibir mensagem de feedback confirmando a exclusão

#### Back-end / API
**Critérios de Aceitação:**
- [ ] Endpoint: `DELETE /api/recipes/:id`
- [ ] Requisição deve conter o token JWT no header Authorization
- [ ] Validar que a receita pertence ao usuário autenticado — retornar erro 403 se não pertencer
- [ ] Retornar erro 404 se a receita não for encontrada
- [ ] Retornar status 200 ou 204 após exclusão bem-sucedida
- [ ] Após exclusão, qualquer acesso à receita via URL deve retornar erro 404

**Prioridade:** Média
**Épico relacionado:** ÉPICO-02

---

### US-08: Controle de visibilidade da receita

**Como** usuário logado,

**Quero** definir se minha receita é pública ou privada,

**Para que** eu controle quem pode visualizá-la.

#### Front-end
**Critérios de Aceitação:**
- [ ] Campo de visibilidade disponível no cadastro e na edição da receita
- [ ] Receitas privadas devem aparecer apenas na área do próprio usuário com indicação visual de "Privada"
- [ ] Receitas públicas devem aparecer nas listagens e buscas gerais
- [ ] Usuários não autenticados não devem ter acesso a receitas privadas

#### Back-end / API
**Critérios de Aceitação:**
- [ ] O campo `visibility` deve ser armazenado no banco com os valores `public` ou `private`
- [ ] Endpoint `GET /api/recipes` deve retornar apenas receitas com `visibility: public`
- [ ] Endpoint `GET /api/recipes/my` deve retornar todas as receitas do usuário autenticado (públicas e privadas)
- [ ] Tentativa de acesso a receita privada por outro usuário deve retornar erro 403
- [ ] Tentativa de acesso a receita privada por visitante não autenticado deve retornar erro 401

**Prioridade:** Alta
**Épico relacionado:** ÉPICO-02

---

## ÉPICO-03: Busca e Descoberta de Receitas

---

### US-09: Listagem de receitas públicas

**Como** usuário (logado ou visitante),

**Quero** ver uma listagem de receitas públicas cadastradas na plataforma,

**Para que** eu possa descobrir receitas de outros usuários.

#### Front-end
**Critérios de Aceitação:**
- [ ] Exibir listagem com: título da receita e nome do autor
- [ ] A listagem deve estar acessível para usuários logados e visitantes
- [ ] Exibir mensagem informativa caso não haja receitas públicas cadastradas
- [ ] Cada receita deve ter um link para a página de detalhe

#### Back-end / API
**Critérios de Aceitação:**
- [ ] Endpoint: `GET /api/recipes`
- [ ] Retornar apenas receitas com `visibility: public`
- [ ] Endpoint deve ser público — não requer token de autenticação
- [ ] Retornar status 200 com a lista de receitas (pode ser lista vazia)
- [ ] Cada item da lista deve conter: id, título, nome do autor

**Prioridade:** Alta
**Épico relacionado:** ÉPICO-03

---

### US-10: Busca de receitas por nome

**Como** usuário (logado ou visitante),

**Quero** buscar receitas públicas pelo nome,

**Para que** eu encontre receitas específicas rapidamente.

#### Front-end
**Critérios de Aceitação:**
- [ ] Exibir campo de busca visível na interface
- [ ] Enviar a busca ao pressionar Enter ou clicar no botão de buscar
- [ ] Exibir os resultados abaixo do campo de busca
- [ ] Exibir mensagem informativa caso nenhuma receita seja encontrada
- [ ] A busca deve funcionar para usuários logados e visitantes

#### Back-end / API
**Critérios de Aceitação:**
- [ ] Endpoint: `GET /api/recipes?search=termo`
- [ ] Filtrar receitas públicas cujo título contenha o termo pesquisado
- [ ] A busca não deve ser sensível a maiúsculas/minúsculas (case insensitive)
- [ ] Endpoint deve ser público — não requer token de autenticação
- [ ] Retornar status 200 com a lista de resultados (pode ser lista vazia)
- [ ] Retornar erro 400 se o parâmetro de busca for inválido

**Prioridade:** Alta
**Épico relacionado:** ÉPICO-03

---

### US-11: Visualização de receita pública

**Como** usuário (logado ou visitante),

**Quero** visualizar os detalhes de uma receita pública de outro usuário,

**Para que** eu possa ver os ingredientes e o modo de preparo completo.

#### Front-end
**Critérios de Aceitação:**
- [ ] Exibir página de detalhe com: título, autor, ingredientes e modo de preparo
- [ ] Exibir mensagem de erro caso a receita não exista ou seja privada
- [ ] A página deve ser acessível para usuários logados e visitantes (apenas receitas públicas)

#### Back-end / API
**Critérios de Aceitação:**
- [ ] Endpoint: `GET /api/recipes/:id`
- [ ] Retornar status 200 com todos os dados da receita se ela for pública
- [ ] Retornar erro 404 se a receita não existir
- [ ] Retornar erro 403 se a receita for privada e o solicitante não for o dono
- [ ] Retornar erro 401 se a receita for privada e o solicitante não estiver autenticado
- [ ] Endpoint público para receitas públicas — não requer token

**Prioridade:** Alta
**Épico relacionado:** ÉPICO-03
