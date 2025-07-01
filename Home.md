# Projeto Sistema Escolar

Sistema Escolar desenvolvido em Node.js com Express, PostgreSQL, Sequelize e Docker, com arquitetura MVC. 
O objetivo é gerenciar informações de alunos, professores, turmas, frequência, avaliações, refeições e comunicados.

## Funcionalidades

- Cadastro e listagem de alunos, professores, responsáveis e turmas
- Controle de frequência dos alunos
- Registro de avaliações e notas
- Gerenciamento de refeições
- Envio e consulta de comunicados e ocorrências
- API RESTful documentada
- Deploy com Docker e NGINX

## Estrutura do Projeto
```
.
├── app/
│   ├── controllers/         # Lógica dos controladores da aplicação
│   ├── models/              # Definição dos modelos Sequelize
│   └── services/            # Lógica de negócio e serviços auxiliares
├── bootstrap/               # Arquivos de inicialização do projeto
├── config/                  # Configurações gerais (ex: banco de dados)
├── docker/
│   ├── nginx/               # Configurações do NGINX
│   ├── node/                # Configurações do container Node.js
│   └── postgres/            # Configurações do container PostgreSQL
├── docs/                    # Documentação do projeto
├── migrations/              # Arquivos de migração do banco de dados
├── public/                  # Arquivos públicos (ex: assets)
├── routes/                  # Definição das rotas da API
├── tests/                   # Testes automatizados
├── server.js                # Arquivo principal do servidor
├── docker-compose.yml       # Orquestração dos containers
├── .env.example             # Exemplo de variáveis de ambiente
└── readme.md                # Documentação do projeto
```
## Como rodar o projeto

1. Clonar o repositório:

   ```sh
   git clone https://github.com/mafetrega/Projeto_ADS.git
   ```

2. Entrar na pasta do projeto:

   ```sh
   cd Projeto_ADS
   ```

3. Criar o arquivo `.env` na raiz do projeto copiando o `.env.example`:

   > No Windows:

   ```sh
   copy .env.example .env
   ```

   > No Linux:

   ```sh
   cp .env.example .env
   ```

4. Abra o Projeto no VS Code

   ```sh
   code .
   ```

5. Abrir o arquivo `.env` recém criado e preencher os campos abaixo:

   ```env
   POSTGRES_HOST=postgres_host
   POSTGRES_PORT=5432
   POSTGRES_USER=meu_usuario
   POSTGRES_PASSWORD=minha_senha
   POSTGRES_DB=Sistema_Escolar
   ```

6. Instalar as dependências:

   ```sh
   npm install
   ```

7. Subir a aplicação com Docker Compose:

   > Docker Compose tradicional:

   ```sh
   docker-compose up --build
   ```

   > Docker Compose moderno:

   ```sh
   docker compose up --build
   ```

8. **Acesse a aplicação**  
   - (http://localhost:8080)
## Tecnologias Utilizadas

- Node.js
- Express
- PostgreSQL
- Sequelize
- Docker & Docker Compose
- NGINX
- Swagger (documentação da API)

## [Banco de Dados](Banco-de-Dados)
![](https://github.com/mafetrega/Projeto_ADS/blob/main/docs/mer.png)

## Controllers
* [Controller Alunos](Controllers#controller-alunos)
* [Controller Responsáveis](Controllers#controller-responsaveis)
* [Controller Professores](Controllers#controller-professores)
* [Controller Turma](Controllers#controller-turma)
* [Controller Frequencia](Controllers#controller-frequencia)
* [Controller Avaliações](Controllers#controller-avaliacoes)
* [Controller Refeições](Controllers#controller-refeicoes)
* [Controller Comunicados](Controllers#controller-comunicados)

## Models
* [Model Alunos](Models#model-alunos)
* [Model Responsáveis](Models#model-responsaveis)
* [Model Professores](Models#model-professores)
* [Model Turma](Models#model-turma)
* [Model Frequencia](Models#model-frequencia)
* [Model Avaliações](Models#model-avaliacoes)
* [Model Refeições](Models#model-refeicoes)
* [Model Comunicados](Models#model-comunicados)

## Rotas
* [Rotas Alunos](Rotas#rotas-alunos)
* [Rotas Responsáveis](Rotas#rotas-responsaveis)
* [Rotas Professores](Rotas#rotas-professores)
* [Rotas Turma](Rotas#rotas-turma)
* [Rotas Frequencia](Rotas#rotas-frequencia)
* [Rotas Avaliações](Rotas#rotas-avaliacoes)
* [Rotas Refeições](Rotas#rotas-refeicoes)
* [Rotas Comunicados](Rotas#rotas-comunicados)

## Autores

- Guilherme Almeida Silva - 6324521
- Jefter Alves - 6424502
- Lucas Gabriel - 6324507
- Maria Fernanda Trega - 6324656
- Tais Gomes - 6324004

---