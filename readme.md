# 📊 Git --- Tabela Profissional de Comandos

(Exemplos com 'gitrepo')

## Criar o comando personalizado (sincronização do repo local e remoto em um único comando)

git config --global alias.sync '!f() { git add . && (git diff --cached --quiet || git commit -m "${1:-Sincronização do projeto}") && git pull --rebase && git push; }; f'

uso:

git sync "Atualização do projeto"

## 🧱 Setup & Inicialização

**git init** --- Inicializa repositório local no diretório atual\
Ex.:\
git init

**git init gitrepo** --- Cria diretório gitrepo e inicializa
repositório\
Ex.:\
git init gitrepo

**git clone `<url>`{=html}** --- Clona repositório remoto\
Ex.:\
git clone https://github.com/user/gitrepo.git

**git config** --- Configuração inicial do usuário\
Ex.:\
git config --global user.name "Seu Nome"\
git config --global user.email "seu@email.com"

------------------------------------------------------------------------

## 🔍 Estado & Inspeção

**git status** --- Verifica estado atual\
Ex.: git status

**git log** --- Histórico de commits\
Ex.: git log --oneline

**git diff** --- Diferenças no código\
Ex.: git diff

------------------------------------------------------------------------

## ➕ Staging & Commit

**git add .** --- Adiciona arquivos\
Ex.: git add .

**git commit -m** --- Cria commit\
Ex.: git commit -m "feat: inicial gitrepo"

------------------------------------------------------------------------

## 🌿 Branching

**git branch** --- Lista/cria branches\
Ex.: git branch

**git switch -c feature/gitrepo** --- Cria nova branch\
Ex.: git switch -c feature/gitrepo

------------------------------------------------------------------------

## 🔄 Merge & Rebase

**git merge main** --- Junta branches\
Ex.: git merge main

**git rebase main** --- Reaplica commits\
Ex.: git rebase main

------------------------------------------------------------------------

## 🌐 Remoto

**git remote -v** --- Lista remotos\
Ex.: git remote -v

**git push** --- Envia commits\
Ex.: git push

**git pull** --- Atualiza repositório\
Ex.: git pull

------------------------------------------------------------------------

## 🧪 Avançado

**git stash** --- Salva alterações temporárias\
Ex.: git stash

**git reset --hard HEAD\~1** --- Remove alterações (cuidado)\
Ex.: git reset --hard HEAD\~1

------------------------------------------------------------------------

## 🔥 GitHub CLI (gh)

**gh auth login** --- Login interativo no GitHub\
Ex.: gh auth login

### Autenticação via Personal Access Token (PAT)

Passo a passo: 1. Settings → Developer settings → Personal access
tokens\
2. Generate new token\
3. Selecionar permissões (repo, workflow)\
4. Copiar token

Uso: echo "SEU_TOKEN" \| gh auth login --with-token

**gh repo create** --- Cria repositório remoto\
Ex.:\
gh repo create gitrepo --public --source=. --remote=origin --push\
gh repo create gitrepo --private --source=. --remote=origin --push

Outros comandos: gh repo clone user/gitrepo\
gh pr create --title "feat: gitrepo" --body "descricao"\
gh pr list\
gh pr checkout 1

------------------------------------------------------------------------

## 🧠 Insight

Working → Staging → Commit → Remote\
main → feature → merge → deploy
