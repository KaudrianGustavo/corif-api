# Arquitetura

> Como o sistema é montado: infraestrutura, camadas internas da aplicação e o caminho de uma requisição. Para convenções de como o código é escrito, ver [engenharia-de-software/](../engenharia-de-software/README.md).

## 1. Infraestrutura (Docker)

```
Cliente (browser/app)
      │  HTTPS
      ▼
  nginx (corif_nginx)   ← TLS local, certs em docker/certs, expõe 127.0.0.10:80/443
      │  proxy_pass / fastcgi
      ▼
  api (corif_api)       ← PHP-FPM, Laravel 13, PHP 8.3
      │
      ▼
  mysql (corif_mysql)   ← MySQL 8.0, volume corif_mysql_data
```

- Orquestrado por `docker-compose.yml`, 3 serviços na rede `corif_network`.
- `api` só sobe depois que `mysql` está saudável (`depends_on: condition: service_healthy`, via `mysqladmin ping`).
- Configuração do nginx em `docker/nginx/default.conf`; certificados locais em `docker/certs/`.
- `mysql` publica a porta `3306` em `127.0.0.1` (`docker-compose.yml`), para permitir acesso via cliente de banco externo (ex.: HeidiSQL) durante o desenvolvimento local. Credenciais em `.env` (`DB_USERNAME`/`DB_PASSWORD` para o usuário de aplicação, `DB_ROOT_PASSWORD` para root).

**Ponto em aberto**: `.env.example` (o template versionado) ainda aponta `DB_CONNECTION=sqlite` por padrão, herdado do skeleton do Laravel — o `.env` real de desenvolvimento já usa MySQL corretamente. Vale atualizar o `.env.example` para refletir MySQL como padrão do projeto, já que é o ambiente que o `docker-compose.yml` espera.

## 2. Estrutura de pastas

Estrutura padrão do Laravel, com o que já está em uso destacado:

```
app/
  Http/
    Controllers/
      Api/          ← controllers de endpoints de negócio (HealthController, AuthController, CursoController)
      OpenApi/       ← metadados globais do Swagger (OpenApiSpec.php)
    Requests/        ← Form Requests (validação) — ex.: StoreCursoRequest
    Resources/       ← API Resources (formatação de saída) — ainda não usado (endpoints devolvem Model cru — ver pendência em contratos-api/curso.md)
    Middleware/       ← ex.: EnsureUserHasRole (alias `role`, checa `tipo_user`)
  Models/            ← Eloquent Models (User — tabela `usuarios`, Curso)
  Services/          ← regra de negócio complexa — ex.: CursoService (cria Curso + vincula criador como Gestor em transação)
  Providers/
routes/
  api.php            ← todas as rotas de API
database/
  migrations/
  factories/
  seeders/
config/
  l5-swagger.php     ← configuração da documentação OpenAPI
docker/
  nginx/, certs/
```

## 3. Camadas da aplicação

Fluxo esperado para uma requisição de negócio:

```
Route (routes/api.php)
  → Middleware (auth:sanctum + role:N,M, quando a rota exige — ver EnsureUserHasRole)
  → Controller           (orquestra, não decide regra de negócio)
    → Form Request        (valida e autoriza a entrada)
    → Service              (regra de negócio, SE houver complexidade real)
    → Model / Eloquent      (persistência e regras de dados)
  → API Resource          (formata a saída — ainda não adotado, ver seção 4)
  → Response JSON
```

Regra prática: **não crie uma camada antes dela ser necessária.** Um CRUD trivial pode ir direto de Controller para Model. Uma camada de Service só se justifica quando há regra de negócio que não é responsabilidade nem do Controller (orquestração) nem do Model (dados).

- **Middleware de papel** (`role`, alias em [bootstrap/app.php](../../bootstrap/app.php) para [EnsureUserHasRole](../../app/Http/Middleware/EnsureUserHasRole.php)): recebe os valores de `tipo_user` aceitos como parâmetros (ex.: `role:0` só Admin, `role:0,1` Admin ou Gestor — ver [entidades/#2](../entidades/README.md#2-papéis-atores-do-sistema)) e retorna `403` se o usuário autenticado não estiver na lista.

## 4. Ciclo de vida de uma requisição — hoje

Fluxos reais implementados hoje:

- **`GET /api/ping`** — sem Middleware/Form Request/Service: `HealthController::ping()` responde diretamente, sem tocar banco, por design (healthcheck não deve depender de infraestrutura externa).
- **`POST /api/login`, `POST /api/logout`, `POST /api/registrar/aluno`, `POST /api/registrar/gestores`** — Controller (`AuthController`) faz validação inline (`$request->validate()`) e fala direto com o Model `User`, sem Form Request nem Service — aceitável dado o volume de regras por endpoint (ver [engenharia-de-software/#4](../engenharia-de-software/README.md#4-estilo-de-código)), mas é a exceção, não o padrão a copiar.
- **`POST /api/cursos`** — primeiro fluxo a passar pelas camadas completas: Middleware (`auth:sanctum` + `role:0,1`) → `StoreCursoRequest` (valida) → `CursoController` (orquestra) → `CursoService::criar()` (cria o Curso e vincula o criador como Gestor, em uma transação) → Model. **Ainda sem API Resource** — a resposta devolve o Model `Curso` cru (ver pendência em [contratos-api/curso.md](../contratos-api/curso.md)).

Detalhamento completo de cada endpoint em [contratos-api/](../contratos-api/README.md).

## 5. Decisões de arquitetura em aberto

Registrar aqui decisões pendentes até serem resolvidas (e mover para "decididas" quando fechadas):

- **Formato de resposta padrão da API** (envelope de sucesso/erro) — ver [contratos-api/](../contratos-api/README.md).
- **Versionamento de rotas** (`/api/v1/...` ou não) — ainda não decidido; avaliar antes do primeiro consumidor externo.
- **`.env.example` desatualizado** (aponta sqlite, projeto usa MySQL) — ver seção 1.
- **API Resources**: nenhum endpoint usa ainda — todos devolvem Model/array cru. Primeiro caso a resolver isso deve calibrar o padrão do projeto (ver pendência em [contratos-api/curso.md](../contratos-api/curso.md)).
