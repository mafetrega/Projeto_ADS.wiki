## Controller Alunos
## Controller Responsáveis
## Controller Professores
## Controller Turma
## Controller Frequencia
## Controller Avaliações
# Controllers de Avaliações

Esta pasta contém os controllers responsáveis por toda a lógica de negócio relacionada às avaliações dos alunos. Cada controller implementa uma operação específica do CRUD (Create, Read, Update, Delete) para o recurso de avaliações.

## Descrição dos Controllers

- **InsertAvaliacoesController.js**
  - **Função:** Cria uma nova avaliação.
  - **Rota:** `POST /Avaliacoes`
  - **Entrada esperada:**  
    ```json
    {
      "aluno_id": 1,
      "turma_id": 2,
      "professor_id": 3,
      "data_avaliacao": "2025-06-25",
      "tipoavaliacao": "Prova",
      "nota": 9.5,
      "observacoes": "Ótimo desempenho"
    }
    ```
  - **Saída:**  
    - Sucesso: status 201 e o objeto da avaliação criada.
    - Erro: status 500 e mensagem de erro.

- **ListAvaliacoesController.js**
  - **Função:** Lista todas as avaliações cadastradas.
  - **Rota:** `GET /Avaliacoes`
  - **Saída:**  
    - Sucesso: status 200 e array de avaliações.
    - Erro: status 500 e mensagem de erro.

- **GetAvaliacoesController.js**
  - **Função:** Busca uma avaliação específica pelo ID.
  - **Rota:** `GET /Avaliacoes/:id`
  - **Saída:**  
    - Sucesso: status 200 e objeto da avaliação.
    - Não encontrado: status 404.
    - Erro: status 500 e mensagem de erro.

- **UpdateAvaliacoesController.js**
  - **Função:** Atualiza os dados de uma avaliação existente.
  - **Rota:** `PUT /Avaliacoes/:id`
  - **Entrada esperada:**  
    Campos a serem atualizados (mesmo formato do insert).
  - **Saída:**  
    - Sucesso: status 200 e avaliação atualizada.
    - Não encontrado: status 404.
    - Erro: status 500 e mensagem de erro.

- **DeleteAvaliacoesController.js**
  - **Função:** Remove uma avaliação do banco de dados.
  - **Rota:** `DELETE /Avaliacoes/:id`
  - **Saída:**  
    - Sucesso: status 204 (sem conteúdo).
    - Não encontrado: status 404.
    - Erro: status 500 e mensagem de erro.

## Observações Gerais

- Todos os controllers utilizam o modelo `ModelAvaliacoes` para interagir com o banco de dados via Sequelize.
- As respostas seguem o padrão REST, utilizando status HTTP adequados.
- Os dados são recebidos e enviados em formato JSON.
- É importante validar os dados recebidos antes de realizar operações no banco.

## Exemplo de Fluxo

1. **Criar avaliação:**  
   Envie um `POST` para `/Avaliacoes` com os dados do aluno, turma, professor, data, tipo, nota e observações.
2. **Listar avaliações:**  
   Faça um `GET` em `/Avaliacoes` para obter todas as avaliações.
3. **Buscar avaliação:**  
   Faça um `GET` em `/Avaliacoes/:id` para obter uma avaliação específica.
4. **Atualizar avaliação:**  
   Envie um `PUT` para `/Avaliacoes/:id` com os campos a serem atualizados.
5. **Remover avaliação:**  
   Envie um `DELETE` para `/Avaliacoes/:id`.

---

## Controller Refeições
## Controller Comunicados

### Listar Comunicados 
Arquivo: [ListComunicadosController.js](https://github.com/mafetrega/Projeto_ADS/blob/main/app/Controllers/ControllersComunicados/ListComunicadosController.js)

Este arquivo implementa o controller responsável por listar os comunicados no sistema escolar. 
Ele utiliza a Model [`ModelComunicados`](https://github.com/mafetrega/Projeto_ADS/blob/main/app/Models/ModelsComunicados/ModelComunicados.js) para acessar os dados no banco via Sequelize.

### Funcionalidade

- **Rota:** `GET /api/Comunicados`
- **Descrição:** Retorna uma lista paginada de comunicados, ordenados pelo campo `comunicado_id` em ordem crescente.
- **Paginação:**
  - `limit`: Define a quantidade máxima de registros para retornar.
  - `offset`: Define a quantidade de registros para pular antes de começar a listar.

