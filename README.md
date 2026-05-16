# Configurando o git no seu host

## Configuração Profissional do Git

### Objetivo

Este guia mostra como:

* Criar um script de configuração do Git
* Aplicar boas práticas modernas
* Configurar aliases úteis
* Configurar `.gitignore` global
* Configurar SSH
* Executar o script corretamente

***

## 1. Criando o Script

Crie um arquivo chamado:

```bash
setup-git.sh
```

Abra o editor:

```
nano setup-git.sh
```

Cole o conteúdo abaixo.

### 2. Script Completo

```
#!/usr/bin/env bash

# =========================================================
# Script de configuração inicial do Git
# =========================================================

set -e

echo "========================================="
echo " Configuração profissional do Git"
echo "========================================="

# =========================================================
# 1. IDENTIDADE DO USUÁRIO
# =========================================================

read -p "Digite seu nome para commits: " GIT_NAME
read -p "Digite seu email para commits: " GIT_EMAIL

git config --global user.name "$GIT_NAME"
git config --global user.email "$GIT_EMAIL"

echo "✔ Identidade configurada"

# =========================================================
# 2. BRANCH PADRÃO
# =========================================================

git config --global init.defaultBranch main

echo "✔ Branch padrão definida como main"

# =========================================================
# 3. MELHORIAS DE EXPERIÊNCIA
# =========================================================

git config --global help.autocorrect 10
git config --global color.ui auto
git config --global core.pager "less -FRX"

echo "✔ Experiência do terminal configurada"

# =========================================================
# 4. CONFIGURAÇÕES DE PUSH
# =========================================================

git config --global push.default simple
git config --global pull.rebase false

echo "✔ Configuração de push/pull aplicada"

# =========================================================
# 5. CONFIGURAÇÕES DE MERGE E REBASE
# =========================================================

git config --global fetch.prune true
git config --global rebase.autoStash true

echo "✔ Configurações de merge/rebase aplicadas"

# =========================================================
# 6. PERFORMANCE
# =========================================================

git config --global gc.auto 256

echo "✔ Performance otimizada"

# =========================================================
# 7. SEGURANÇA E PADRONIZAÇÃO
# =========================================================

if command -v code >/dev/null 2>&1; then
    git config --global core.editor "code --wait"
elif command -v nano >/dev/null 2>&1; then
    git config --global core.editor "nano"
else
    git config --global core.editor "vim"
fi

git config --global core.autocrlf input
git config --global credential.helper store

echo "✔ Segurança e padronização configuradas"

# =========================================================
# 8. ALIASES
# =========================================================

git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.cm commit
git config --global alias.last "log -1 HEAD"
git config --global alias.lg "log --oneline --graph --decorate --all"

echo "✔ Aliases configurados"

# =========================================================
# 9. GITIGNORE GLOBAL
# =========================================================

GLOBAL_GITIGNORE="$HOME/.gitignore_global"

cat > "$GLOBAL_GITIGNORE" <<EOF
# macOS
.DS_Store

# Linux
*~

# VSCode
.vscode/

# JetBrains
.idea/

# Logs
*.log

# Env files
.env

# Temporary files
tmp/
temp/
EOF

git config --global core.excludesfile "$GLOBAL_GITIGNORE"

echo "✔ .gitignore global configurado"

# =========================================================
# 10. SSH
# =========================================================

if [ ! -f "$HOME/.ssh/id_ed25519" ]; then
    echo ""
    read -p "Deseja gerar chave SSH? (s/n): " CREATE_SSH

    if [[ "$CREATE_SSH" =~ ^[Ss]$ ]]; then
        ssh-keygen -t ed25519 -C "$GIT_EMAIL"

        eval "$(ssh-agent -s)"
        ssh-add "$HOME/.ssh/id_ed25519"

        echo ""
        echo "Sua chave pública SSH:"
        echo "----------------------------------------"
        cat "$HOME/.ssh/id_ed25519.pub"
        echo "----------------------------------------"
        echo ""
        echo "Adicione essa chave no GitHub/GitLab."
    fi
fi

echo ""
echo "========================================="
echo " Configuração finalizada com sucesso!"
echo "========================================="

echo ""
echo "Resumo das configurações:"
git config --global --list
```

## Explicação das seções

### 1. Identidade do usuário

Configura:

* Nome do autor dos commits
* Email associado aos commits

Exemplo:

```
git config --global user.namegit config --global user.email
```

***

### 2. Branch padrão

Define:

```
main
```

como branch inicial dos novos projetos.

Hoje é o padrão da indústria.

***

### 3. Melhorias de experiência

#### `help.autocorrect`

Corrige pequenos erros:

```
git stats
```

vira:

```
git status
```

***

#### `color.ui auto`

Ativa cores no terminal.

***

#### `core.pager`

Melhora visualização de logs longos.

***

### 4. Push/Pull

#### `push.default simple`

Evita pushes perigosos.

Mais seguro para times.

***

#### `pull.rebase false`

Mantém merge tradicional.

Mais previsível.

***

### 5. Merge/Rebase

#### `fetch.prune true`

Remove branches remotas apagadas automaticamente.

Muito útil.

***

#### `rebase.autoStash true`

Evita conflitos durante rebase quando há alterações locais.

***

### 6. Performance

#### `gc.auto`

Otimiza limpeza interna do Git.

Melhora velocidade em projetos grandes.

***

### 7. Segurança e padronização

#### `core.editor`

Define editor padrão.

Prioridade:

1. VSCode
2. Nano
3. Vim

***

#### `core.autocrlf input`

Evita problemas de quebra de linha entre Windows/Linux/macOS.

***

#### `credential.helper store`

Salva credenciais localmente.

Você não precisa autenticar toda hora.

***

### 8. Aliases

Atalhos úteis:

| Alias    | Comando real   |
| -------- | -------------- |
| `git st` | `git status`   |
| `git co` | `git checkout` |
| `git br` | `git branch`   |
| `git lg` | log visual     |

***

### 9. `.gitignore` global

Evita commitar:

* arquivos temporários
* configs da IDE
* `.env`
* logs

em qualquer projeto.

***

### 10. SSH

Gera:

```
id_ed25519
```

para autenticação segura no:

* GitHub
* GitLab
* Bitbucket

Sem precisar usar senha/token toda vez.

Você deve salvar o script em um arquivo e depois executá-lo.\
O processo completo fica assim:

***

## 1. Criar o arquivo do script

No terminal, execute:

```
nano setup-git.sh
```

Isso abrirá o editor `nano`.

***

## 2. Colar o conteúdo do script

* Copie todo o script que enviei
* Cole dentro do `nano`

No Linux normalmente cola com:

```
CTRL + SHIFT + V
```

ou botão direito.

***

## 3. Salvar o arquivo

No `nano`:

* Pressione:

```
CTRL + O
```

(Write Out)

Depois:

```
ENTER
```

para confirmar.

***

## 4. Sair do editor

Pressione:

```
CTRL + X
```

***

## 5. Dar permissão de execução

Agora execute:

```
chmod +x setup-git.sh
```

Isso transforma o arquivo em executável.

***

## 6. Executar o script

Execute:

```
./setup-git.sh
```

***

## O que vai acontecer

O script irá:

* pedir seu nome
* pedir seu email
* configurar Git globalmente
* criar aliases
* configurar `.gitignore`
* opcionalmente gerar chave SSH

***

## Como verificar se funcionou

Execute:

```
git config --global --list
```

Você verá todas as configurações aplicadas.

***

## Onde o Git salva essas configs

Tudo fica no arquivo:

```
~/.gitconfig
```

Você pode visualizar com:

```
cat ~/.gitconfig
```

***

## Dica importante

Antes de rodar, confirme que o Git está instalado:

```
git --version
```

Se aparecer algo como:

```
git version 2.x.x
```

está tudo certo.

***

## Se o Git não estiver instalado

### Ubuntu / Debian

```
sudo apt install git
```

***

### Fedora

```
sudo dnf install git
```

***

### Arch

```
sudo pacman -S git
```

***

### macOS

Instale via:

[Homebrew](https://brew.sh/?utm_source=chatgpt.com)

Depois:

```
brew install git
```

### E no Windows?

Tá de sacanagem, guerreiro. :joy:
