# Fork do Projeto Sistema Escolar

Este guia explica como fazer fork, atualizar, contribuir e gerenciar sua cópia do projeto Sistema Escolar.

## Como Fazer Fork

### 1. Fork pelo GitHub

1. Acesse o repositório original: https://github.com/mafetrega/Projeto_ADS
2. Clique no botão **"Fork"** no canto superior direito
3. Escolha sua conta como destino do fork
4. Aguarde a criação do fork

### 2. Clone seu Fork

```powershell
# Clone seu fork (substitua SEU_USERNAME pelo seu nome de usuário)
git clone https://github.com/SEU_USERNAME/Projeto_ADS.git

# Entre na pasta do projeto
cd Projeto_ADS
```

### 3. Configure o Remote Upstream

```powershell
# Adicione o repositório original como upstream
git remote add upstream https://github.com/mafetrega/Projeto_ADS.git

# Verifique os remotes configurados
git remote -v
```

Você deve ver algo como:
```
origin    https://github.com/SEU_USERNAME/Projeto_ADS.git (fetch)
origin    https://github.com/SEU_USERNAME/Projeto_ADS.git (push)
upstream  https://github.com/mafetrega/Projeto_ADS.git (fetch)
upstream  https://github.com/mafetrega/Projeto_ADS.git (push)
```

## ⚙️ Configurando o Ambiente

### 1. Configuração do Projeto

Siga as instruções do [README principal](README.md) para configurar o ambiente de desenvolvimento:

```powershell
# Copie o arquivo de ambiente
copy .env.example .env

# Instale as dependências
npm install

# Configure as variáveis no arquivo .env
# POSTGRES_HOST=postgres_host
# POSTGRES_PORT=5432
# POSTGRES_USER=meu_usuario
# POSTGRES_PASSWORD=minha_senha
# POSTGRES_DB=Sistema_Escolar
```

## 🔄 Mantendo seu Fork Atualizado

### Método Simples (Recomendado)

```powershell
# 1. Vá para a branch main
git checkout main

# 2. Busque as atualizações do repositório original
git fetch upstream

# 3. Faça merge das atualizações
git merge upstream/main

# 4. Envie as atualizações para seu fork
git push origin main
```

## 💻 Fazendo Alterações e Commits

### 1. Crie uma Branch para sua Feature

```powershell
# Crie e mude para uma nova branch
git checkout -b feature/minha-nova-funcionalidade
```

### 2. Faça suas Alterações

Edite os arquivos necessários usando seu editor preferido (VS Code, por exemplo).

### 3. Adicione e Commit suas Mudanças

```powershell
# Veja o status das mudanças
git status

# Adicione arquivos específicos
git add caminho/para/arquivo.js

# Ou adicione todos os arquivos modificados
git add .

# Faça o commit com uma mensagem descritiva
git commit -m "mensagem do commit"
```

### 4. Envie para seu Fork

```powershell
# Envie a branch para seu fork
git push origin feature/minha-nova-funcionalidade
```

## 📤 Criando Pull Requests

### 1. No GitHub

1. Acesse seu fork no GitHub
2. Clique em **"Compare & pull request"**
3. Preencha o título e descrição detalhada
4. Selecione a branch de destino (geralmente `main`)
5. Clique em **"Create pull request"**


## 🛠️ Comandos Git Essenciais

### Comandos Básicos

```powershell
# Status do repositório
git status

# Listar branches
git branch -a

# Trocar de branch
git checkout nome-da-branch

# Criar nova branch
git checkout -b nova-branch
```

### Comandos de Sincronização

```powershell
# Buscar atualizações sem fazer merge
git fetch upstream

# Buscar e fazer merge
git pull upstream main

# Enviar mudanças
git push origin nome-da-branch

# Sincronizar fork
git fetch upstream
git checkout main
git merge upstream/main
git push origin main
```