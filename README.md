# Todo List API

Backend do **ToDo List** — projeto do curso *Desenvolvedor Full Stack* (SENAC MG).
API REST em **FastAPI** com cadastro, login por **token JWT**, tarefas por usuário, números do Painel e análises da página Analytics (calculadas com **pandas**).

- Documentação interativa (Swagger): `http://localhost:8000/docs`
- Banco: **SQLite** (local, zero configuração) ou **PostgreSQL no Render**

---

## 1. O que é o projeto e como ele é organizado

Cada pessoa cria uma conta, entra no sistema e gerencia **as próprias tarefas** (título, prioridade, prazo, status). Uma pessoa nunca enxerga nem altera a tarefa de outra.

O código é dividido em **camadas**. Cada camada só conversa com a de baixo:

```
HTTP  ──►  api/routers  ──►  services  ──►  repositories  ──►  banco
              │                 │                │
              └── schemas       └── models ◄─────┘
                 (JSON)         (entidades e regras)
```

| Pasta | Responsabilidade |
|---|---|
| `app/main.py` | Cria o app, registra as rotas, configura o CORS e traduz erros em respostas HTTP |
| `app/api/` | **Rotas** (`routers/`) e montagem das dependências (`dependencies.py`). A rota só traduz HTTP em chamada de serviço |
| `app/services/` | **Regras de uso**: cadastro, login, tarefas, resumo e análises. Não conhece HTTP |
| `app/repositories/` | **Acesso ao banco**: consultas, filtros, ordenação e paginação |
| `app/models/` | **Entidades** `Usuario` e `Tarefa`, com as regras de negócio dentro delas |
| `app/schemas/` | **Contrato JSON** de entrada e saída (Pydantic), com tradução `snake_case` ↔ `camelCase` |
| `app/core/` | Configuração (`.env`), segurança (bcrypt e JWT), exceções de domínio e datas |
| `app/db/` | Engine, sessão e criação das tabelas |

**Regras de negócio principais**

- **RN-01** — não existem dois usuários com o mesmo e-mail (o e-mail é normalizado: minúsculas, sem espaços).
- **RN-02** — toda tarefa nasce **pendente** e sem data de conclusão.
- **RN-03** — concluir uma tarefa grava `concluidoEm`; reabri-la apaga essa data. O status só muda por esses dois métodos da entidade.
- **RN-05** — a senha nunca é guardada: só o hash bcrypt. Nenhuma resposta da API contém senha ou hash.

---

## 2. Pré-requisitos e instalação

**Pré-requisitos**

- Python **3.11 ou superior** (o projeto foi desenvolvido com 3.13)
- Git
- *(opcional)* uma conta no [Render](https://render.com) se quiser usar PostgreSQL

**Instalação**

```bash
git clone <url-do-repositorio>
cd Todo-List-backend

# 1. ambiente virtual
python -m venv venv
venv\Scripts\activate          # Windows
# source venv/bin/activate     # Linux / macOS

# 2. dependências (versões fixadas em requirements.txt)
pip install -r requirements.txt

# 3. configuração
copy .env.example .env         # Windows
# cp .env.example .env         # Linux / macOS
```

Depois abra o `.env` e preencha (veja a seção 3). Para rodar:

```bash
uvicorn app.main:app --reload
```

A API sobe em `http://localhost:8000`. Abra `/docs` para testar as rotas.
As tabelas são criadas sozinhas na primeira subida.

---

## 3. Os dois caminhos de banco

No `.env`, deixe **apenas uma** linha `DATABASE_URL` ativa.

### Caminho 1 — SQLite (local)

```env
DATABASE_URL=sqlite:///./todo_list.db
```

Cria o arquivo `todo_list.db` na primeira execução. Não instala nem configura nada. Bom para começar e para desenvolver.

### Caminho 2 — PostgreSQL no Render

1. No Render, crie o banco e copie a **External Database URL** (*seu banco → Connections*).
2. Faça **duas mudanças** nela:
   - troque o início `postgresql://` por `postgresql+psycopg://`
   - acrescente `?sslmode=require` no final

```env
DATABASE_URL=postgresql+psycopg://USUARIO:SENHA@HOST.oregon-postgres.render.com/BANCO?sslmode=require
```

### Demais variáveis do `.env`

| Variável | Para que serve | Padrão |
|---|---|---|
| `JWT_SECRET` | Segredo que assina os tokens. **Mínimo 32 caracteres**, diferente em cada instalação. A API não sobe sem ele | — |
| `JWT_EXPIRA_MINUTOS` | Por quanto tempo um login continua valendo | `120` |
| `CORS_ORIGINS` | Endereços do front-end autorizados, separados por vírgula | `http://localhost:5173,http://127.0.0.1:5173` |

Gerar um `JWT_SECRET`:

```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

> O `.env` **nunca** vai para o git (já está no `.gitignore`). Use o `.env.example` como modelo.

---

## 4. Autenticação

1. **Crie a conta:** `POST /usuarios` (o cadastro não faz login sozinho).
2. **Entre:** `POST /usuarios/login` com e-mail e senha. A resposta traz o `accessToken`.
3. **Envie o token** em toda rota protegida, no cabeçalho:

```
Authorization: Bearer <accessToken>
```

No `/docs`: clique em **Authorize** e cole o `accessToken`.

- O token é um JWT assinado com HS256 e expira conforme `JWT_EXPIRA_MINUTOS`.
- Sem token, token inválido ou expirado → **401** (com o cabeçalho `WWW-Authenticate: Bearer`).
- Tentar acessar tarefa de outra pessoa → **403**.

---

## 5. Endpoints

São **11 endpoints**. Rotas com 🔒 exigem token.

| Método | Rota | O que faz | Sucesso | Erros |
|---|---|---|---|---|
| GET | `/` | Confirma que a API está no ar | 200 | — |
| POST | `/usuarios` | Cadastra usuário | 201 | 409 e-mail já cadastrado · 422 |
| POST | `/usuarios/login` | Entra e recebe o token | 200 | 401 credenciais incorretas · 422 |
| GET 🔒 | `/usuarios/me` | Dados de quem é dono do token | 200 | 401 |
| POST 🔒 | `/tasks` | Cria tarefa (nasce pendente) | 201 | 401 · 422 |
| GET 🔒 | `/tasks` | Lista as tarefas do usuário, com filtros, ordenação e paginação | 200 | 401 · 422 |
| GET 🔒 | `/tasks/resumo` | Números do Painel | 200 | 401 |
| GET 🔒 | `/tasks/analytics` | Análises da página Analytics (pandas) | 200 | 401 · 422 |
| GET 🔒 | `/tasks/{id}` | Consulta uma tarefa | 200 | 401 · 403 · 404 |
| PATCH 🔒 | `/tasks/{id}` | Atualização parcial | 200 | 401 · 403 · 404 · 422 |
| DELETE 🔒 | `/tasks/{id}` | Remove definitivamente | 204 | 401 · 403 · 404 |

### Parâmetros de `GET /tasks`

| Parâmetro | Valores | Padrão |
|---|---|---|
| `status` | `pendente`, `concluida` | todos |
| `prioridade` | `baixa`, `media`, `alta`, `urgente` | todas |
| `prazoAte` | data `AAAA-MM-DD` — só tarefas com prazo até essa data | — |
| `busca` | texto contido no título (sem diferenciar maiúsculas) | — |
| `ordenarPor` | `criadoEm`, `prazo`, `prioridade` | `criadoEm` |
| `ordem` | `asc`, `desc` | `desc` |
| `limit` | 1 a 1000 | `100` |
| `offset` | 0 ou mais | `0` |

O **total** de tarefas que atendem ao filtro (antes de `limit`/`offset`) vem no cabeçalho **`X-Total-Count`** da resposta.

`GET /tasks/analytics` aceita `dias` (1 a 90, padrão 7): o tamanho da janela de "concluídas por dia".

---

## 6. O contrato JSON

Todos os campos saem e entram em **camelCase**. Datas são `AAAA-MM-DD`; data e hora saem sempre em UTC.

**Cadastro** — `POST /usuarios`

```json
{ "nome": "Ana", "email": "ana@exemplo.com", "senha": "123456" }
```
`nome`: 1 a 120 caracteres · `senha`: mínimo 6 caracteres e no máximo 72 *bytes* (limite do bcrypt).

**Login** — `POST /usuarios/login` → resposta

```json
{
  "accessToken": "eyJhbGciOi...",
  "tokenType": "bearer",
  "expiraEm": "2026-11-27T18:00:00Z",
  "usuario": { "id": 1, "nome": "Ana", "email": "ana@exemplo.com", "criadoEm": "2026-11-27T16:00:00Z" }
}
```

**Criar tarefa** — `POST /tasks`

```json
{ "titulo": "Estudar FastAPI", "prioridade": "alta", "prazo": "2026-12-05" }
```
`titulo`: 1 a 200 caracteres · `prioridade` (opcional, padrão `media`) · `prazo` (opcional).

**Tarefa** (resposta de todas as rotas de tarefa)

```json
{
  "id": 1,
  "usuarioId": 1,
  "titulo": "Estudar FastAPI",
  "status": "pendente",
  "prioridade": "alta",
  "prazo": "2026-12-05",
  "criadoEm": "2026-11-27T16:00:00Z",
  "atualizadoEm": "2026-11-27T16:00:00Z",
  "concluidoEm": null
}
```

**Atualizar** — `PATCH /tasks/{id}`: envie só o que mudou (`titulo`, `status`, `prioridade`, `prazo`). Enviar `"prazo": null` remove o prazo.

**Resumo** — `GET /tasks/resumo`

```json
{ "total": 10, "pendentes": 6, "concluidas": 4, "atrasadas": 2 }
```
`atrasadas` = pendentes com prazo anterior a hoje.

**Erros** — sempre com `detail` em **texto, em português**. Erros 422 trazem também a lista `errors`:

```json
{
  "detail": "O campo 'titulo' é obrigatório.",
  "errors": [{ "campo": "titulo", "mensagem": "O campo 'titulo' é obrigatório." }]
}
```

| Código | Quando |
|---|---|
| 401 | sem token, token inválido/expirado ou e-mail/senha incorretos |
| 403 | a tarefa pertence a outro usuário |
| 404 | tarefa não encontrada |
| 409 | e-mail já cadastrado |
| 422 | dado inválido (campo faltando, valor fora da lista, data mal formada…) |

---

## 7. Análises (Analytics)

`GET /tasks/analytics` devolve, calculado com pandas sobre as tarefas do usuário logado:

| Campo | Significado |
|---|---|
| `total`, `concluidas` | contagens gerais |
| `taxaConclusao` | % de concluídas (0 a 100) |
| `concluidasNaJanela` | soma de `concluidasPorDia` |
| `concluidasPorDia` | lista `{dia, quantidade}` dos últimos `dias` dias, incluindo dias com zero |
| `pendentesPorPrioridade` | pendentes por prioridade, da mais urgente à menor |
| `tempoMedioConclusaoDias` | média de dias entre criar e concluir; `null` se nada foi concluído |
| `concluidasPorDiaDaSemana` | conclusões de todo o histórico, de `seg` a `dom` |
| `percentualNoPrazo` | das concluídas que tinham prazo, % concluídas até o prazo; `null` se nenhuma tinha prazo |

Os dias são agrupados no fuso do servidor.

---

## 8. Integração com o front-end

O front-end (React, em `http://localhost:5173`) já está autorizado no CORS. Cada função da tela passa a chamar a API assim:

| Função do front | Endpoint |
|---|---|
| Criar conta | `POST /usuarios` |
| Entrar (login) | `POST /usuarios/login` — guardar o `accessToken` |
| Carregar o usuário logado | `GET /usuarios/me` |
| Painel (cartões de totais) | `GET /tasks/resumo` |
| Lista de tarefas (filtros, busca, ordenação, paginação) | `GET /tasks` — total em `X-Total-Count` |
| Nova tarefa | `POST /tasks` |
| Editar título, prioridade ou prazo | `PATCH /tasks/{id}` |
| Concluir / reabrir tarefa | `PATCH /tasks/{id}` com `{"status": "concluida"}` ou `{"status": "pendente"}` |
| Excluir tarefa | `DELETE /tasks/{id}` |
| Página Analytics | `GET /tasks/analytics?dias=7` |

Toda chamada protegida leva `Authorization: Bearer <accessToken>`.

---

## 9. Limitações conhecidas

O que o projeto **ainda não faz**:

- **Sem logout no servidor nem renovação de token:** o token vale até expirar (padrão 2 horas). Depois disso é preciso entrar de novo.
- **Sem recuperação de senha**, verificação de e-mail, edição ou exclusão de conta.
- **Sem migrações de banco (Alembic):** as tabelas são criadas na subida, mas mudanças futuras nas colunas **não** são aplicadas em um banco já existente.
- **Sem limite de tentativas de login** (nada contra tentativa repetida de senha).
- **Sem testes automatizados no repositório:** `pytest` e `httpx` estão no `requirements.txt`, mas a suíte ainda não foi escrita.
- **Datas "de hoje" usam o fuso do servidor** (atrasadas, janela de `concluidasPorDia`, dia da semana), não o fuso de cada usuário.
- **Analytics recalculado a cada chamada**, lendo todas as tarefas do usuário — adequado para volume pequeno, sem cache.
- **Sem configuração de publicação da API:** só o banco tem caminho para o Render; a API roda localmente.
- **Origens do CORS** vêm só do `.env`; o padrão cobre apenas o ambiente local do front.

---

## 10. Os 14 dias

Um commit por dia de curso. Os dias 3 e 6 não têm commit próprio no histórico.

| Dia | O que foi construído |
|---|---|
| 1 | Base do projeto: app FastAPI, rota raiz `GET /` e organização em pastas |
| 2 | Cadastro de usuário: e-mail único, erros em português |
| 3 | *(sem commit próprio — preencha conforme o manual)* |
| 4 | Login com token JWT |
| 5 | Identificação do usuário pelo token e `GET /usuarios/me` |
| 6 | *(sem commit próprio — preencha conforme o manual)* |
| 7 | Criar tarefas para o usuário logado |
| 8 | Criar tarefas — continuação |
| 9 | Consultar, editar e excluir tarefas, com checagem de dono (403) |
| 10 | Filtrar tarefas por status, prioridade, prazo e texto |
| 11 | Ordenar e paginar a listagem; CORS para o front-end |
| 12 | Números do Painel (`/tasks/resumo`) |
| 13 | Análises da página Analytics com pandas |
| 14 | Insights de produtividade, README e entrega do projeto |