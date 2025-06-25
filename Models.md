# Model Alunos
# Model Responsáveis
# Model Professores
# Model Turma
# Model Frequencia
# Model Avaliações
# ModelAvaliacoes.js

Este arquivo define o modelo Sequelize para a tabela `avaliacoes` do banco de dados.

## Estrutura da Tabela

A tabela `avaliacoes` armazena registros de avaliações realizadas para alunos em turmas, com informações sobre o professor, tipo, nota e observações.

### Exemplo de Estrutura SQL

```sql
CREATE TABLE avaliacoes (
    avaliacao_id SERIAL PRIMARY KEY,
    aluno_id INT NOT NULL, -- Chave estrangeira para a tabela Alunos
    turma_id INT NOT NULL, -- Chave estrangeira para a tabela Turma
    professor_id INT NOT NULL, -- Chave estrangeira para a tabela Professores
    data_avaliacao TIMESTAMP NOT NULL,
    tipoavaliacao VARCHAR(50) NOT NULL,
    nota NUMERIC(5,2) NOT NULL,
    observacoes TEXT,
    FOREIGN KEY (aluno_id) REFERENCES alunos (aluno_id),
    FOREIGN KEY (turma_id) REFERENCES turma (turma_id),
    FOREIGN KEY (professor_id) REFERENCES professores (professor_id)
);
```

## Campos da Model

- **avaliacao_id**: Chave primária, auto-incremento.
- **aluno_id**: ID do aluno avaliado (obrigatório).
- **turma_id**: ID da turma relacionada (obrigatório).
- **professor_id**: ID do professor responsável (obrigatório).
- **data_avaliacao**: Data e hora da avaliação (obrigatório).
- **tipoavaliacao**: Tipo da avaliação, por exemplo, "Prova", "Trabalho", etc. (obrigatório).
- **nota**: Nota atribuída na avaliação (obrigatório).
- **observacoes**: Observações adicionais sobre a avaliação (opcional).

## Observações

- Todos os campos de chave estrangeira são obrigatórios, garantindo o vínculo da avaliação com aluno, turma e professor.
- O campo `nota` pode ser decimal, permitindo avaliações fracionadas.
- O model é utilizado pelos controllers para realizar operações de CRUD no banco de dados.
- O Sequelize pode gerenciar automaticamente os campos de data de criação e atualização, caso estejam definidos

Arquivo: [`ModelAvaliacoes.js`](https://github.com/mafetrega/Projeto_ADS/blob/main/app/Models/ModelsAvaliacoes/ModelAvaliacoes.js).

# Model Refeições
# Model Comunicados
Este arquivo define o modelo Sequelize para a tabela `comunicados` do banco de dados.

## Estrutura da Tabela

A tabela `comunicados` armazena registros de comunicados e ocorrências relacionados a alunos, turmas e responsáveis. Permite também comunicados gerais (sem vínculo obrigatório com aluno ou turma).

### Exemplo de Estrutura SQL

```sql
CREATE TABLE comunicados (
    comunicado_id SERIAL PRIMARY KEY,
    aluno_id INT, -- Chave estrangeira para a tabela Alunos (pode ser nulo para comunicados gerais)
    turma_id INT, -- Chave estrangeira para a tabela Turma (pode ser nulo se for geral)
    data_publicacao TIMESTAMP NOT NULL,
    tipocomunicado VARCHAR(50) NOT NULL, -- "Ocorrencia" ou "Comunicado"
    titulo VARCHAR(255) NOT NULL,
    mensagem TEXT NOT NULL,
    responsavel_id INT,
    FOREIGN KEY (aluno_id) REFERENCES alunos (aluno_id),
    FOREIGN KEY (turma_id) REFERENCES turma (turma_id),
    FOREIGN KEY (responsavel_id) REFERENCES responsaveis (responsavel_id)
);
```

## Campos da Model

- **comunicado_id**: Chave primária, auto-incremento.
- **aluno_id**: ID do aluno relacionado ao comunicado (pode ser nulo).
- **turma_id**: ID da turma relacionada ao comunicado (pode ser nulo).
- **data_publicacao**: Data e hora da publicação do comunicado (obrigatório).
- **tipocomunicado**: Tipo do comunicado, por exemplo, "Ocorrencia" ou "Comunicado" (obrigatório).
- **titulo**: Título do comunicado (obrigatório).
- **mensagem**: Conteúdo do comunicado (obrigatório).
- **responsavel_id**: ID do responsável relacionado ao comunicado (pode ser nulo).

## Observações

- As chaves estrangeiras (`aluno_id`, `turma_id`, `responsavel_id`) podem ser nulas caso o comunicado seja geral.
- O campo `tipocomunicado` diferencia entre comunicados gerais e ocorrências.
- O Sequelize gerencia automaticamente os campos de data de criação e atualização, caso estejam definidos no model.
- O model é utilizado pelos controllers para realizar operações de CRUD no banco de dados.

---

Arquivo: [`ModelComunicados.js`](https://github.com/mafetrega/Projeto_ADS/blob/main/app/Models/ModelsComunicados/ModelComunicados.js).