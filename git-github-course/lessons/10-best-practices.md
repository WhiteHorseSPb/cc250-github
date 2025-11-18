# Урок 10: Лучшие практики и профессиональные приёмы

## 📌 Что вы узнаете в этом уроке

- Правила написания commit messages
- Атомарные коммиты
- Организация репозитория
- Безопасность в Git
- Git Hooks и автоматизация
- GitHub Actions основы
- Производительность
- Культура работы с Git в команде

---

## ✍️ Commit Messages

### Золотые правила

**1. Формат:** Краткий заголовок + подробное описание

```
<тип>: <краткое описание> (макс 50 символов)

<подробное описание> (опционально)
- Что изменилось
- Почему изменилось
- Какие последствия

<footer> (опционально)
Closes #123
```

**2. Типы коммитов (Conventional Commits)**

```
feat:     новая функциональность
fix:      исправление бага
docs:     изменения в документации
style:    форматирование, пропущенные точки с запятой, и т.д.
refactor: рефакторинг кода
test:     добавление тестов
chore:    обновление сборки, зависимостей
perf:     улучшение производительности
ci:       изменения CI/CD
build:    изменения сборки
revert:   откат предыдущего коммита
```

### Примеры хороших commit messages

**✅ Хорошо:**

```
feat: add user authentication with JWT

Implemented JWT-based authentication system:
- Created login/logout endpoints
- Added middleware for token validation
- Implemented refresh token mechanism

Security considerations:
- Tokens expire after 1 hour
- Refresh tokens stored in httpOnly cookies

Closes #42
```

```
fix: resolve memory leak in user list component

The component was not properly cleaning up event listeners
on unmount, causing memory to grow over time.

Added cleanup in useEffect return function.

Fixes #156
```

```
docs: update installation instructions for Windows

Added section about WSL2 requirements and updated
screenshots for Windows 11.
```

**❌ Плохо:**

```
update stuff
```

```
fix bug
```

```
WIP
```

```
asdfasdf
```

```
Fixed the thing that John mentioned in standup
```

### Шаблон commit message

Создайте шаблон:

```bash
# Создать файл шаблона
cat > ~/.gitmessage << 'EOF'
# <тип>: <краткое описание>

# <подробное описание>
# - Что изменилось
# - Почему

# Closes #
EOF

# Настроить Git использовать шаблон
git config --global commit.template ~/.gitmessage
```

Теперь `git commit` откроет редактор с этим шаблоном.

---

## ⚛️ Атомарные коммиты

**Атомарный коммит** = один логический блок изменений.

### Принцип

✅ **Один коммит = одна идея**

```
✅ Хорошо (атомарные):
- "feat: add user login"
- "feat: add user logout"
- "test: add tests for auth"

❌ Плохо (не атомарный):
- "add login, logout, fix header, update README"
```

### Преимущества

- 🔍 Легче найти когда появился баг
- ↩️ Легче откатить конкретное изменение
- 📚 История понятнее
- 👀 Code review проще

### Как делать атомарные коммиты

```bash
# Плохой подход: закоммитить всё сразу
git add .
git commit -m "Various changes"

# Хороший подход: коммитить по частям
git add auth.js
git commit -m "feat: add login function"

git add logout.js
git commit -m "feat: add logout function"

git add auth.test.js
git commit -m "test: add auth tests"

# Или с интерактивным staging
git add -p
# y/n для каждого блока изменений
```

---

## 📁 Организация репозитория

### Структура файлов

```
project/
├── .github/
│   ├── workflows/          # GitHub Actions
│   ├── ISSUE_TEMPLATE/     # Шаблоны Issues
│   └── PULL_REQUEST_TEMPLATE.md
├── docs/                   # Документация
│   ├── api.md
│   ├── installation.md
│   └── contributing.md
├── src/                    # Исходный код
│   ├── components/
│   ├── utils/
│   └── index.js
├── tests/                  # Тесты
├── .gitignore
├── .gitattributes
├── README.md
├── LICENSE
├── CHANGELOG.md
├── CONTRIBUTING.md
└── CODE_OF_CONDUCT.md
```

### README.md

**Обязательные секции:**

```markdown
# Project Name

Brief description

## Features
## Installation
## Usage
## Documentation
## Contributing
## License
```

### .gitignore

**Используйте шаблоны:**

```bash
# Node.js
curl https://raw.githubusercontent.com/github/gitignore/main/Node.gitignore >> .gitignore

# Python
curl https://raw.githubusercontent.com/github/gitignore/main/Python.gitignore >> .gitignore

# Или используйте gitignore.io
curl https://www.toptal.com/developers/gitignore/api/node,visualstudiocode,macos >> .gitignore
```

**Типичный .gitignore:**

```gitignore
# Dependencies
node_modules/
vendor/

# Build artifacts
dist/
build/
*.pyc
*.class

# Environment
.env
.env.local
secrets.json

# IDE
.vscode/
.idea/
*.swp

# OS
.DS_Store
Thumbs.db

# Logs
*.log
logs/

# Testing
coverage/
.nyc_output/
```

### .gitattributes

Для нормализации line endings и других настроек:

```gitattributes
# Автоматическая нормализация line endings
* text=auto

# Явно указать text файлы
*.js text
*.css text
*.html text
*.md text

# Явно указать binary файлы
*.png binary
*.jpg binary
*.gif binary
*.ico binary
*.mov binary
*.mp4 binary
*.pdf binary

# Diff для конкретных форматов
*.ipynb diff=jupyternotebook
*.md diff=markdown

# Export ignore
.gitattributes export-ignore
.gitignore export-ignore
```

---

## 🔒 Безопасность

### 1. Никогда не коммитьте секреты

```bash
# ❌ НИКОГДА не делайте так:
git add .env
git commit -m "Add config"

# ✅ Используйте переменные окружения
# .env.example (коммитить можно)
DATABASE_URL=postgresql://localhost/mydb
API_KEY=your_api_key_here

# .env (в .gitignore)
DATABASE_URL=postgresql://user:password@prod-server/mydb
API_KEY=actual_secret_key_123456
```

### 2. Проверка перед commit

```bash
# Pre-commit hook для проверки секретов
cat > .git/hooks/pre-commit << 'EOF'
#!/bin/sh

# Список паттернов для поиска
PATTERNS=(
    'password'
    'api_key'
    'secret'
    'token'
    'credentials'
    'private_key'
)

# Проверить staged файлы
for pattern in "${PATTERNS[@]}"; do
    if git diff --cached | grep -i "$pattern"; then
        echo "⚠️  Найдено: $pattern"
        echo "Убедитесь, что не коммитите секреты!"
        exit 1
    fi
done

echo "✅ Проверка безопасности пройдена"
EOF

chmod +x .git/hooks/pre-commit
```

### 3. Используйте git-secrets

```bash
# Установка
brew install git-secrets  # macOS
# или
sudo apt install git-secrets  # Ubuntu

# Настройка
cd your-repo
git secrets --install
git secrets --register-aws  # для AWS ключей

# Добавить свои паттерны
git secrets --add 'password\s*=\s*.+'
```

### 4. Подписывайте коммиты (GPG)

```bash
# Создать GPG ключ
gpg --full-generate-key

# Посмотреть ключи
gpg --list-secret-keys --keyid-format=long

# Настроить Git
git config --global user.signingkey YOUR_KEY_ID
git config --global commit.gpgsign true

# Добавить ключ на GitHub
gpg --armor --export YOUR_KEY_ID
# Скопировать и добавить в GitHub Settings → GPG keys

# Подписанный коммит
git commit -S -m "Signed commit"
```

---

## 🤖 Автоматизация с Hooks

### Популярные hooks

**pre-commit** — перед коммитом

```bash
#!/bin/sh
# .git/hooks/pre-commit

# Форматирование кода
npm run format

# Линтер
npm run lint

# Тесты
npm test

if [ $? -ne 0 ]; then
    echo "❌ Pre-commit проверки не прошли"
    exit 1
fi

echo "✅ Pre-commit проверки пройдены"
```

**commit-msg** — проверка сообщения

```bash
#!/bin/sh
# .git/hooks/commit-msg

commit_msg=$(cat "$1")

# Проверить формат Conventional Commits
if ! echo "$commit_msg" | grep -qE '^(feat|fix|docs|style|refactor|test|chore|perf|ci|build|revert)(\(.+\))?: .+'; then
    echo "❌ Неверный формат commit message!"
    echo "Используйте: type(scope): description"
    echo "Пример: feat(auth): add login"
    exit 1
fi

# Проверить длину первой строки
first_line=$(echo "$commit_msg" | head -n 1)
if [ ${#first_line} -gt 72 ]; then
    echo "❌ Первая строка слишком длинная (>72 символов)"
    exit 1
fi

echo "✅ Commit message валиден"
```

**pre-push** — перед push

```bash
#!/bin/sh
# .git/hooks/pre-push

branch=$(git rev-parse --abbrev-ref HEAD)

# Запретить push в main
if [ "$branch" = "main" ]; then
    echo "❌ Прямой push в main запрещен!"
    echo "Используйте Pull Request"
    exit 1
fi

# Запустить полный набор тестов
npm run test:all

echo "✅ Pre-push проверки пройдены"
```

### Husky для управления hooks

```bash
# Установка
npm install --save-dev husky
npx husky install

# Добавить в package.json
npm set-script prepare "husky install"

# Создать hooks
npx husky add .husky/pre-commit "npm run lint"
npx husky add .husky/pre-push "npm test"
npx husky add .husky/commit-msg 'npx --no -- commitlint --edit "$1"'
```

---

## 🚀 GitHub Actions (CI/CD)

### Базовый workflow

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'

      - name: Install dependencies
        run: npm ci

      - name: Run linter
        run: npm run lint

      - name: Run tests
        run: npm test

      - name: Build
        run: npm run build
```

### Автоматический deploy

```yaml
# .github/workflows/deploy.yml
name: Deploy

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v3

      - name: Deploy to production
        run: |
          # Ваш скрипт деплоя
          ./deploy.sh
        env:
          DEPLOY_KEY: ${{ secrets.DEPLOY_KEY }}
```

### Автоматический release

```yaml
# .github/workflows/release.yml
name: Release

on:
  push:
    tags:
      - 'v*'

jobs:
  release:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v3

      - name: Create Release
        uses: actions/create-release@v1
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        with:
          tag_name: ${{ github.ref }}
          release_name: Release ${{ github.ref }}
          draft: false
          prerelease: false
```

---

## ⚡ Производительность

### 1. Shallow clone для больших репозиториев

```bash
# Клонировать только последний коммит
git clone --depth 1 https://github.com/torvalds/linux.git

# Получить больше истории позже
git fetch --depth=100
```

### 2. Частичный clone (sparse checkout)

```bash
# Клонировать только определенные папки
git clone --filter=blob:none --sparse https://github.com/user/repo.git
cd repo
git sparse-checkout init --cone
git sparse-checkout set src/components
```

### 3. Использовать .gitattributes для больших файлов

```gitattributes
# Использовать Git LFS для больших файлов
*.psd filter=lfs diff=lfs merge=lfs -text
*.ai filter=lfs diff=lfs merge=lfs -text
*.mp4 filter=lfs diff=lfs merge=lfs -text
```

### 4. Оптимизация репозитория

```bash
# Регулярная очистка
git gc --aggressive --prune=now

# Проверка целостности
git fsck --full

# Подсчет объектов
git count-objects -vH
```

---

## 👥 Культура работы с Git в команде

### 1. Code Review Guidelines

**Для автора PR:**
- Делайте PR маленькими (< 400 строк)
- Добавьте описание и контекст
- Самостоятельно проверьте свой код перед созданием PR
- Отвечайте на комментарии быстро
- Не воспринимайте критику лично

**Для reviewer:**
- Будьте конструктивны и вежливы
- Хвалите хороший код
- Объясняйте "почему", не только "что"
- Различайте "должно быть исправлено" и "можно улучшить"
- Отвечайте быстро (в течение дня)

### 2. Ветвление

**Соглашения об именовании:**

```
feature/user-authentication
feature/payment-integration

fix/header-alignment
fix/memory-leak-in-list

hotfix/critical-security-issue

refactor/database-queries
refactor/component-structure

docs/api-documentation
docs/readme-update

test/unit-tests-auth
test/e2e-checkout-flow

chore/update-dependencies
chore/configure-eslint
```

### 3. Pull Request Template

```markdown
<!-- .github/PULL_REQUEST_TEMPLATE.md -->

## Описание
Краткое описание изменений

## Тип изменения
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Как тестировать
1. Шаг 1
2. Шаг 2
3. Ожидаемый результат

## Checklist
- [ ] Код следует style guide проекта
- [ ] Выполнен self-review
- [ ] Код прокомментирован
- [ ] Обновлена документация
- [ ] Нет новых warnings
- [ ] Добавлены тесты
- [ ] Все тесты проходят
- [ ] Зависимые PR уже слиты

## Скриншоты (если применимо)

## Related Issues
Closes #
```

### 4. Issue Template

```markdown
<!-- .github/ISSUE_TEMPLATE/bug_report.md -->

---
name: Bug Report
about: Create a report to help us improve
title: '[BUG] '
labels: bug
assignees: ''
---

**Описание бага**
Четкое описание проблемы.

**Шаги для воспроизведения**
1. Перейти на '...'
2. Кликнуть на '....'
3. Прокрутить до '....'
4. Увидеть ошибку

**Ожидаемое поведение**
Что должно было произойти.

**Скриншоты**
Если применимо, добавьте скриншоты.

**Окружение:**
 - OS: [e.g. iOS]
 - Browser [e.g. chrome, safari]
 - Version [e.g. 22]

**Дополнительный контекст**
Любая другая информация.
```

---

## 📋 Итоговая шпаргалка

### Ежедневные команды

```bash
# Начало дня
git switch main
git pull origin main
git switch -c feature/my-task

# Во время работы
git add -p              # интерактивное staging
git commit -m "..."     # атомарный коммит
git push -u origin feature/my-task

# Конец дня
git push origin feature/my-task
# Создать PR на GitHub
```

### Проверки перед commit

```bash
# Что будет закоммичено?
git status
git diff --staged

# Нет ли секретов?
git diff --staged | grep -i "password\|secret\|key"

# Линтер
npm run lint

# Тесты
npm test
```

### Проверки перед merge

```bash
# Обновлена ли ветка?
git fetch origin
git log origin/main..HEAD

# Все ли тесты проходят?
npm test

# Нет ли конфликтов?
git merge --no-commit --no-ff origin/main
git merge --abort
```

---

## 🎓 Ресурсы для продолжения обучения

### Документация
- [Official Git Documentation](https://git-scm.com/doc)
- [GitHub Docs](https://docs.github.com)
- [Atlassian Git Tutorials](https://www.atlassian.com/git/tutorials)

### Книги
- **Pro Git** (бесплатно) - Scott Chacon
- **Git Pocket Guide** - Richard E. Silverman

### Интерактивные курсы
- [Learn Git Branching](https://learngitbranching.js.org/)
- [GitHub Learning Lab](https://lab.github.com/)
- [Katacoda Git Scenarios](https://www.katacoda.com/courses/git)

### Инструменты
- [GitKraken](https://www.gitkraken.com/) - GUI клиент
- [Sourcetree](https://www.sourcetreeapp.com/) - бесплатный GUI
- [tig](https://jonas.github.io/tig/) - терминальный интерфейс
- [lazygit](https://github.com/jesseduffield/lazygit) - TUI

---

## 🎯 Итоги курса

Поздравляем! Вы прошли полный курс по Git и GitHub! 🎉

### Что вы теперь умеете:

**Уровень 1 - Основы:**
- ✅ Создавать репозитории
- ✅ Делать коммиты
- ✅ Работать с ветками
- ✅ Сливать изменения

**Уровень 2 - GitHub:**
- ✅ Использовать GitHub
- ✅ Создавать Pull Requests
- ✅ Делать Code Review
- ✅ Работать в команде

**Уровень 3 - Продвинутый:**
- ✅ Использовать rebase
- ✅ Исправлять историю
- ✅ Восстанавливать потерянное
- ✅ Автоматизировать процессы

**Уровень 4 - Профессионал:**
- ✅ Выбирать workflow
- ✅ Следовать best practices
- ✅ Решать сложные проблемы
- ✅ Настраивать автоматизацию

### Следующие шаги:

1. **Практикуйтесь ежедневно**
   - Используйте Git во всех проектах
   - Экспериментируйте с командами

2. **Участвуйте в Open Source**
   - Найдите проект на GitHub
   - Начните с простых issues
   - Создавайте Pull Requests

3. **Делитесь знаниями**
   - Помогайте новичкам
   - Пишите статьи/туториалы
   - Выступайте на митапах

4. **Продолжайте учиться**
   - Изучайте продвинутые темы
   - Следите за новинками Git
   - Читайте исходный код интересных проектов

---

## 💬 Обратная связь

Если вы нашли ошибку или хотите улучшить курс:
- Создайте Issue
- Отправьте Pull Request
- Поделитесь своим опытом

**Удачи в изучении Git! 🚀**

---

[← Предыдущий урок: Troubleshooting](09-troubleshooting.md) | [Назад к оглавлению](../README.md)
