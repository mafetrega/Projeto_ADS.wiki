## Model Alunos
## Model Responsáveis
## Model Professores
## Model Turma
## Model Frequencia
## Model Avaliações
## Model Refeições
## Model Ocorrencias
## Model Comunicados

Arquivo: [ModelComunicados.js](https://github.com/mafetrega/Projeto_ADS/blob/main/app/Models/ModelsComunicados/ModelComunicados.js)

Este arquivo define o modelo Sequelize para a tabela `comunicados` do banco de dados.

## Estrutura da Tabela

A tabela `comunicados` armazena registros de comunicados e ocorrências relacionados a alunos e turmas.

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

## Campos do Modelo
* comunicado_id: Chave primária, auto-incremento.
* aluno_id: ID do aluno relacionado ao comunicado.
* turma_id: ID da turma relacionada ao comunicado.
* data_publicacao: Data e hora da publicação do comunicado.
* tipocomunicado: Tipo do comunicado, por exemplo, "Ocorrencia" ou "Comunicado".
* titulo: Título do comunicado.
* mensagem: Conteúdo do comunicado.
* responsavel_id: ID do responsável relacionado ao comunicado.

## Observações
As chaves estrangeiras das tabelas alunos, turmas e responsáveis, podem ser nulas caso o comunicado seja geral.