Este banco de dados foi projetado para o Sistema Escolar, utilizando PostgreSQL. 
Ele armazena informações essenciais para o gerenciamento de alunos, professores, turmas, frequência, avaliações, refeições e comunicados.

#Tabelas

## 1. responsaveis
Armazena os responsáveis pelos alunos.
- **responsavel_id** (PK)
- nome
- parentesco
- telefone
- email
- endereco
- observacoes

### Queries
```SQL
-- SELECT todos
SELECT * FROM responsaveis;

-- SELECT por ID
SELECT * FROM responsaveis WHERE responsavel_id = 1;

-- INSERT
INSERT INTO responsaveis (nome, parentesco, telefone, email, endereco, observacoes)
VALUES ('João Silva', 'Pai', '11999999999', 'joao@email.com', 'Rua A, 123', 'Nenhuma');

-- UPDATE
UPDATE responsaveis
SET telefone = '11988888888'
WHERE responsavel_id = 1;

-- DELETE
DELETE FROM responsaveis
WHERE responsavel_id = 1;

```

## 2. professores
Armazena os professores da escola.
- **professor_id** (PK)
- nome
- data_nascimento
- sexo
- endereco
- telefone
- email
- formacao
- data_admissao
- observacoes

### Queries
```SQL
-- SELECT todos
SELECT * FROM professores;

-- SELECT por ID
SELECT * FROM professores WHERE professor_id = 1;

-- INSERT
INSERT INTO professores (nome, data_nascimento, sexo, endereco, telefone, email, formacao, data_admissao, observacoes)
VALUES ('Maria Souza', '1980-03-25', 'F', 'Rua B, 456', '11977777777', 'maria@email.com', 'Pedagogia', '2020-01-10', '');

-- UPDATE
UPDATE professores
SET endereco = 'Rua Nova, 789'
WHERE professor_id = 1;

-- DELETE
DELETE FROM professores
WHERE professor_id = 1;

```


### 3. turma
Representa as turmas da escola.
- **turma_id** (PK)
- nome
- professor_id (FK → professores)
- anoletivo
- descricao

### 4. alunos
Armazena os alunos matriculados.
- **aluno_id** (PK)
- nome
- data_nascimento
- sexo
- endereco
- telefone
- email
- responsavel_id (FK → responsaveis)
- turma_id (FK → turma)
- datamatricula
- observacoes

### 5. frequencia
Registra a presença dos alunos.
- **frequenciaid** (PK)
- aluno_id (FK → alunos)
- turma_id (FK → turma)
- data
- presente
- observacoes

### 6. avaliacoes
Registra avaliações e notas dos alunos.
- **avaliacao_id** (PK)
- aluno_id (FK → alunos)
- turma_id (FK → turma)
- professor_id (FK → professores)
- data_avaliacao
- tipoavaliacao
- nota
- observacoes

### 7. refeicoes
Registra as refeições servidas.
- **refeicao_id** (PK)
- data
- tipo_refeicao
- descricao
- observacoes

### 8. comunicados
Armazena comunicados e ocorrências.
- **comunicado_id** (PK)
- aluno_id (FK → alunos, pode ser nulo)
- turma_id (FK → turma, pode ser nulo)
- data_publicacao
- tipocomunicado
- titulo
- mensagem
- responsavel_id (FK → responsaveis, pode ser nulo)

## Relacionamentos

- **alunos** → **responsaveis** (N:1)
- **alunos** → **turma** (N:1)
- **turma** → **professores** (N:1)
- **frequencia** → **alunos** (N:1)
- **frequencia** → **turma** (N:1)
- **avaliacoes** → **alunos** (N:1)
- **avaliacoes** → **turma** (N:1)
- **avaliacoes** → **professores** (N:1)
- **comunicados** → **alunos** (N:1, opcional)
- **comunicados** → **turma** (N:1, opcional)
- **comunicados** → **responsaveis** (N:1, opcional)

## Inicialização

O script de criação das tabelas está em [`docker/postgres/init/init.sql`](https://github.com/mafetrega/Projeto_ADS/blob/main/docker/postgres/init/init.sql).

Os dados de exemplo são inseridos por [`docker/postgres/init/inserts.sql`](https://github.com/mafetrega/Projeto_ADS/blob/main/docker/postgres/init/inserts.sql).

## Observações

- Os campos opcionais (NULL) permitem comunicados gerais para turmas ou toda a escola.
- Os INSERTS devem ser feitos na ordem em que as tabelas constam nessa documentação, pois dependem dos relacionamentos.
---