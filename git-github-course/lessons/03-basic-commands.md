# Урок 3: Базовые команды Git

## 📌 Что вы узнаете в этом уроке

- Как создать репозиторий (git init, git clone)
- Основной рабочий цикл Git (git add, git commit, git status)
- Как просматривать историю (git log, git diff)
- Состояния файлов в Git
- Работа с .gitignore
- Отмена изменений

---

## 🎯 Создание репозитория

### Вариант 1: Создание нового репозитория (git init)

Создайте новый репозиторий в существующей директории:

```bash
# Создаем новую папку для проекта
mkdir my-first-project
cd my-first-project

# Инициализируем Git-репозиторий
git init
```

**Результат:**
```
Initialized empty Git repository in /path/to/my-first-project/.git/
```

**Что произошло:**
- Создана скрытая папка `.git/` — здесь хранится вся история проекта
- Репозиторий пока пустой, нет ни одного коммита

**Проверка:**
```bash
ls -la  # увидите папку .git/
```

### Вариант 2: Клонирование существующего репозитория (git clone)

Скопируйте существующий репозиторий с GitHub (или другого сервера):

```bash
# Клонирование через HTTPS
git clone https://github.com/username/repository.git

# Клонирование через SSH (если настроили SSH-ключи)
git clone git@github.com:username/repository.git

# Клонирование в папку с другим именем
git clone https://github.com/username/repository.git my-folder
```

**Пример:**
```bash
git clone https://github.com/torvalds/linux.git
cd linux
```

**Что произошло:**
- Скачана полная копия репозитория со всей историей
- Автоматически создана папка с именем репозитория
- Настроен remote под именем "origin"

---

## 🔄 Основной рабочий цикл Git

Понимание этого цикла — ключ к работе с Git!

```
┌─────────────────┐
│ Рабочая папка   │  ← Здесь вы редактируете файлы
│ Working         │
│ Directory       │
└────────┬────────┘
         │ git add
         ↓
┌─────────────────┐
│ Область         │  ← Подготовка к коммиту
│ подготовки      │
│ Staging Area    │
└────────┬────────┘
         │ git commit
         ↓
┌─────────────────┐
│ Репозиторий     │  ← История проекта
│ Repository      │
│ (.git)          │
└─────────────────┘
```

### Шаг 1: Создание файла

```bash
# Создаем первый файл
echo "# Мой первый проект" > README.md

# Создаем файл с кодом
cat > index.html << EOF
<!DOCTYPE html>
<html>
<head>
    <title>Мой сайт</title>
</head>
<body>
    <h1>Привет, мир!</h1>
</body>
</html>
EOF
```

### Шаг 2: Проверка статуса (git status)

```bash
git status
```

**Результат:**
```
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        README.md
        index.html

nothing added to commit but untracked files present (use "git add" to track)
```

**Что это означает:**
- `Untracked files` — Git видит файлы, но не отслеживает их изменения
- Файлы красного цвета (в цветном выводе)

### Шаг 3: Добавление в область подготовки (git add)

```bash
# Добавить конкретный файл
git add README.md

# Добавить несколько файлов
git add README.md index.html

# Добавить все файлы в текущей папке
git add .

# Добавить все файлы в проекте
git add -A

# Добавить все .js файлы
git add *.js
```

**Проверяем статус:**
```bash
git status
```

**Результат:**
```
On branch main

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   README.md
        new file:   index.html
```

**Что изменилось:**
- Файлы теперь зеленого цвета (в цветном выводе)
- `Changes to be committed` — файлы готовы к коммиту

### Шаг 4: Создание коммита (git commit)

```bash
# Коммит с сообщением
git commit -m "Первый коммит: добавлены README и index.html"
```

**Результат:**
```
[main (root-commit) a1b2c3d] Первый коммит: добавлены README и index.html
 2 files changed, 11 insertions(+)
 create mode 100644 README.md
 create mode 100644 index.html
```

**Разбор результата:**
- `main` — имя ветки
- `a1b2c3d` — короткий хеш коммита (первые 7 символов)
- `2 files changed` — изменено 2 файла
- `11 insertions(+)` — добавлено 11 строк

**Другие варианты commit:**

```bash
# Открыть редактор для написания сообщения
git commit

# Коммит с подробным описанием
git commit -m "Краткое описание" -m "Подробное описание того, что было сделано"

# Добавить все изменения и закоммитить (для уже отслеживаемых файлов)
git commit -am "Обновлен README"
```

### Шаг 5: Проверка результата

```bash
git status
```

**Результат:**
```
On branch main
nothing to commit, working tree clean
```

✅ Отлично! Рабочая папка чистая, все изменения сохранены в истории.

---

## 📜 Просмотр истории (git log)

### Базовый лог

```bash
git log
```

**Результат:**
```
commit a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0
Author: Иван Иванов <ivan@example.com>
Date:   Mon Jan 15 14:30:00 2024 +0300

    Первый коммит: добавлены README и index.html
```

### Компактный лог

```bash
git log --oneline
```

**Результат:**
```
a1b2c3d Первый коммит: добавлены README и index.html
```

### Лог с графом веток

```bash
git log --graph --oneline --all
```

**Результат:**
```
* a1b2c3d (HEAD -> main) Первый коммит: добавлены README и index.html
```

### Красивый лог (рекомендуется)

```bash
git log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit
```

**Создайте алиас для удобства:**
```bash
git config --global alias.lg "log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit"

# Теперь можно использовать:
git lg
```

### Лог для конкретного файла

```bash
git log README.md
git log --oneline index.html
```

### Лог с изменениями

```bash
# Показать, что изменилось в каждом коммите
git log -p

# Показать только имена измененных файлов
git log --name-only

# Показать статистику изменений
git log --stat
```

### Лог за определенный период

```bash
# Коммиты за последние 2 недели
git log --since="2 weeks ago"

# Коммиты за последний месяц
git log --since="1 month ago"

# Коммиты между датами
git log --since="2024-01-01" --until="2024-01-31"

# Последние 5 коммитов
git log -5

# Коммиты конкретного автора
git log --author="Иван"
```

---

## 🔍 Просмотр изменений (git diff)

### Изменения в рабочей директории

```bash
# Что изменилось, но еще не добавлено в staging
git diff
```

**Пример:**
```diff
diff --git a/README.md b/README.md
index 1234567..abcdefg 100644
--- a/README.md
+++ b/README.md
@@ -1 +1,3 @@
 # Мой первый проект
+
+Это описание проекта.
```

**Обозначения:**
- `---` — старая версия
- `+++` — новая версия
- `-` — удаленная строка (красный)
- `+` — добавленная строка (зеленый)

### Изменения в staging area

```bash
# Что добавлено в staging и будет закоммичено
git diff --staged
# или
git diff --cached
```

### Сравнение коммитов

```bash
# Сравнить текущее состояние с конкретным коммитом
git diff a1b2c3d

# Сравнить два коммита
git diff a1b2c3d..e5f6g7h

# Сравнить последний коммит с предыдущим
git diff HEAD~1 HEAD
```

### Сравнение конкретного файла

```bash
git diff README.md
git diff HEAD~1 HEAD README.md
```

---

## 📊 Состояния файлов в Git

Файл может находиться в одном из четырех состояний:

```
Untracked → Unmodified → Modified → Staged
    ↑                                   ↓
    └───────────── commit ──────────────┘
```

### 1. Untracked (Неотслеживаемый)

Новый файл, о котором Git еще не знает.

```bash
echo "test" > new-file.txt
git status
```

```
Untracked files:
  new-file.txt
```

### 2. Staged (Подготовленный)

Файл добавлен в staging area командой `git add`.

```bash
git add new-file.txt
git status
```

```
Changes to be committed:
  new file:   new-file.txt
```

### 3. Modified (Измененный)

Файл изменен, но не добавлен в staging.

```bash
echo "more text" >> new-file.txt
git status
```

```
Changes not staged for commit:
  modified:   new-file.txt
```

### 4. Unmodified (Неизмененный)

Файл в рабочей директории совпадает с версией в репозитории.

```bash
git commit -m "Add new file"
git status
```

```
nothing to commit, working tree clean
```

---

## 🚫 Файл .gitignore

`.gitignore` указывает Git, какие файлы **не нужно** отслеживать.

### Зачем нужен .gitignore?

Не нужно отслеживать:
- 🗂️ Временные файлы
- 🔒 Файлы с паролями и секретами
- 📦 Зависимости (node_modules, venv)
- 🏗️ Файлы сборки
- 💻 Системные файлы (.DS_Store, Thumbs.db)

### Создание .gitignore

```bash
# Создаем файл
cat > .gitignore << EOF
# Зависимости
node_modules/
venv/
vendor/

# Файлы сборки
dist/
build/
*.pyc
*.class

# Секреты
.env
secrets.json
config/local.php

# IDE
.vscode/
.idea/
*.swp

# Системные файлы
.DS_Store
Thumbs.db

# Логи
*.log
logs/
EOF

# Добавляем в репозиторий
git add .gitignore
git commit -m "Добавлен .gitignore"
```

### Синтаксис .gitignore

```bash
# Игнорировать конкретный файл
secret.txt

# Игнорировать все файлы с расширением .log
*.log

# Игнорировать папку
node_modules/

# Игнорировать файлы в конкретной папке
build/*.js

# Игнорировать файлы рекурсивно
**/temp

# НЕ игнорировать (исключение)
!important.log

# Игнорировать файлы только в корне
/TODO

# Комментарии
# Это комментарий
```

### Готовые шаблоны .gitignore

GitHub предоставляет готовые шаблоны для разных языков:

```bash
# Скачать шаблон для Node.js
curl https://raw.githubusercontent.com/github/gitignore/main/Node.gitignore -o .gitignore

# Для Python
curl https://raw.githubusercontent.com/github/gitignore/main/Python.gitignore -o .gitignore

# Для Java
curl https://raw.githubusercontent.com/github/gitignore/main/Java.gitignore -o .gitignore
```

**Полный список:** [github.com/github/gitignore](https://github.com/github/gitignore)

### Игнорирование уже отслеживаемых файлов

Если файл уже в репозитории, добавление его в `.gitignore` не поможет!

```bash
# Удалить файл из Git, но оставить в рабочей директории
git rm --cached secret.txt

# Удалить папку из Git
git rm --cached -r node_modules/

# Коммит
git commit -m "Удален secret.txt из репозитория"
```

---

## ↩️ Отмена изменений

### Отмена изменений в рабочей директории

```bash
# Отменить изменения в конкретном файле
git checkout -- README.md

# Новый способ (Git 2.23+)
git restore README.md

# Отменить все изменения
git restore .
```

**⚠️ Внимание:** Эти изменения **невозможно восстановить**!

### Убрать файл из staging

```bash
# Убрать конкретный файл из staging (изменения останутся)
git reset HEAD README.md

# Новый способ (Git 2.23+)
git restore --staged README.md

# Убрать все файлы из staging
git restore --staged .
```

### Изменение последнего коммита

```bash
# Забыли добавить файл? Исправьте последний коммит!
git add forgotten-file.txt
git commit --amend

# Изменить сообщение последнего коммита
git commit --amend -m "Новое сообщение"
```

**⚠️ Важно:** Не используйте `--amend` для коммитов, которые уже были отправлены на сервер!

### Отмена коммита

```bash
# Отменить последний коммит, оставив изменения в staging
git reset --soft HEAD~1

# Отменить последний коммит, оставив изменения в рабочей директории
git reset HEAD~1
# или
git reset --mixed HEAD~1

# Полностью удалить последний коммит и все изменения
git reset --hard HEAD~1
```

**⚠️ ОПАСНО:** `--hard` безвозвратно удаляет изменения!

---

## 🎯 Практический пример: создание проекта

Давайте создадим полноценный проект:

```bash
# 1. Создаем папку и инициализируем Git
mkdir my-website
cd my-website
git init

# 2. Создаем .gitignore
cat > .gitignore << EOF
.DS_Store
Thumbs.db
*.log
EOF

# 3. Создаем структуру проекта
mkdir css js images
touch index.html css/style.css js/script.js

# 4. Добавляем содержимое в index.html
cat > index.html << EOF
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Мой сайт</title>
    <link rel="stylesheet" href="css/style.css">
</head>
<body>
    <h1>Добро пожаловать!</h1>
    <script src="js/script.js"></script>
</body>
</html>
EOF

# 5. Добавляем CSS
cat > css/style.css << EOF
body {
    font-family: Arial, sans-serif;
    margin: 0;
    padding: 20px;
    background-color: #f0f0f0;
}

h1 {
    color: #333;
}
EOF

# 6. Добавляем JavaScript
cat > js/script.js << EOF
console.log('Сайт загружен!');
EOF

# 7. Создаем README
cat > README.md << EOF
# Мой сайт

Простой веб-сайт, созданный для изучения Git.

## Структура проекта

- index.html - главная страница
- css/ - стили
- js/ - скрипты
- images/ - изображения
EOF

# 8. Проверяем статус
git status

# 9. Добавляем все файлы
git add .

# 10. Создаем первый коммит
git commit -m "Начальная версия сайта"

# 11. Делаем изменение
echo "<p>Это мой первый проект на Git!</p>" >> index.html

# 12. Проверяем, что изменилось
git status
git diff

# 13. Добавляем и коммитим изменение
git add index.html
git commit -m "Добавлен параграф на главную страницу"

# 14. Смотрим историю
git log --oneline
```

**Результат:**
```
b2c3d4e Добавлен параграф на главную страницу
a1b2c3d Начальная версия сайта
```

---

## 📋 Шпаргалка: основные команды

```bash
# Создание репозитория
git init                          # новый репозиторий
git clone <url>                   # клонирование

# Основной цикл
git status                        # статус файлов
git add <file>                    # добавить файл
git add .                         # добавить все
git commit -m "message"           # создать коммит
git commit -am "message"          # add + commit для отслеживаемых файлов

# Просмотр истории
git log                           # полная история
git log --oneline                 # компактная история
git log --graph --all             # с графом веток
git log -p                        # с изменениями
git log --since="2 weeks ago"     # за период

# Просмотр изменений
git diff                          # изменения в рабочей директории
git diff --staged                 # изменения в staging
git diff HEAD~1 HEAD              # сравнить коммиты

# Отмена изменений
git restore <file>                # отменить изменения
git restore --staged <file>       # убрать из staging
git commit --amend                # изменить последний коммит
git reset HEAD~1                  # отменить коммит
```

---

## ❓ Частые вопросы

### Q: В чем разница между `git add .` и `git add -A`?

**A:**
- `git add .` — добавляет файлы в текущей директории и поддиректориях
- `git add -A` — добавляет все файлы во всем репозитории (включая удаленные)

В Git 2.0+ они работают одинаково.

### Q: Можно ли отменить `git add`?

**A:** Да!
```bash
git restore --staged <file>
# или старый способ
git reset HEAD <file>
```

### Q: Как посмотреть содержимое коммита?

**A:**
```bash
git show <commit-hash>
# или последний коммит
git show HEAD
```

### Q: Что такое HEAD?

**A:** HEAD — это указатель на текущий коммит (обычно на последний коммит текущей ветки).

### Q: Могу ли я изменить сообщение старого коммита?

**A:** Да, но это сложнее. Нужен интерактивный rebase (изучим в продвинутых уроках).

---

## 🎯 Практические задания

### Задание 1: Первый репозиторий

1. Создайте папку `git-practice`
2. Инициализируйте Git
3. Создайте файл `hello.txt` с текстом "Hello, Git!"
4. Добавьте файл в staging
5. Сделайте коммит с сообщением "Add hello.txt"
6. Проверьте историю

### Задание 2: Работа с изменениями

1. Измените содержимое `hello.txt`
2. Посмотрите diff
3. Добавьте изменения в staging
4. Посмотрите diff --staged
5. Создайте коммит
6. Посмотрите log

### Задание 3: .gitignore

1. Создайте файл `secrets.txt`
2. Создайте `.gitignore` и добавьте в него `secrets.txt`
3. Проверьте, что `secrets.txt` игнорируется
4. Закоммитьте `.gitignore`

<details>
<summary>Посмотреть решения</summary>

**Задание 1:**
```bash
mkdir git-practice
cd git-practice
git init
echo "Hello, Git!" > hello.txt
git add hello.txt
git commit -m "Add hello.txt"
git log
```

**Задание 2:**
```bash
echo "Git is awesome!" >> hello.txt
git diff
git add hello.txt
git diff --staged
git commit -m "Update hello.txt"
git log --oneline
```

**Задание 3:**
```bash
echo "my-password-123" > secrets.txt
echo "secrets.txt" > .gitignore
git status  # secrets.txt не должен отображаться
git add .gitignore
git commit -m "Add .gitignore"
```

</details>

---

## 🔜 Что дальше?

Вы освоили базовые команды Git! Теперь вы умеете:
- ✅ Создавать репозитории
- ✅ Делать коммиты
- ✅ Просматривать историю
- ✅ Отменять изменения
- ✅ Игнорировать файлы

Следующий шаг — научиться работать с ветками!

**Следующий урок:** [Работа с ветками](04-branches.md)

---

[← Предыдущий урок: Установка и настройка](02-installation.md) | [Назад к оглавлению](../README.md) | [Следующий урок: Работа с ветками →](04-branches.md)
