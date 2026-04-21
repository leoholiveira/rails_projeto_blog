# Blog com Ruby on Rails

Aplicacao web de blog desenvolvida com Ruby on Rails.

O projeto inclui:
- uma pagina publica com o ultimo artigo publicado;
- uma area administrativa para criar, editar, listar e remover artigos;
- persistencia em PostgreSQL;
- suporte a views HTML e respostas JSON na area de posts.

## Tecnologias utilizadas

- Ruby `3.4.4`
- Rails `8.0.5`
- PostgreSQL
- Puma
- Hotwire (`turbo-rails` e `stimulus-rails`)
- Importmap
- Jbuilder
- Docker (Dockerfile multi-stage)

## Requisitos

Para executar o projeto, precisa de:
- Docker
- Imagem base Ruby compativel com a versao do projeto
- PostgreSQL disponivel no ambiente onde a app corre

> Nota: o fluxo recomendado para este projeto e executar dentro de container.

## Como executar (Docker)

### 1) Construir a imagem

```bash
docker build -t rails-blog .
```

### 2) Iniciar a aplicacao

```bash
docker run --rm -it -p 3000:3000 \
  -e RAILS_ENV=development \
  -e BLOG_DATABASE_PASSWORD=danilo \
  rails-blog
```

Por omissao, o container:
- inicia em `./bin/rails server`;
- executa `db:prepare` no arranque atraves de `bin/docker-entrypoint`.

## Base de dados

O projeto usa PostgreSQL com a tabela `posts` contendo:
- `title` (string, limite 150)
- `body` (text)
- `published_date` (datetime)
- `created_at` e `updated_at`

Configuracao atual em `config/database.yml`:
- desenvolvimento: base `blog_development`
- teste: base `blog_test`
- producao: base `blog_production`

## Funcionalidades principais

- **Pagina publica**: rota raiz (`/`) apresenta o post mais recente ja publicado.
- **Administracao**: CRUD de posts em `/admin/posts`.
- **Suporte JSON**: endpoints de posts com templates Jbuilder.

## Rotas principais

- `GET /` -> `blog#index`
- `GET /admin` -> `posts#index`
- `resources :posts` dentro de `/admin`

## Executar testes

Dentro do ambiente onde Ruby/Rails estiver disponivel (ex.: container):

```bash
bin/rails test
```

## Estrutura relevante

- `app/controllers/blog_controller.rb` - logica da pagina publica
- `app/controllers/posts_controller.rb` - CRUD de posts
- `app/models/post.rb` - modelo de dominio
- `config/routes.rb` - definicao de rotas
- `Dockerfile` - build e runtime da aplicacao

## Melhorias sugeridas

- adicionar autenticacao para a area administrativa;
- validar campos do modelo `Post`;
- introduzir seeds de dados de exemplo;
- adicionar `docker-compose.yml` para facilitar a execucao com PostgreSQL.
