# Curso

> Contrato dos endpoints de gestão de Curso. Visão geral de convenções (códigos HTTP, envelope de resposta) em [contratos-api/README.md](README.md). Significado de negócio da entidade em [entidades/#4](../entidades/README.md#4-entidades).

## Visão geral

Primeiro recurso do domínio pedagógico implementado, e o primeiro fluxo do projeto a seguir a camada completa descrita em [arquitetura/#3](../arquitetura/README.md#3-camadas-da-aplicação): Controller → Form Request → Service → Model.

- **Controller**: [CursoController.php](../../app/Http/Controllers/Api/CursoController.php)
- **Form Request**: [StoreCursoRequest.php](../../app/Http/Requests/StoreCursoRequest.php)
- **Service**: [CursoService.php](../../app/Services/CursoService.php)
- **Model**: [Curso.php](../../app/Models/Curso.php)
- **Tabelas**: `cursos`, `curso_gestor` (pivot) — ver [migrations/#4](../migrations/README.md#4-estado-atual-do-schema).

## `POST /api/cursos`

- **Autenticação**: obrigatória — middleware `auth:sanctum` + `role:0,1` (Admin ou Gestor).
- **Request body**:
  ```json
  {
    "titulo": "Título do curso",
    "descricao": "Descrição opcional do curso"
  }
  ```
  Validação: `titulo` obrigatório, string, até 255 caracteres; `descricao` opcional (`nullable`), string.
- **Efeito**: cria o `Curso` (com `publicado = false` por padrão — todo curso nasce como rascunho) e, na mesma transação de banco (`DB::transaction`), vincula quem fez a requisição como Gestor daquele curso na tabela pivot `curso_gestor`, com `criador = true`.
- **Response 201**: o `Curso` criado, serializado cru (sem API Resource ainda):
  ```json
  {
    "id": 1,
    "titulo": "Título do curso",
    "descricao": "Descrição opcional do curso",
    "publicado": false,
    "updated_at": "...",
    "created_at": "..."
  }
  ```
  Note que a resposta **não inclui** a relação `gestores` nem o vínculo `criador` — para confirmar o vínculo é preciso consultar o curso separadamente.
- **Response 401**: sem token válido no header.
- **Response 403**: token válido, mas de um usuário que não é Admin nem Gestor (`tipo_user` fora de `[0, 1]`) — mensagem `{ "message": "Acesso negado." }`, retornada pelo middleware [EnsureUserHasRole](../../app/Http/Middleware/EnsureUserHasRole.php).
- **Response 422**: `titulo` ausente ou `descricao` em formato inválido — formato padrão de validação do Laravel.

## Pendências observadas

- **Sem documentação OpenAPI ainda**: `CursoController` não tem os atributos `#[OA\...]` (mesma pendência do `AuthController` — ver [auth.md](auth.md#pendências-observadas)).
- **Sem endpoints de leitura/edição**: só `POST /api/cursos` (criar) existe hoje. Listar, exibir, atualizar e publicar um Curso ainda não têm rota.
- **Resposta crua do Model**: o Controller devolve `$curso` diretamente (`response()->json($curso, 201)`), sem um API Resource — ver decisão pendente de envelope de resposta em [contratos-api/#2](README.md#2-convenções-de-contrato-a-decidir-e-fixar-aqui).
- **Adicionar Gestor extra a um Curso existente**: ainda não implementado — hoje só quem cria o curso vira Gestor (`criador = true`); não há endpoint para um Gestor adicionar outro Gestor ao mesmo curso.
