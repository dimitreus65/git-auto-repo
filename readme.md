📘 README.md (финальная версия)
# ⚙️ GitHub Auto Repo

> Минимальный open-source скрипт для автоматического создания и пуша репозиториев  
> через **GitHub API + SSH** без GitHub CLI (`gh`).

---

## 🚀 Возможности

✅ Создаёт репозиторий через REST API GitHub  
✅ Пушит через SSH-alias (например, `github-work`)  
✅ Не требует `gh`  
✅ Поддерживает флаги `--clean`, `--private` и `--account`  
✅ Работает на Linux / macOS  

---

## ⚙️ Установка

1. **Установи зависимости**

```bash
sudo apt install git curl jq -y      # Linux
brew install git jq                  # macOS
```

2. **Настрой SSH-alias**

2.1 ***Открой или создай ~/.ssh/config:***
```bash
Host github-work
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_github_work
```
2.2 ***Сгенерируй ключ (если нужно):***
```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_github_work -C "you@workmail.com"
```

3. **Добавь ключ в GitHub:**
🔗 https://github.com/settings/keys

3.1 ***Проверь соединение:***
```bash
ssh -T git@github-work
```
3.2 ***Создай GitHub Token***

- Перейди на 👉 https://github.com/settings/tokens/new
- Создай токен с правами repo, затем экспортируй его:
```bash
export GITHUB_TOKEN=ghp_xxxxxxxxxxxxxxxxxxxxx
```

## 💻 Использование
🔹 Создать публичный репозиторий (от своего имени)
```bash 
scripts/setup-github-auto.sh --name warm-hat
```
🔹 Создать приватный репозиторий
```bash 
scripts/setup-github-auto.sh --name warm-hat --private
``
🔹 Очистить и пересоздать .git
```bash 
scripts/setup-github-auto.sh --name warm-hat --clean
```
👥 Работа с несколькими аккаунтами

Если у тебя несколько профилей (например, личный и рабочий),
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
