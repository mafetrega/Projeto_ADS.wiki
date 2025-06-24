## Rotas Alunos
## Rotas Responsáveis
## Rotas Professores
## Rotas Turma
## Rotas Frequencia
## Rotas Avaliações
## Rotas Refeições
## Rotas Comunicados

### Rota GET (Retorna todos os comunicados)
- 
    router.get('/api/Comunicados', ListComunicadosController.list);
### Rota GET (Retorna todos os comunicados)
    // GET Obter um
    router.get('/api/Comunicados/:id', GetComunicadosController.get);
### Rota GET (Retorna todos os comunicados)
    // POST Insert
    router.post('/api/Comunicados', InsertComunicadosController.insert);
### Rota GET (Retorna todos os comunicados)
    // PUT Update
    router.put('/api/Comunicados/:id', UpdateComunicadosController.update);
### Rota GET (Retorna todos os comunicados)
    // DELETE Atualizar
    router.delete('/api/Comunicados/:id', DeleteComunicadosController.delete);