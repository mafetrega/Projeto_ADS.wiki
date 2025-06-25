## Controller Alunos
## Controller Responsáveis
## Controller Professores
## Controller Turma
## Controller Frequencia
## Controller Avaliações

# Módulo de Avaliações

Este módulo é responsável pelo gerenciamento das avaliações dos alunos, incluindo criação, listagem, atualização, busca e remoção de avaliações.

## Estrutura

- **Controllers**: Lógica de negócio e manipulação das requisições HTTP.
- **Models**: Definição da estrutura da tabela de avaliações no banco de dados.
- **Routes**: Definição das rotas HTTP para acesso às funcionalidades de avaliações.

---

## Controllers (`app/Controllers/ControllersAvaliacoes/`)

- **InsertAvaliacoesController.js**  
  Cria uma nova avaliação no banco de dados.
- **ListAvaliacoesController.js**  
  Lista todas as avaliações cadastradas.
- **GetAvaliacoesController.js**  
  Busca uma avaliação específica pelo ID.
- **UpdateAvaliacoesController.js**  
  Atualiza os dados de uma avaliação existente.
- **DeleteAvaliacoesController.js**  
  Remove uma avaliação do banco de dados.

---

## Model (`app/Models/ModelsAvaliacoes/ModelAvaliacoes.js`)

Define o modelo Sequelize para a tabela de avaliações, incluindo os campos:
- `aluno_id`
- `turma_id`
- `professor_id`
- `data_avaliacao`
- `tipoavaliacao`
- `nota`
- `observacoes`

---

## Rotas (`routes/RoutesAvaliacoes/AvaliacoesRoutes.js`)

Define as rotas REST para o recurso de avaliações:

- `POST /Avaliacoes` — Cria uma nova avaliação.
- `GET /Avaliacoes` — Lista todas as avaliações.
- `GET /Avaliacoes/:id` — Busca uma avaliação específica.
- `PUT /Avaliacoes/:id` — Atualiza uma avaliação.
- `DELETE /Avaliacoes/:id` — Remove uma avaliação.

---

## Exemplo de Uso

```json
POST /Avaliacoes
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

---

## Observações

- Certifique-se de que os IDs de aluno, turma e professor existam antes de criar uma avaliação.
- O módulo utiliza Sequelize para interação com o banco de dados.

---

Qualquer dúvida, consulte os arquivos de cada pasta para detalhes de implementação.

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

