Este banco de dados foi projetado para o Sistema Escolar, utilizando PostgreSQL. 
Ele armazena informações essenciais para o gerenciamento de alunos, professores, turmas, frequência, avaliações, refeições e comunicados.

![](https://github.com/mafetrega/Projeto_ADS/blob/main/docs/Diagrama.png)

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

## 3. turma
Representa as turmas da escola.
- **turma_id** (PK)
- nome
- professor_id (FK → professores)
- anoletivo
- descricao

### Queries

```SQL
-- SELECT todos
SELECT * FROM turma;

-- SELECT por ID
SELECT * FROM turma WHERE turma_id = 1;

-- INSERT
INSERT INTO turma (nome, professor_id, anoletivo, descricao)
VALUES ('Turma A', 1, '2025', 'Turma do primeiro ano');

-- UPDATE
UPDATE turma
SET anoletivo = '2026'
WHERE turma_id = 1;

-- DELETE
DELETE FROM turma
WHERE turma_id = 1;
```

## 4. alunos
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

### Queries
```SQL
-- SELECT todos
SELECT * FROM alunos;

-- SELECT por ID
SELECT * FROM alunos WHERE aluno_id = 1;

-- INSERT
INSERT INTO alunos (nome, data_nascimento, sexo, endereco, telefone, email, responsavel_id, turma_id, datamatricula, observacoes)
VALUES ('Lucas Pereira', '2018-05-10', 'M', 'Rua C, 789', '11966666666', 'lucas@email.com', 1, 1, '2025-02-01', '');

-- UPDATE
UPDATE alunos
SET telefone = '11955555555'
WHERE aluno_id = 1;

-- DELETE
DELETE FROM alunos
WHERE aluno_id = 1;
```

## 5. frequencia
Registra a presença dos alunos.
- **frequenciaid** (PK)
- aluno_id (FK → alunos)
- turma_id (FK → turma)
- data
- presente
- observacoes

### Queries
```SQL
-- SELECT todos
SELECT * FROM frequencia;

-- SELECT por ID
SELECT * FROM frequencia WHERE frequenciaid = 1;

-- INSERT
INSERT INTO frequencia (aluno_id, turma_id, data, presente, observacoes)
VALUES (1, 1, '2025-06-24', TRUE, '');

-- UPDATE
UPDATE frequencia
SET presente = FALSE
WHERE frequenciaid = 1;

-- DELETE
DELETE FROM frequencia
WHERE frequenciaid = 1;
```

## 6. avaliacoes
Registra avaliações e notas dos alunos.
- **avaliacao_id** (PK)
- aluno_id (FK → alunos)
- turma_id (FK → turma)
- professor_id (FK → professores)
- data_avaliacao
- tipoavaliacao
- nota
- observacoes

### Queries
```SQL
-- SELECT todos
SELECT * FROM avaliacoes;

-- SELECT por ID
SELECT * FROM avaliacoes WHERE avaliacao_id = 1;

-- INSERT
INSERT INTO avaliacoes (aluno_id, turma_id, professor_id, data_avaliacao, tipoavaliacao, nota, observacoes)
VALUES (1, 1, 1, '2025-06-20', 'Prova', 9.5, '');

-- UPDATE
UPDATE avaliacoes
SET nota = 10.0
WHERE avaliacao_id = 1;

-- DELETE
DELETE FROM avaliacoes
WHERE avaliacao_id = 1;
```

## 7. refeicoes
Registra as refeições servidas.
- **refeicao_id** (PK)
- data
- tipo_refeicao
- descricao
- observacoes

### Queries
```SQL
-- SELECT todos
SELECT * FROM refeicoes;

-- SELECT por ID
SELECT * FROM refeicoes WHERE refeicao_id = 1;

-- INSERT
INSERT INTO refeicoes (data, tipo_refeicao, descricao, observacoes)
VALUES ('2025-06-24', 'Almoço', 'Arroz, feijão e frango', '');

-- UPDATE
UPDATE refeicoes
SET descricao = 'Arroz, feijão, frango e salada'
WHERE refeicao_id = 1;

-- DELETE
DELETE FROM refeicoes
WHERE refeicao_id = 1;
```

## 8. comunicados
Armazena comunicados e ocorrências.
- **comunicado_id** (PK)
- aluno_id (FK → alunos, pode ser nulo)
- turma_id (FK → turma, pode ser nulo)
- data_publicacao
- tipocomunicado
- titulo
- mensagem
- responsavel_id (FK → responsaveis, pode ser nulo)

### Queries
```SQL
-- SELECT todos
SELECT * FROM comunicados;

-- SELECT por ID
SELECT * FROM comunicados WHERE comunicado_id = 1;

-- INSERT
INSERT INTO comunicados (aluno_id, turma_id, data_publicacao, tipocomunicado, titulo, mensagem, responsavel_id)
VALUES (NULL, 1, '2025-06-24', 'Aviso', 'Reunião de Pais', 'A reunião será dia 28/06 às 19h', NULL);

-- UPDATE
UPDATE comunicados
SET titulo = 'Reunião de Pais e Mestres'
WHERE comunicado_id = 1;

-- DELETE
DELETE FROM comunicados
WHERE comunicado_id = 1;
```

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