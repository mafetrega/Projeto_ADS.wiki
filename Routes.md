Esta documentação apresenta todas as rotas disponíveis na API do sistema de gestão escolar.

## Visão Geral

A API utiliza arquitetura REST e trabalha com dados em formato JSON. Todas as rotas seguem o padrão `/api/{recurso}` e implementam operações CRUD (Create, Read, Update, Delete).

**Base URL:** `http://localhost:3000/api`

## Estrutura de Resposta

### Resposta de Sucesso
```json
{
  "success": true,
  "data": {...},
  "message": "Operação realizada com sucesso"
}
```

### Resposta de Erro
```json
{
  "success": false,
  "error": "Descrição do erro",
  "message": "Mensagem de erro detalhada"
}
```

## Códigos de Status HTTP

- `200` - OK (Sucesso)
- `201` - Created (Criado com sucesso)
- `400` - Bad Request (Dados inválidos)
- `404` - Not Found (Recurso não encontrado)
- `500` - Internal Server Error (Erro interno do servidor)

---

## Rotas

### Alunos

Gerenciamento de alunos do sistema.

#### Listar todos os alunos
- **Método:** `GET`
- **Endpoint:** `/api/Alunos`
- **Descrição:** Retorna a lista de todos os alunos cadastrados
- **Resposta de sucesso:**
```json
{
  "success": true,
  "data": [
    {
      "aluno_id": 1,
      "nome": "João da Silva"
    }
  ]
}
```

#### Buscar aluno por ID
- **Método:** `GET`
- **Endpoint:** `/api/Alunos/:id`
- **Parâmetros:** 
  - `id` (path) - ID do aluno
- **Descrição:** Retorna os dados de um aluno específico
- **Exemplo:** `/api/Alunos/1`

#### Criar novo aluno
- **Método:** `POST`
- **Endpoint:** `/api/Alunos`
- **Body:**
```json
{
  "nome": "Maria Santos"
}
```
- **Descrição:** Cria um novo aluno no sistema

#### Atualizar aluno
- **Método:** `PUT`
- **Endpoint:** `/api/Alunos/:id`
- **Parâmetros:** 
  - `id` (path) - ID do aluno
- **Body:**
```json
{
  "nome": "Maria Santos Oliveira"
}
```
- **Descrição:** Atualiza os dados de um aluno existente

#### Deletar aluno
- **Método:** `DELETE`
- **Endpoint:** `/api/Alunos/:id`
- **Parâmetros:** 
  - `id` (path) - ID do aluno
- **Descrição:** Remove um aluno do sistema

---

### Avaliações

Gerenciamento de avaliações dos alunos.

#### Listar todas as avaliações
- **Método:** `GET`
- **Endpoint:** `/api/Avaliacoes`
- **Descrição:** Retorna a lista de todas as avaliações cadastradas

#### Buscar avaliação por ID
- **Método:** `GET`
- **Endpoint:** `/api/Avaliacoes/:id`
- **Parâmetros:** 
  - `id` (path) - ID da avaliação
- **Descrição:** Retorna os dados de uma avaliação específica

#### Criar nova avaliação
- **Método:** `POST`
- **Endpoint:** `/api/Avaliacoes`
- **Body:**
```json
{
  "aluno_id": 1,
  "disciplina": "Matemática",
  "nota": 8.5,
  "data_avaliacao": "2025-07-01",
  "tipo_avaliacao": "Prova"
}
```
- **Descrição:** Cria uma nova avaliação no sistema

#### Atualizar avaliação
- **Método:** `PUT`
- **Endpoint:** `/api/Avaliacoes/:id`
- **Parâmetros:** 
  - `id` (path) - ID da avaliação
- **Descrição:** Atualiza os dados de uma avaliação existente

#### Deletar avaliação
- **Método:** `DELETE`
- **Endpoint:** `/api/Avaliacoes/:id`
- **Parâmetros:** 
  - `id` (path) - ID da avaliação
- **Descrição:** Remove uma avaliação do sistema

---

### Comunicados

Gerenciamento de comunicados escolares.

#### Listar todos os comunicados
- **Método:** `GET`
- **Endpoint:** `/api/Comunicados`
- **Descrição:** Retorna a lista de todos os comunicados publicados

#### Buscar comunicado por ID
- **Método:** `GET`
- **Endpoint:** `/api/Comunicados/:id`
- **Parâmetros:** 
  - `id` (path) - ID do comunicado
- **Descrição:** Retorna os dados de um comunicado específico

#### Criar novo comunicado
- **Método:** `POST`
- **Endpoint:** `/api/Comunicados`
- **Body:**
```json
{
  "titulo": "Reunião de Pais",
  "conteudo": "Informamos que haverá reunião de pais no dia...",
  "data_publicacao": "2025-07-01",
  "autor": "Coordenação"
}
```
- **Descrição:** Cria um novo comunicado no sistema

#### Atualizar comunicado
- **Método:** `PUT`
- **Endpoint:** `/api/Comunicados/:id`
- **Parâmetros:** 
  - `id` (path) - ID do comunicado
- **Descrição:** Atualiza os dados de um comunicado existente

#### Deletar comunicado
- **Método:** `DELETE`
- **Endpoint:** `/api/Comunicados/:id`
- **Parâmetros:** 
  - `id` (path) - ID do comunicado
- **Descrição:** Remove um comunicado do sistema

---

### Frequência

Gerenciamento de frequência dos alunos.

#### Listar todas as frequências
- **Método:** `GET`
- **Endpoint:** `/api/frequencias`
- **Descrição:** Retorna a lista de todos os registros de frequência

#### Buscar frequência por ID
- **Método:** `GET`
- **Endpoint:** `/api/frequencias/:id`
- **Parâmetros:** 
  - `id` (path) - ID do registro de frequência
- **Descrição:** Retorna os dados de um registro de frequência específico

#### Cadastrar nova frequência
- **Método:** `POST`
- **Endpoint:** `/api/frequencias`
- **Body:**
```json
{
  "aluno_id": 1,
  "data": "2025-07-01",
  "presente": true,
  "disciplina": "Matemática",
  "observacoes": "Participou ativamente da aula"
}
```
- **Descrição:** Registra a frequência de um aluno

#### Atualizar frequência
- **Método:** `PUT`
- **Endpoint:** `/api/frequencias/:id`
- **Parâmetros:** 
  - `id` (path) - ID do registro de frequência
- **Descrição:** Atualiza um registro de frequência existente

#### Excluir frequência
- **Método:** `DELETE`
- **Endpoint:** `/api/frequencias/:id`
- **Parâmetros:** 
  - `id` (path) - ID do registro de frequência
- **Descrição:** Remove um registro de frequência do sistema

---

### Refeições

Gerenciamento do cardápio e refeições.

#### Listar todas as refeições
- **Método:** `GET`
- **Endpoint:** `/api/Refeicoes`
- **Descrição:** Retorna a lista de todas as refeições cadastradas

#### Buscar refeição por ID
- **Método:** `GET`
- **Endpoint:** `/api/Refeicoes/:id`
- **Parâmetros:** 
  - `id` (path) - ID da refeição
- **Descrição:** Retorna os dados de uma refeição específica

#### Criar nova refeição
- **Método:** `POST`
- **Endpoint:** `/api/Refeicoes`
- **Body:**
```json
{
  "nome": "Almoço - Segunda-feira",
  "descricao": "Arroz, feijão, carne, salada e suco",
  "data": "2025-07-01",
  "tipo": "Almoço",
  "calorias": 650
}
```
- **Descrição:** Cadastra uma nova refeição no cardápio

#### Atualizar refeição
- **Método:** `PUT`
- **Endpoint:** `/api/Refeicoes/:id`
- **Parâmetros:** 
  - `id` (path) - ID da refeição
- **Descrição:** Atualiza os dados de uma refeição existente

#### Deletar refeição
- **Método:** `DELETE`
- **Endpoint:** `/api/Refeicoes/:id`
- **Parâmetros:** 
  - `id` (path) - ID da refeição
- **Descrição:** Remove uma refeição do cardápio

---

### Responsáveis

Gerenciamento dos responsáveis pelos alunos.

#### Listar todos os responsáveis
- **Método:** `GET`
- **Endpoint:** `/api/responsaveis`
- **Descrição:** Retorna a lista de todos os responsáveis cadastrados

#### Buscar responsável por ID
- **Método:** `GET`
- **Endpoint:** `/api/responsaveis/:id`
- **Parâmetros:** 
  - `id` (path) - ID do responsável
- **Descrição:** Retorna os dados de um responsável específico

#### Cadastrar novo responsável
- **Método:** `POST`
- **Endpoint:** `/api/responsaveis`
- **Body:**
```json
{
  "nome": "Ana Silva",
  "cpf": "123.456.789-00",
  "telefone": "(11) 99999-9999",
  "email": "ana.silva@email.com",
  "endereco": "Rua das Flores, 123",
  "parentesco": "Mãe"
}
```
- **Descrição:** Cadastra um novo responsável no sistema

#### Atualizar responsável
- **Método:** `PUT`
- **Endpoint:** `/api/responsaveis/:id`
- **Parâmetros:** 
  - `id` (path) - ID do responsável
- **Descrição:** Atualiza os dados de um responsável existente

#### Excluir responsável
- **Método:** `DELETE`
- **Endpoint:** `/api/responsaveis/:id`
- **Parâmetros:** 
  - `id` (path) - ID do responsável
- **Descrição:** Remove um responsável do sistema

---

### Turmas

Gerenciamento das turmas escolares.

#### Listar todas as turmas
- **Método:** `GET`
- **Endpoint:** `/api/Turma`
- **Descrição:** Retorna a lista de todas as turmas cadastradas

#### Buscar turma por ID
- **Método:** `GET`
- **Endpoint:** `/api/Turma/:id`
- **Parâmetros:** 
  - `id` (path) - ID da turma
- **Descrição:** Retorna os dados de uma turma específica

#### Criar nova turma
- **Método:** `POST`
- **Endpoint:** `/api/Turma`
- **Body:**
```json
{
  "nome": "1º Ano A",
  "ano_letivo": "2025",
  "serie": "1º Ano",
  "turno": "Manhã",
  "capacidade": 30,
  "professor_responsavel": "Maria Eduarda"
}
```
- **Descrição:** Cria uma nova turma no sistema

#### Atualizar turma
- **Método:** `PUT`
- **Endpoint:** `/api/Turma/:id`
- **Parâmetros:** 
  - `id` (path) - ID da turma
- **Descrição:** Atualiza os dados de uma turma existente

#### Deletar turma
- **Método:** `DELETE`
- **Endpoint:** `/api/Turma/:id`
- **Parâmetros:** 
  - `id` (path) - ID da turma
- **Descrição:** Remove uma turma do sistema

---

## Exemplos de Uso

### Usando cURL

```bash
# Listar todos os alunos
curl -X GET http://localhost:3000/api/Alunos

# Buscar aluno específico
curl -X GET http://localhost:3000/api/Alunos/1

# Criar novo aluno
curl -X POST http://localhost:3000/api/Alunos \
  -H "Content-Type: application/json" \
  -d '{"nome": "João Silva"}'

# Atualizar aluno
curl -X PUT http://localhost:3000/api/Alunos/1 \
  -H "Content-Type: application/json" \
  -d '{"nome": "João Silva Santos"}'

# Deletar aluno
curl -X DELETE http://localhost:3000/api/Alunos/1
```

---

## Notas Importantes

* **Validação:** Os campos obrigatórios devem ser fornecidos nas operações de criação
* **IDs:** Os IDs são gerados automaticamente pelo sistema e são do tipo INTEGER
* **Relacionamentos:** Alguns recursos podem ter relacionamentos com outros (ex: aluno_id em avaliações)

---
