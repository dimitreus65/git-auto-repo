# ⚙️ GitHub Auto Repo

> Минимальный open-source скрипт для автоматического создания и пуша репозиториев
> через **GitHub API + SSH** без использования GitHub CLI (`gh`).

---

## 🚀 Возможности

- Создание репозитория через REST API GitHub
- Поддержка SSH alias (например, `github-work`)
- Полностью автономный — без `gh`
- Опции `--clean`, `--private` и `--account`
- Работает на Linux / macOS

---

---

## ⚙️ Подготовка

1. **Установите зависимости**

```bash
sudo apt install git curl jq -y      # Linux
brew install git jq                  # macOS
```

## 🧰 Установка

1. Склонируйте проект:

```bash
   git clone git@github.com:<username>/github-auto-repo.git
   cd github-auto-repo
```

2. Сделайте скрипт исполняемым:

```bash
   chmod +x scripts/setup-github-auto.sh
```

## ⚙️ Настройка

1️⃣ Добавьте SSH alias
Файл ~/.ssh/config:

```bash
  Host github-work
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_github_work
```

2️⃣ Создайте SSH-ключ(ели надо)

```bash
   ssh-keygen -t ed25519 -f ~/.ssh/id_github_work -C "you@workmail.com"
```

Добавьте ключ в GitHub:

[https://github.com/settings/keys](https://)

Проверьте соединение с GIT по ssh:
```bash
ssh -T <ACCOUNT> #ACCOUNT = github-work[github-personal|github-hobby]
```

3️⃣ Создайте GitHub Token

Создайте Personal Access Token (classic)

с правами repo и экспортируйте:

```bash
export GITHUB_TOKEN=ghp_xxxxxxxxxxxxxxxxx
```

💻 Использование

Создать публичный репозиторий:

```bash
bash scripts/setup-github-auto.sh --name my-repo
```

Создать приватный:

```bash
bash scripts/setup-github-auto.sh --name secret-repo --private
```

Очистить и пересоздать:

```bash
bash scripts/setup-github-auto.sh --name new-repo --clean
```

👥 Работа с несколькими аккаунтами

Если имеется несколько профилей (например, личный и рабочий),
можно выбрать, от какого аккаунта или организации
создавать репозиторий.

🔹 Пример для личного аккаунта

```bash
scripts/setup-github-auto.sh --name my-repo
```

(аккаунт определяется автоматически из GITHUB_TOKEN)

🔹 Пример для организации

```bash
scripts/setup-github-auto.sh --name org-repo --account mycompany
```

Если указать --account mycompany, скрипт создаст репозиторий
через API https://api.github.com/orgs/mycompany/repos,
а пуш выполнит по адресу: git@github-work:mycompany/org-repo.git

🧱 Пример вывода
🔍 Проверяю SSH-доступ к github-work...
👥 Использую указанный аккаунт: mycompany
📦 Создаю репозиторий 'warm-hat' для 'mycompany'...
✅ Репозиторий создан!
📤 Пушим в github-work:mycompany/warm-hat.git
✅ Успешно! Репозиторий доступен по ссылке:
🔗 https://github.com/mycompany/warm-hat

🧩 Структура проекта
github-auto-repo/
├── scripts/
│   └── setup-github-auto.sh
└── README.md

🧠 Зачем это нужно

Полностью автономное создание и пуш репозиториев

Работает в CI/CD, Docker, DevOps-скриптах

Не требует авторизации через браузер

Поддерживает несколько SSH-аккаунтов
