## Controller Alunos
## Controller Responsáveis
## Controller Professores
## Controller Turma
## Controller Frequencia
## Controller Avaliações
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
Esta pasta contém os controllers responsáveis por toda a lógica de negócio relacionada aos comunicados do sistema. Cada controller implementa uma operação específica do CRUD (Create, Read, Update, Delete) para o recurso de comunicados.

## Descrição dos Controllers

- **InsertComunicadosController.js**
  - **Função:** Cria um novo comunicado.
  - **Rota:** `POST /Comunicados`
  - **Entrada esperada:**  
    ```json
    {
      "titulo": "Reunião de Pais",
      "descricao": "Reunião na próxima sexta-feira.",
      "data": "2025-06-25"
    }
    ```
  - **Saída:**  
    - Sucesso: status 201 e o objeto do comunicado criado.
    - Erro: status 500 e mensagem de erro.

- **ListComunicadosController.js**
  - **Função:** Lista todos os comunicados cadastrados.
  - **Rota:** `GET /Comunicados`
  - **Saída:**  
    - Sucesso: status 200 e array de comunicados.
    - Erro: status 500 e mensagem de erro.

- **GetComunicadosController.js**
  - **Função:** Busca um comunicado específico pelo ID.
  - **Rota:** `GET /Comunicados/:id`
  - **Saída:**  
    - Sucesso: status 200 e objeto do comunicado.
    - Não encontrado: status 404.
    - Erro: status 500 e mensagem de erro.

- **UpdateComunicadosController.js**
  - **Função:** Atualiza os dados de um comunicado existente.
  - **Rota:** `PUT /Comunicados/:id`
  - **Entrada esperada:**  
    Campos a serem atualizados (mesmo formato do insert).
  - **Saída:**  
    - Sucesso: status 200 e comunicado atualizado.
    - Não encontrado: status 404.
    - Erro: status 500 e mensagem de erro.

- **DeleteComunicadosController.js**
  - **Função:** Remove um comunicado do banco de dados.
  - **Rota:** `DELETE /Comunicados/:id`
  - **Saída:**  
    - Sucesso: status 204 (sem conteúdo).
    - Não encontrado: status 404.
    - Erro: status 500 e mensagem de erro.

## Observações Gerais

- Todos os controllers utilizam o modelo `ModelComunicados` para interagir com o banco de dados via Sequelize.
- As respostas seguem o padrão REST, utilizando status HTTP adequados.
- Os dados são recebidos e enviados em formato JSON.
- É importante validar os dados recebidos antes de realizar operações no banco.

## Exemplo de Fluxo

1. **Criar comunicado:**  
   Envie um `POST` para `/Comunicados` com os dados do comunicado.
2. **Listar comunicados:**  
   Faça um `GET` em `/Comunicados` para obter todos os comunicados.
3. **Buscar comunicado:**  
   Faça um `GET` em `/Comunicados/:id` para obter um comunicado específico.
4. **Atualizar comunicado:**  
   Envie um `PUT` para `/Comunicados/:id` com os campos a serem atualizados.
5. **Remover comunicado:**  
   Envie um `DELETE` para `/Comunicados/:id`.

---

