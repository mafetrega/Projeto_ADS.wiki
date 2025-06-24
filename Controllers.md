## Controller Alunos
## Controller Responsáveis
## Controller Professores
## Controller Turma
## Controller Frequencia
## Controller Avaliações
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

### Requisição:
```
GET /api/Comunicados?limit=10&offset=0
```
