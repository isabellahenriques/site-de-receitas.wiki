graph TD
    %% Estilos Gerais
    classDef epic fill:#f9f,stroke:#333,stroke-width:2px;
    classDef success fill:#d4edda,stroke:#28a745,color:#155724;
    classDef failure fill:#f8d7da,stroke:#dc3545,color:#721c24;

    %% ÉPICO 01
    subgraph E1 ["ÉPICO-01: GESTÃO DE CONTA"]
        direction TB
        US01["US-01: Cadastro (POST /users)"] --> CT01["✅ CT-01: 201 (Sucesso)"]
        US01 --> CT02["❌ CT-02: 409 (E-mail duplicado)"]
        US01 --> CT03["❌ CT-03-07: 400 (Campos inválidos/ausentes)"]

        US02["US-02: Login (POST /auth/login)"] --> CT08["✅ CT-08: 200 (Token JWT)"]
        US02 --> CT09["❌ CT-09-10: 401 (Credenciais inválidas)"]
        US02 --> CT11["❌ CT-11-12: 400 (Body incompleto)"]

        US03["US-03: Logout (POST /auth/logout)"] --> CT13["✅ CT-13: 200 (Token invalidado)"]
        US03 --> CT14["❌ CT-14-15: 401 (Token ausente/inválido)"]

        US04["US-04: Exclusão (DELETE /users/:id)"] --> CT16["✅ CT-16: 200/204 (Sucesso)"]
        US04 --> CT17["❌ CT-17: 403 (Acesso negado)"]
    end

    %% ÉPICO 02
    subgraph E2 ["ÉPICO-02: GESTÃO DE RECEITAS"]
        direction TB
        US05["US-05: Cadastro (POST /recipes)"] --> CT20["✅ CT-20-21: 201 (Pública/Privada)"]
        US05 --> CT22["❌ CT-22: 401 (Sem token)"]
        US05 --> CT24["❌ CT-24: 400 (Visibilidade inválida)"]

        US06["US-06: Edição (PUT /recipes/:id)"] --> CT25["✅ CT-25: 200 (Sucesso)"]
        US06 --> CT26["❌ CT-26: 403 (Editar alheia)"]

        US07["US-07: Exclusão (DELETE /recipes/:id)"] --> CT30["✅ CT-30: 200/204 (Removida)"]
        US07 --> CT31["❌ CT-31: 403 (Excluir alheia)"]

        US08["US-08: Visibilidade"] --> CT35["✅ CT-35: 200 (Privada oculta)"]
        US08 --> CT38["✅ CT-38: 200 (Ver 'Minhas Receitas')"]
    end

    %% ÉPICO 03
    subgraph E3 ["ÉPICO-03: BUSCA E DESCOBERTA"]
        direction TB
        US09["US-09: Listagem (GET /recipes)"] --> CT39["✅ CT-39: 200 (Apenas Públicas)"]
        US09 --> CT41["✅ CT-41: 200 (Sem login OK)"]

        US10["US-10: Busca (GET /recipes?search)"] --> CT42["✅ CT-42: 200 (Resultados)"]
        US10 --> CT43["✅ CT-43: 200 (Case Insensitive)"]

        US11["US-11: Visualização (GET /recipes/:id)"] --> CT46["✅ CT-46/48: 200 (Detalhes OK)"]
        US11 --> CT49["✅ CT-49: 200 (Dono vê privada)"]
    end

    %% Aplicação de Estilos
    class E1,E2,E3 epic;