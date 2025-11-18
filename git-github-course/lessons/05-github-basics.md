# Урок 5: Основы GitHub

## 📌 Что вы узнаете в этом уроке

- Что такое GitHub и зачем он нужен
- Создание аккаунта и репозитория на GitHub
- Работа с удаленными репозиториями (remote)
- Push и Pull — отправка и получение изменений
- Fork и Clone — копирование репозиториев
- README и документация
- GitHub Issues и Projects
- GitHub Pages для хостинга сайтов

---

## 🌐 Что такое GitHub?

**GitHub** — это веб-платформа для хостинга Git-репозиториев и совместной разработки.

### Git ≠ GitHub

```
Git           →  Система контроля версий (программа на вашем компьютере)
GitHub        →  Веб-сервис для размещения Git-репозиториев
```

**Аналогия:**
- Git = Microsoft Word
- GitHub = Google Docs (место для хранения и совместной работы)

### Альтернативы GitHub

- **GitLab** — похож на GitHub, можно развернуть на своем сервере
- **Bitbucket** — от Atlassian, интеграция с Jira
- **Gitea** — легковесная self-hosted альтернатива
- **SourceForge** — старая платформа для Open Source

### Зачем нужен GitHub?

1. ☁️ **Облачное хранилище** для кода
2. 👥 **Совместная работа** над проектами
3. 📱 **Портфолио** для разработчиков
4. 🔍 **Обнаружение** Open Source проектов
5. 📚 **Документация** и Wiki
6. 🤖 **CI/CD** через GitHub Actions
7. 🌍 **Хостинг** статических сайтов (GitHub Pages)
8. 💬 **Обсуждения** через Issues и Discussions

---

## 🎯 Создание аккаунта на GitHub

### Шаг 1: Регистрация

1. Откройте [github.com](https://github.com)
2. Нажмите **Sign up**
3. Введите email, пароль, username
4. Пройдите верификацию

**Советы по выбору username:**
- ✅ Профессионально звучащий (ivan-developer, не xx_cool_hacker_xx)
- ✅ Легко запоминающийся
- ✅ Соответствует вашему имени или бренду
- ⚠️ Username сложно изменить потом!

### Шаг 2: Настройка профиля

1. Добавьте **аватар** (фото или профессиональная картинка)
2. Заполните **Bio** (краткая информация о вас)
3. Укажите **локацию** (опционально)
4. Добавьте **сайт** или **Twitter** (опционально)

### Шаг 3: План

GitHub предлагает:
- **Free** — неограниченные публичные и приватные репозитории
- **Pro** — дополнительные функции ($4/месяц)
- **Team/Enterprise** — для команд и компаний

Для обучения достаточно **Free** плана!

---

## 📦 Создание репозитория на GitHub

### Способ 1: Через веб-интерфейс

1. Нажмите **+** в верхнем правом углу → **New repository**
2. Заполните:
   - **Repository name**: `my-first-repo`
   - **Description**: "Мой первый репозиторий на GitHub"
   - **Public** / **Private**: выберите Public
   - ✅ **Add a README file**
   - **Add .gitignore**: выберите шаблон (например, Python)
   - **Choose a license**: MIT (для Open Source)
3. Нажмите **Create repository**

**Готово!** Ваш репозиторий создан: `https://github.com/username/my-first-repo`

### Способ 2: Из локального репозитория

Если у вас уже есть локальный репозиторий:

```bash
# 1. Создайте пустой репозиторий на GitHub (без README)

# 2. Добавьте remote
git remote add origin git@github.com:username/my-first-repo.git

# 3. Отправьте код
git push -u origin main
```

---

## 🔗 Работа с удаленными репозиториями (Remote)

**Remote** — это ссылка на удаленный репозиторий (на GitHub, GitLab, и т.д.).

### Просмотр remotes

```bash
# Список remotes
git remote

# Подробная информация
git remote -v
```

**Результат:**
```
origin  git@github.com:username/my-first-repo.git (fetch)
origin  git@github.com:username/my-first-repo.git (push)
```

**origin** — стандартное имя для основного remote.

### Добавление remote

```bash
# HTTPS
git remote add origin https://github.com/username/repo.git

# SSH (рекомендуется)
git remote add origin git@github.com:username/repo.git

# Другой remote
git remote add upstream git@github.com:original-author/repo.git
```

### Изменение remote URL

```bash
# Изменить URL
git remote set-url origin git@github.com:username/new-repo.git

# Переименовать remote
git remote rename origin my-origin

# Удалить remote
git remote remove origin
```

### Просмотр информации о remote

```bash
git remote show origin
```

**Результат:**
```
* remote origin
  Fetch URL: git@github.com:username/repo.git
  Push  URL: git@github.com:username/repo.git
  HEAD branch: main
  Remote branches:
    main        tracked
    feature-xyz tracked
  Local branch configured for 'git pull':
    main merges with remote main
  Local ref configured for 'git push':
    main pushes to main (up to date)
```

---

## ⬆️ Push — отправка изменений на GitHub

**Push** — отправка ваших локальных коммитов на удаленный репозиторий.

### Базовый push

```bash
# Отправить ветку main на remote origin
git push origin main

# Если установлено отслеживание (после git push -u)
git push
```

### Первый push (установка отслеживания)

```bash
# -u устанавливает upstream (отслеживание)
git push -u origin main

# Теперь можно просто:
git push
git pull
```

### Push новой ветки

```bash
# Создали новую ветку локально
git switch -c feature-navbar

# Отправляем на GitHub
git push -u origin feature-navbar
```

### Push всех веток

```bash
# Отправить все локальные ветки
git push --all origin
```

### Push тегов

```bash
# Отправить конкретный тег
git push origin v1.0.0

# Отправить все теги
git push --tags
```

### Принудительный push (опасно!)

```bash
# Перезаписать историю на сервере (будьте осторожны!)
git push --force origin main

# Более безопасный вариант (откажется, если есть новые коммиты)
git push --force-with-lease origin main
```

**⚠️ Внимание:**
- `--force` перезаписывает историю на сервере
- Может привести к потере коммитов коллег
- Используйте только если уверены!

---

## ⬇️ Pull — получение изменений с GitHub

**Pull** — получение изменений с удаленного репозитория и слияние с вашей веткой.

### Базовый pull

```bash
# Получить и слить изменения из origin/main
git pull origin main

# Если установлено отслеживание
git pull
```

**Что происходит при pull:**
```bash
git pull = git fetch + git merge
```

### Fetch — только скачать изменения

```bash
# Скачать изменения, но не сливать
git fetch origin

# Посмотреть, что изменилось
git log origin/main

# Слить вручную
git merge origin/main
```

### Pull с rebase

```bash
# Вместо merge сделать rebase
git pull --rebase origin main
```

**Разница:**

```
Обычный pull (merge):
local:  A ── B ── C
              ╲   ╲
remote:        D ── M (merge commit)

Pull с rebase:
local:  A ── B ── D' ── C'
```

Rebase создает более чистую линейную историю.

### Настройка pull по умолчанию

```bash
# Всегда использовать rebase
git config --global pull.rebase true

# Всегда использовать merge
git config --global pull.rebase false

# Только fast-forward (безопаснее)
git config --global pull.ff only
```

---

## 🍴 Fork — создание копии репозитория

**Fork** — это копия чужого репозитория в ваш аккаунт.

### Зачем нужен fork?

- 💡 Предложить изменения в чужой проект (Open Source вклад)
- 🔧 Создать свою версию проекта
- 📚 Сохранить копию для обучения

### Как сделать fork

1. Откройте репозиторий на GitHub (например, `github.com/torvalds/linux`)
2. Нажмите кнопку **Fork** в верхнем правом углу
3. Выберите свой аккаунт
4. Готово! Копия создана: `github.com/ваш-username/linux`

### Работа с fork

```bash
# 1. Клонировать ваш fork
git clone git@github.com:ваш-username/linux.git
cd linux

# 2. Добавить оригинальный репозиторий как upstream
git remote add upstream git@github.com:torvalds/linux.git

# 3. Проверить remotes
git remote -v
```

**Результат:**
```
origin    git@github.com:ваш-username/linux.git (fetch)
origin    git@github.com:ваш-username/linux.git (push)
upstream  git@github.com:torvalds/linux.git (fetch)
upstream  git@github.com:torvalds/linux.git (push)
```

### Синхронизация fork с оригиналом

```bash
# Получить изменения из оригинала
git fetch upstream

# Переключиться на main
git switch main

# Слить изменения из upstream
git merge upstream/main

# Отправить обновления в ваш fork
git push origin main
```

---

## 📥 Clone — клонирование репозитория

**Clone** — создание локальной копии репозитория.

### Клонирование через SSH

```bash
git clone git@github.com:username/repo.git
```

### Клонирование через HTTPS

```bash
git clone https://github.com/username/repo.git
```

### Клонирование в конкретную папку

```bash
git clone git@github.com:username/repo.git my-folder
```

### Клонирование конкретной ветки

```bash
git clone -b develop git@github.com:username/repo.git
```

### Поверхностное клонирование (shallow clone)

```bash
# Клонировать только последний коммит (быстрее, меньше места)
git clone --depth 1 git@github.com:username/repo.git

# Полезно для больших репозиториев
git clone --depth 1 git@github.com:torvalds/linux.git
```

---

## 📝 README и документация

**README.md** — лицо вашего проекта на GitHub!

### Структура хорошего README

```markdown
# Название проекта

Краткое описание проекта в 1-2 предложениях.

## 🚀 Возможности

- Фича 1
- Фича 2
- Фича 3

## 📦 Установка

\`\`\`bash
npm install my-package
\`\`\`

## 🎯 Использование

\`\`\`javascript
const myPackage = require('my-package');
myPackage.doSomething();
\`\`\`

## 🤝 Вклад в проект

Pull requests приветствуются! Для больших изменений сначала откройте issue.

## 📄 Лицензия

[MIT](https://choosealicense.com/licenses/mit/)
```

### Элементы README

1. **Заголовок** — название проекта
2. **Описание** — что делает проект
3. **Badges** — статус сборки, версия, лицензия
4. **Скриншоты** — если это UI проект
5. **Установка** — как установить
6. **Использование** — примеры кода
7. **API** — документация (для библиотек)
8. **Тесты** — как запустить тесты
9. **Вклад** — как помочь проекту
10. **Лицензия** — условия использования

### Badges (значки)

```markdown
![Build Status](https://img.shields.io/github/workflow/status/user/repo/CI)
![Version](https://img.shields.io/github/v/release/user/repo)
![License](https://img.shields.io/github/license/user/repo)
![Stars](https://img.shields.io/github/stars/user/repo)
```

Создать badges: [shields.io](https://shields.io)

### Другие файлы документации

```
проект/
├── README.md              # Основная документация
├── LICENSE                # Лицензия
├── CONTRIBUTING.md        # Руководство для контрибьюторов
├── CODE_OF_CONDUCT.md     # Кодекс поведения
├── CHANGELOG.md           # История изменений
└── docs/                  # Детальная документация
    ├── installation.md
    ├── api.md
    └── examples.md
```

---

## 🐛 GitHub Issues — система отслеживания задач

**Issues** — это баг-трекер и система управления задачами.

### Создание Issue

1. Откройте репозиторий на GitHub
2. Перейдите на вкладку **Issues**
3. Нажмите **New issue**
4. Заполните:
   - **Title**: краткое описание
   - **Comment**: подробное описание с примерами
   - **Labels**: bug, enhancement, question, и т.д.
   - **Assignees**: кому назначено
   - **Projects**: привязка к проекту
5. Нажмите **Submit new issue**

### Примеры хороших Issues

**Bug Report:**
```markdown
## Описание
При клике на кнопку "Сохранить" приложение падает.

## Шаги для воспроизведения
1. Открыть страницу профиля
2. Изменить имя
3. Нажать "Сохранить"

## Ожидаемое поведение
Данные должны сохраниться

## Актуальное поведение
Приложение показывает ошибку 500

## Окружение
- Браузер: Chrome 120
- ОС: Windows 11
- Версия приложения: 1.2.3

## Скриншоты
[прикрепить скриншот]
```

**Feature Request:**
```markdown
## Описание
Добавить возможность экспорта данных в PDF

## Обоснование
Пользователи часто просят эту функцию для печати отчетов

## Предлагаемое решение
Кнопка "Экспорт в PDF" в разделе отчетов

## Альтернативы
Экспорт в CSV (но это менее удобно для печати)
```

### Ссылки в Issues

```markdown
# Упоминание пользователя
@username, можешь посмотреть?

# Ссылка на Issue
См. #42

# Ссылка на PR
Исправлено в #43

# Закрытие Issue из коммита
git commit -m "Fix login bug, closes #42"
# или
git commit -m "Fixes #42"
```

Коммит с `closes #42` автоматически закроет Issue #42!

---

## 📊 GitHub Projects — управление проектами

**Projects** — это доски в стиле Kanban для организации работы.

### Создание проекта

1. Перейдите на вкладку **Projects**
2. Нажмите **New project**
3. Выберите шаблон:
   - **Board** — Kanban доска
   - **Table** — табличный вид
   - **Roadmap** — временная шкала
4. Добавьте Issues в проект

### Пример структуры Kanban

```
┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐
│  Backlog │  │ To Do    │  │ In Progress│ │  Done    │
├──────────┤  ├──────────┤  ├──────────┤  ├──────────┤
│ Issue #10│  │ Issue #5 │  │ Issue #3 │  │ Issue #1 │
│ Issue #11│  │ Issue #7 │  │ Issue #4 │  │ Issue #2 │
│ Issue #12│  │          │  │          │  │          │
└──────────┘  └──────────┘  └──────────┘  └──────────┘
```

---

## 🌐 GitHub Pages — хостинг сайтов

**GitHub Pages** — бесплатный хостинг статических сайтов.

### Создание сайта

**Вариант 1: Страница пользователя**

1. Создайте репозиторий `username.github.io`
2. Добавьте `index.html`
3. Ваш сайт: `https://username.github.io`

**Вариант 2: Страница проекта**

1. В любом репозитории создайте ветку `gh-pages`
2. Добавьте `index.html`
3. Settings → Pages → Source: gh-pages
4. Ваш сайт: `https://username.github.io/repo-name`

### Пример: простой сайт

```bash
# 1. Создайте репозиторий username.github.io
# (замените username на ваш GitHub username)

# 2. Клонируйте его
git clone git@github.com:username/username.github.io.git
cd username.github.io

# 3. Создайте index.html
cat > index.html << 'EOF'
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Мой сайт</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            max-width: 800px;
            margin: 50px auto;
            padding: 20px;
        }
    </style>
</head>
<body>
    <h1>Привет, мир!</h1>
    <p>Это мой первый сайт на GitHub Pages!</p>
</body>
</html>
EOF

# 4. Закоммитьте и отправьте
git add index.html
git commit -m "Первая версия сайта"
git push

# 5. Откройте https://username.github.io
```

### Использование Jekyll

GitHub Pages поддерживает Jekyll — генератор статических сайтов:

```bash
# _config.yml
title: Мой блог
description: Блог о программировании

# index.md
---
layout: home
---

# Добро пожаловать на мой блог!
```

---

## 🎯 Практический пример: полный цикл

Создадим проект и опубликуем на GitHub:

```bash
# 1. Создаем локальный проект
mkdir awesome-calculator
cd awesome-calculator
git init

# 2. Создаем файлы
cat > index.html << 'EOF'
<!DOCTYPE html>
<html>
<head>
    <title>Калькулятор</title>
</head>
<body>
    <h1>Простой калькулятор</h1>
    <input type="number" id="num1">
    <input type="number" id="num2">
    <button onclick="calculate()">Сложить</button>
    <p id="result"></p>
    <script src="script.js"></script>
</body>
</html>
EOF

cat > script.js << 'EOF'
function calculate() {
    const num1 = parseFloat(document.getElementById('num1').value);
    const num2 = parseFloat(document.getElementById('num2').value);
    const result = num1 + num2;
    document.getElementById('result').textContent = 'Результат: ' + result;
}
EOF

cat > README.md << 'EOF'
# Awesome Calculator

Простой веб-калькулятор на JavaScript.

## Использование

Откройте `index.html` в браузере.
EOF

# 3. Первый коммит
git add .
git commit -m "Initial commit: добавлен калькулятор"

# 4. Создаем репозиторий на GitHub
# (через веб-интерфейс: New repository → awesome-calculator)

# 5. Добавляем remote и отправляем
git remote add origin git@github.com:username/awesome-calculator.git
git push -u origin main

# 6. Публикуем на GitHub Pages
git switch -c gh-pages
git push -u origin gh-pages

# 7. Открываем https://username.github.io/awesome-calculator
```

---

## 📋 Шпаргалка: GitHub команды

```bash
# Remote
git remote -v                           # список remotes
git remote add origin <url>             # добавить remote
git remote set-url origin <url>         # изменить URL

# Push
git push origin main                    # отправить ветку
git push -u origin main                 # отправить и отслеживать
git push --all                          # отправить все ветки
git push --tags                         # отправить теги

# Pull
git pull origin main                    # получить и слить
git pull --rebase                       # получить и сделать rebase
git fetch origin                        # только скачать

# Clone
git clone <url>                         # клонировать
git clone -b develop <url>              # клонировать ветку
git clone --depth 1 <url>               # shallow clone
```

---

## 🔜 Что дальше?

Вы освоили основы GitHub! Теперь вы знаете:
- ✅ Как создавать репозитории на GitHub
- ✅ Как отправлять и получать изменения
- ✅ Что такое Fork и Clone
- ✅ Как писать хороший README
- ✅ Как использовать Issues
- ✅ Как опубликовать сайт на GitHub Pages

Следующий шаг — научиться работать в команде с Pull Requests!

**Следующий урок:** [Совместная работа и Pull Requests](06-collaboration.md)

---

[← Предыдущий урок: Работа с ветками](04-branches.md) | [Назад к оглавлению](../README.md) | [Следующий урок: Совместная работа →](06-collaboration.md)
