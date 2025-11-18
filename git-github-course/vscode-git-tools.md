# Инструменты VSCode для работы с Git и GitHub

Полное руководство по настройке и использованию Git/GitHub в Visual Studio Code.

---

## 📦 Встроенные возможности VSCode

### 1. Source Control (Встроенный Git)

VSCode имеет мощную встроенную поддержку Git.

#### Основные возможности

**Панель Source Control:**
- Иконка ветки на левой панели (Ctrl/Cmd + Shift + G)
- Просмотр изменений
- Staging/Unstaging файлов
- Коммиты
- Синхронизация с remote

**Как использовать:**

```
1. Откройте Source Control панель (Ctrl+Shift+G)
2. Просмотрите измененные файлы
3. Наведите на файл:
   - '+' — добавить в staging
   - '↶' — отменить изменения
   - 'Split' — открыть diff
4. Введите commit message
5. Нажмите ✓ (Commit) или Ctrl+Enter
6. Используйте '...' для дополнительных команд
```

#### Интеграция в редакторе

**Gutter indicators (индикаторы в редакторе):**
- 🟢 Зеленая полоса — добавленные строки
- 🔵 Синяя полоса — измененные строки
- 🔺 Красный треугольник — удаленные строки

**Inline diff:**
- Наведите на индикатор → увидите предыдущую версию
- Клик → отменить изменение

**Команда Git из командной палитры:**
```
Ctrl/Cmd + Shift + P → Git: [команда]

Часто используемые:
- Git: Clone
- Git: Pull
- Git: Push
- Git: Checkout to...
- Git: Create Branch
- Git: Merge Branch
```

---

## 🔌 Лучшие расширения для Git

### 1. GitLens — Git supercharged

**Самое популярное расширение для Git!**

**Установка:**
```
Ext + X → искать "GitLens" → Install
```

**Возможности:**

#### Blame annotations
Показывает кто, когда и почему изменил каждую строку.

```javascript
function calculateTotal(items) {  ← John Doe, 3 days ago · feat: add calculator
    return items.reduce(...)       ← Jane Smith, 1 week ago · fix: handle empty array
}
```

**Настройка:**
```json
// settings.json
{
    "gitlens.currentLine.enabled": true,
    "gitlens.codeLens.enabled": true,
    "gitlens.hovers.currentLine.over": "line"
}
```

#### File History
- Правый клик на файле → "Open File History"
- Видите все коммиты, изменившие файл
- Можете сравнить любые версии

#### Line History
- Правый клик на строке → "Open Line History"
- История изменений конкретной строки!

#### Сравнение коммитов
- GitLens: Compare → выберите коммиты
- Видите diff между любыми версиями

#### Interactive Rebase Editor
```
Git: Rebase → GitLens откроет визуальный редактор
- Drag & drop для изменения порядка
- Выпадающий список для pick/squash/reword
```

**Полезные команды GitLens:**
```
Ctrl+Shift+P:
- GitLens: Show File History
- GitLens: Show Line History
- GitLens: Compare References
- GitLens: Search Commits
- GitLens: Show Commit Graph
```

**Настройки GitLens для профи:**

```json
{
    // Показывать blame в статус-баре
    "gitlens.statusBar.enabled": true,

    // Компактный режим File History
    "gitlens.views.fileHistory.compact": true,

    // Автоматически открывать сравнение
    "gitlens.diffWith": "previous",

    // Формат даты
    "gitlens.defaultDateFormat": "DD.MM.YYYY HH:mm",

    // Показывать изменения в строке
    "gitlens.currentLine.enabled": true,

    // CodeLens (ссылки над функциями)
    "gitlens.codeLens.authors.enabled": true,
    "gitlens.codeLens.recentChange.enabled": true
}
```

---

### 2. Git Graph

**Визуализация истории Git в виде графа.**

**Установка:**
```
Extensions → "Git Graph"
```

**Возможности:**

- 📊 Красивый граф коммитов
- 🔍 Поиск по коммитам
- 🏷️ Управление тегами
- 🌿 Создание/удаление веток
- 🔄 Merge/Rebase из UI
- 👀 Просмотр diff

**Как использовать:**

1. Откройте командную палитру: Ctrl+Shift+P
2. "Git Graph: View Git Graph"
3. Или клик на "Git Graph" в статус-баре

**Действия в Git Graph:**

```
Правый клик на коммите:
- Checkout
- Create Branch
- Cherry Pick
- Revert
- View Details
- Copy Hash

Правый клик на ветке:
- Checkout
- Merge into current branch
- Rebase current branch on...
- Delete Branch
- Rename Branch
```

**Настройки:**

```json
{
    "git-graph.showStatusBarItem": true,
    "git-graph.defaultColumnVisibility": {
        "Author": true,
        "Commit Date": true,
        "Description": true
    }
}
```

---

### 3. GitHub Pull Requests and Issues

**Официальное расширение GitHub.**

**Установка:**
```
Extensions → "GitHub Pull Requests and Issues"
```

**Возможности:**

#### Работа с Pull Requests прямо в VSCode

**Создание PR:**
```
1. Создайте ветку и коммиты
2. Ctrl+Shift+P → "GitHub Pull Requests: Create Pull Request"
3. Заполните форму
4. Создайте PR не выходя из VSCode!
```

**Просмотр PR:**
```
1. Боковая панель → GitHub icon
2. Видите список PR
3. Клик → открывает PR
4. Можете:
   - Просмотреть изменения
   - Оставить комментарии
   - Approve/Request Changes
   - Merge
```

**Review процесс:**
```
1. Откройте PR в панели
2. "Description" — описание PR
3. "Changes" — все измененные файлы
4. Клик на файл → diff view
5. Hover на строке → '+' → Add Comment
6. "Conversations" — все комментарии
```

#### Работа с Issues

**Просмотр Issues:**
```
Панель GitHub → Issues
- Видите все issues
- Можете фильтровать
- Клик → открывает детали
```

**Создание Issue:**
```
Ctrl+Shift+P → "GitHub Issues: Create Issue"
- Заполните форму
- Создайте issue
```

**Связь issue с кодом:**
```
В коммите: "Fix #42" → автоматически закроет issue #42
```

**Настройки:**

```json
{
    "githubPullRequests.showInSCM": true,
    "githubIssues.issueBranchTitle": "issues/${issueNumber}-${sanitizedIssueTitle}",
    "githubPullRequests.pullRequestDescription": "template"
}
```

---

### 4. Git History

**Просмотр и поиск по истории Git.**

**Установка:**
```
Extensions → "Git History"
```

**Возможности:**

- 📜 История файла/строки
- 🔍 Поиск коммитов
- 📊 Сравнение версий
- 👥 Поиск по автору

**Команды:**

```
Правый клик в файле:
- Git: View File History
- Git: View Line History
- Git: View Branch History

Ctrl+Shift+P:
- Git: View History
- Git: Search History
```

**Использование:**

```
1. Правый клик на файле → Git: View File History
2. Видите все коммиты, изменившие файл
3. Клик на коммит:
   - View Details — детали коммита
   - View Changes — что изменилось
   - Compare — сравнить версии
```

---

### 5. GitLab Workflow

**Для пользователей GitLab.**

**Установка:**
```
Extensions → "GitLab Workflow"
```

**Возможности:**

- Работа с Merge Requests
- Просмотр GitLab Issues
- CI/CD Pipeline статус
- Создание snippets

---

### 6. Git Blame

**Простое расширение для blame.**

**Установка:**
```
Extensions → "Git Blame"
```

**Возможности:**

- Показывает git blame в статус-баре
- Быстрый просмотр автора изменений

**Настройки:**

```json
{
    "gitblame.statusBarMessageFormat": "${author.name} (${time.ago})",
    "gitblame.statusBarMessageClickAction": "Commit Info"
}
```

---

## ⚙️ Настройка VSCode для Git

### settings.json

Оптимальные настройки для работы с Git:

```json
{
    // === Git базовые настройки ===
    "git.enabled": true,
    "git.autofetch": true,
    "git.confirmSync": false,
    "git.enableSmartCommit": true,

    // Показывать иконки Git
    "git.decorations.enabled": true,

    // Auto refresh
    "git.autorefresh": true,

    // Показывать кнопки в редакторе
    "scm.diffDecorations": "all",
    "scm.diffDecorationsGutterWidth": 2,

    // === Коммиты ===
    // Шаблон для commit message
    "git.inputValidation": "always",

    // Подпись коммитов
    "git.enableCommitSigning": false,

    // === Diff ===
    // Показывать inline diff
    "diffEditor.renderSideBySide": false,
    "diffEditor.ignoreTrimWhitespace": false,

    // === GitLens ===
    "gitlens.currentLine.enabled": true,
    "gitlens.currentLine.format": "${author}, ${agoOrDate}",
    "gitlens.hovers.currentLine.over": "line",
    "gitlens.codeLens.enabled": true,
    "gitlens.statusBar.enabled": true,

    // === Git Graph ===
    "git-graph.showStatusBarItem": true,

    // === GitHub ===
    "githubPullRequests.showInSCM": true
}
```

### keybindings.json

Удобные горячие клавиши:

```json
[
    // Открыть Source Control
    {
        "key": "ctrl+shift+g",
        "command": "workbench.view.scm"
    },

    // Commit
    {
        "key": "ctrl+enter",
        "command": "git.commit",
        "when": "scmRepository && !scmRepository:git"
    },

    // Git Graph
    {
        "key": "ctrl+shift+alt+g",
        "command": "git-graph.view"
    },

    // GitLens File History
    {
        "key": "ctrl+shift+alt+h",
        "command": "gitlens.showQuickFileHistory"
    },

    // Stage текущего файла
    {
        "key": "ctrl+k ctrl+s",
        "command": "git.stage"
    },

    // Unstage текущего файла
    {
        "key": "ctrl+k ctrl+u",
        "command": "git.unstage"
    }
]
```

---

## 🎨 Лучшие практики в VSCode

### 1. Source Control рабочий процесс

```
Ежедневный workflow:

1. Откройте Source Control (Ctrl+Shift+G)

2. Посмотрите изменения:
   - Changes — unstaged изменения
   - Staged Changes — что будет закоммичено

3. Stage файлы:
   - '+' на конкретном файле
   - '+' на "Changes" — stage all

4. Напишите commit message:
   - Кликните в поле "Message"
   - Введите сообщение
   - Ctrl+Enter — commit

5. Sync:
   - Кликните на '↓↑' в статус-баре
   - Или '...' → Push/Pull
```

### 2. Работа с конфликтами

**VSCode отлично показывает merge conflicts:**

```
При конфликте вы видите:

<<<<<<< Current Change
const value = 1;
=======
const value = 2;
>>>>>>> Incoming Change

VSCode добавляет кнопки:
[ Accept Current Change ]
[ Accept Incoming Change ]
[ Accept Both Changes ]
[ Compare Changes ]
```

**Как разрешать:**

1. Кликните на нужную кнопку
2. Или вручную отредактируйте
3. Удалите маркеры `<<<<<<<`, `=======`, `>>>>>>>`
4. Stage файл
5. Commit

### 3. Interactive Staging (Stage по частям)

```
Хотите закоммитить только часть изменений:

1. Откройте файл
2. Выделите нужные строки
3. Правый клик → "Stage Selected Ranges"
4. Или в diff view → выберите hunks

Теперь можете сделать атомарный коммит!
```

### 4. Сравнение версий

```
Сравнить файл с разными версиями:

1. Правый клик на файле → "Open Timeline"
2. Видите все версии файла
3. Клик на версию → открывается diff

Или:

GitLens → Compare File with...
- Working Tree
- Previous Revision
- Selected Revision
```

---

## 🚀 Продвинутые функции

### 1. Multi-root workspaces с Git

```
Работа с несколькими репозиториями:

File → Add Folder to Workspace
Добавьте несколько Git репозиториев

Source Control панель покажет все репозитории
Можете управлять каждым отдельно
```

### 2. Git в integrated terminal

```
Откройте терминал: Ctrl+`

Используйте Git команды напрямую:
$ git status
$ git log --oneline
$ git rebase -i HEAD~3

Преимущество: видите результаты сразу
```

### 3. Snippets для commit messages

```json
// В settings.json добавьте snippets
"commit-snippets": {
    "feat": {
        "prefix": "feat",
        "body": "feat($1): $2",
        "description": "New feature"
    },
    "fix": {
        "prefix": "fix",
        "body": "fix($1): $2",
        "description": "Bug fix"
    }
}
```

---

## 📋 Шпаргалка: горячие клавиши

```
=== Основные ===
Ctrl+Shift+G          - Source Control
Ctrl+Shift+P          - Command Palette
Ctrl+K Ctrl+S         - Stage файл
Ctrl+K Ctrl+U         - Unstage файл
Ctrl+Enter            - Commit

=== Diff ===
Alt+F3                - Следующее изменение
Shift+Alt+F3          - Предыдущее изменение
F7                    - Следующий diff
Shift+F7              - Предыдущий diff

=== GitLens ===
Alt+B                 - Toggle Git Blame
Ctrl+Shift+Alt+H      - File History

=== Редактор ===
Ctrl+/                - Toggle comment
Alt+Up/Down           - Move line
Shift+Alt+Up/Down     - Copy line
```

---

## 💡 Советы и трюки

### 1. Timeline View

```
Включите Timeline:

View → Open View → Timeline

Показывает:
- Git историю файла
- Local History (VSCode сохраняет локальные версии)

Можете сравнить любые версии!
```

### 2. Автоматический fetch

```json
{
    "git.autofetch": true,
    "git.autofetchPeriod": 180  // секунды
}
```

VSCode автоматически проверяет обновления с remote.

### 3. Ignore файлы из Source Control

```
Правый клик на файле → "Add to .gitignore"

VSCode автоматически:
1. Добавит в .gitignore
2. Уберет из tracking
```

### 4. Git Lens Code Lens

```
Над функциями видите:

function foo() {    ← John Doe, 2 days ago • feat: add foo
    ...
}

Клик → показывает:
- Детали коммита
- Историю функции
- Изменения
```

### 5. Customize Git Decorations

```json
{
    "git.decorations.enabled": true,
    "workbench.colorCustomizations": {
        "gitDecoration.modifiedResourceForeground": "#e2c08d",
        "gitDecoration.untrackedResourceForeground": "#73c991",
        "gitDecoration.ignoredResourceForeground": "#8c8c8c"
    }
}
```

---

## 🎯 Рекомендуемая setup для начинающих

### Минимальный набор

1. **Встроенный Git** (уже есть)
2. **GitLens** — для blame и истории
3. **Git Graph** — для визуализации

### Полный набор для профи

1. **GitLens** — основной инструмент
2. **Git Graph** — граф коммитов
3. **GitHub Pull Requests** — работа с PR
4. **Git History** — дополнительная история
5. **Todo Tree** — для TODO в коммитах

---

## 📚 Дополнительные ресурсы

- [VSCode Git Documentation](https://code.visualstudio.com/docs/editor/versioncontrol)
- [GitLens Documentation](https://gitlens.amod.io/)
- [Git Graph Wiki](https://github.com/mhutchie/vscode-git-graph/wiki)

---

Теперь вы готовы эффективно работать с Git прямо в VSCode! 🚀

[← Назад к оглавлению](README.md)
