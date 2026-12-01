# 📝 To-Do List — Gerenciador de Tarefas

Aplicação Full Stack desenvolvida para organizar tarefas, permitindo cadastrar, visualizar, editar, concluir e excluir atividades.

O projeto foi desenvolvido utilizando HTML, CSS, JavaScript, Node.js, Express e Supabase, com o Front-End e o Back-End hospedados em plataformas diferentes.

## 🚀 Tecnologias utilizadas

### Front-End
- HTML5 — estrutura da aplicação.
- CSS3 — estilização personalizada.
- JavaScript — lógica e interatividade.
- Tailwind CSS — auxílio na estilização e responsividade.

### Back-End
- Node.js — ambiente de execução JavaScript.
- Express — criação e gerenciamento da API.
- CORS — comunicação entre Front-End e Back-End.
- Dotenv — gerenciamento de variáveis de ambiente.
- Supabase — conexão e operações com o banco de dados.

### Hospedagem e versionamento
- GitHub — armazenamento e versionamento do código.
- Vercel — hospedagem do Front-End.
- Render — hospedagem do Back-End.
- Supabase — banco de dados PostgreSQL.

## ✨ Funcionalidades

- [x] Cadastrar novas tarefas.
- [x] Listar tarefas cadastradas.
- [x] Editar tarefas existentes.
- [x] Excluir tarefas.
- [x] Marcar tarefas como concluídas.
- [x] Reabrir tarefas concluídas.
- [x] Alternar entre modo claro e modo escuro.
- [x] Armazenar as tarefas no banco de dados.
- [x] Acessar a aplicação pela internet.

## 📁 Estrutura do projeto

```text
to-do-list/
│
├── lista-tarefas-backend/
│   ├── index.js
│   ├── package.json
│   └── package-lock.json
│
├── lista-tarefas-frontend/
│   ├── index.html
│   ├── style.css
│   └── script.js
│
└── .gitignore
```

## 🗄️ Banco de dados

O banco de dados foi desenvolvido no Supabase, utilizando uma tabela chamada `tarefas`.

A tabela possui os seguintes campos:

| Campo | Descrição |
|---|---|
| id | Identificador da tarefa |
| titulo | Título da tarefa |
| descricao | Descrição da tarefa |
| concluida | Indica se a tarefa foi concluída |
| created_at | Data de criação |

## 🔌 API — Rotas disponíveis

A API foi desenvolvida utilizando Node.js e Express.

| Método HTTP | Rota | Funcionalidade |
|---|---|---|
| GET | `/api/tarefas` | Listar tarefas |
| POST | `/api/tarefas` | Cadastrar tarefa |
| PUT | `/api/tarefas/:id` | Editar tarefa |
| DELETE | `/api/tarefas/:id` | Excluir tarefa |

## ⚙️ Como executar o projeto localmente

### 1. Pré-requisitos

- Node.js instalado.
- Git instalado (opcional, para clonar o repositório).
- Conta no Supabase.

### 2. Clonar o repositório

```bash
git clone https://github.com/Gabriel-DevFront/to-do-list.git
```

Entre na pasta do projeto:

```bash
cd to-do-list
```

### 3. Configurar o Back-End

Entre na pasta:

```bash
cd lista-tarefas-backend
```

Instale as dependências:

```bash
npm install
```

Crie um arquivo `.env` dentro da pasta `lista-tarefas-backend` com as seguintes variáveis:

```env
SUPABASE_URL=sua_url_do_supabase
SUPABASE_SECRET_KEY=sua_chave_secreta_do_supabase
```

Substitua os valores pelos dados do seu projeto Supabase. Não compartilhe nem publique esse arquivo.

### 4. Executar o servidor

Para iniciar o Back-End em modo de desenvolvimento:

```bash
npm run dev
```

A API ficará disponível localmente em:

```text
http://localhost:3000
```

### 5. Executar o Front-End

Abra a pasta `lista-tarefas-frontend` no Visual Studio Code e execute o arquivo `index.html` utilizando a extensão Live Server.

O Front-End utilizará o endereço da API configurado no arquivo `script.js`.

Para utilizar o Back-End localmente, altere temporariamente a constante `API_URL` para:

```javascript
const API_URL = 'http://localhost:3000/api/tarefas';
```

Para voltar a utilizar a versão publicada, restaure o endereço da API hospedada no Render.

## 🌐 Projeto publicado

- **Repositório GitHub:** https://github.com/Gabriel-DevFront/to-do-list
- **Front-End (Vercel):** https://to-do-list-lista-tarefas-frontend.vercel.app
- **Back-End (Render):** https://lista-tarefas-api-y6gu.onrender.com
