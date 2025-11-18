# Практические примеры

Здесь собраны практические примеры для различных сценариев работы с Git.

## 📂 Содержание

1. [Первый репозиторий](#1-первый-репозиторий)
2. [Работа с ветками](#2-работа-с-ветками)
3. [Совместная разработка](#3-совместная-разработка)
4. [Исправление ошибок](#4-исправление-ошибок)
5. [Работа с конфликтами](#5-работа-с-конфликтами)
6. [Open Source вклад](#6-open-source-вклад)

---

## 1. Первый репозиторий

### Создание простого веб-проекта

```bash
# Создаем папку проекта
mkdir my-portfolio
cd my-portfolio

# Инициализируем Git
git init

# Создаем базовую структуру
mkdir css js images
touch index.html css/style.css js/script.js README.md

# Добавляем содержимое в index.html
cat > index.html << 'EOF'
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Моё портфолио</title>
    <link rel="stylesheet" href="css/style.css">
</head>
<body>
    <header>
        <h1>Иван Иванов</h1>
        <p>Frontend разработчик</p>
    </header>
    <main>
        <section id="about">
            <h2>Обо мне</h2>
            <p>Привет! Я разработчик, изучающий Git.</p>
        </section>
    </main>
    <script src="js/script.js"></script>
</body>
</html>
EOF

# CSS
cat > css/style.css << 'EOF'
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    line-height: 1.6;
    padding: 20px;
}

header {
    text-align: center;
    padding: 40px 0;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
}

main {
    max-width: 800px;
    margin: 40px auto;
}
EOF

# JavaScript
cat > js/script.js << 'EOF'
console.log('Portfolio loaded!');

document.addEventListener('DOMContentLoaded', () => {
    console.log('DOM ready');
});
EOF

# README
cat > README.md << 'EOF'
# Моё портфолио

Простое портфолио для изучения Git и GitHub.

## Технологии

- HTML5
- CSS3
- JavaScript

## Как запустить

Просто откройте `index.html` в браузере.
EOF

# .gitignore
cat > .gitignore << 'EOF'
.DS_Store
Thumbs.db
*.log
.vscode/
EOF

# Первый коммит
git add .
git status
git commit -m "feat: initial portfolio setup"

# Посмотреть что получилось
git log
git log --oneline
```

---

## 2. Работа с ветками

### Добавление темной темы

```bash
# Убедимся что на main
git switch main

# Создаем ветку для новой фичи
git switch -c feature/dark-mode

# Обновляем CSS
cat >> css/style.css << 'EOF'

/* Dark mode styles */
body.dark-mode {
    background-color: #1a1a1a;
    color: #ffffff;
}

body.dark-mode header {
    background: linear-gradient(135deg, #434343 0%, #000000 100%);
}
EOF

# Добавляем переключатель в HTML
cat > toggle.html << 'EOF'
<button id="theme-toggle">🌙 Темная тема</button>
EOF

# Добавляем функционал в JS
cat >> js/script.js << 'EOF'

// Dark mode toggle
const toggleButton = document.getElementById('theme-toggle');

if (toggleButton) {
    toggleButton.addEventListener('click', () => {
        document.body.classList.toggle('dark-mode');
        const isDark = document.body.classList.contains('dark-mode');
        toggleButton.textContent = isDark ? '☀️ Светлая тема' : '🌙 Темная тема';
        localStorage.setItem('theme', isDark ? 'dark' : 'light');
    });

    // Восстановить сохраненную тему
    const savedTheme = localStorage.getItem('theme');
    if (savedTheme === 'dark') {
        document.body.classList.add('dark-mode');
        toggleButton.textContent = '☀️ Светлая тема';
    }
}
EOF

# Коммитим изменения
git add css/style.css
git commit -m "feat(dark-mode): add dark theme styles"

git add js/script.js
git commit -m "feat(dark-mode): add theme toggle functionality"

# Смотрим историю
git log --oneline

# Возвращаемся в main
git switch main

# Сравниваем ветки
git diff main feature/dark-mode

# Сливаем фичу
git merge feature/dark-mode

# Удаляем ветку
git branch -d feature/dark-mode

# Итоговая история
git log --oneline --graph
```

---

## 3. Совместная разработка

### Симуляция работы двух разработчиков

```bash
# Создаем "удаленный" репозиторий
mkdir ~/shared-repo.git
cd ~/shared-repo.git
git init --bare

# Разработчик 1
mkdir ~/dev1
cd ~/dev1
git clone ~/shared-repo.git project
cd project

# Создаем базовый файл
echo "# Team Project" > README.md
git add README.md
git commit -m "docs: add README"
git push origin main

# Разработчик 2 клонирует
mkdir ~/dev2
cd ~/dev2
git clone ~/shared-repo.git project
cd project

# Dev 2: работает над feature
git switch -c feature/login
echo "function login() { }" > login.js
git add login.js
git commit -m "feat: add login function"
git push -u origin feature/login

# Dev 1: работает параллельно
cd ~/dev1/project
git switch -c feature/logout
echo "function logout() { }" > logout.js
git add logout.js
git commit -m "feat: add logout function"
git push -u origin feature/logout

# Dev 1: обновляет main и сливает свою ветку
git switch main
git pull origin main
git merge feature/logout
git push origin main

# Dev 2: обновляет свою ветку из main
cd ~/dev2/project
git switch feature/login
git pull origin main --rebase
git switch main
git merge feature/login
git push origin main

# Проверяем результат
git log --oneline --graph --all
```

---

## 4. Исправление ошибок

### Сценарий: Случайно закоммитили секрет

```bash
# Создали файл с секретом
echo "API_KEY=secret123456" > .env
git add .env
git commit -m "Add config"

# Осознали ошибку!

# Решение 1: Если еще не запушили
git reset HEAD~1
echo ".env" >> .gitignore
git add .gitignore
git commit -m "chore: add .gitignore"

# Создаем example файл
echo "API_KEY=your_api_key_here" > .env.example
git add .env.example
git commit -m "docs: add .env.example"

# Решение 2: Если уже запушили (удалить из истории)
# ⚠️ Опасно! Используйте с осторожностью
git filter-branch --force --index-filter \
  "git rm --cached --ignore-unmatch .env" \
  --prune-empty --tag-name-filter cat -- --all

git push --force --all
```

### Сценарий: Нужно изменить историю коммитов

```bash
# Создали несколько "грязных" коммитов
echo "feature" > feature.js
git add feature.js
git commit -m "WIP"

echo "test" > test.js
git add test.js
git commit -m "fix"

echo "docs" > docs.md
git add docs.md
git commit -m "update"

# Приводим в порядок с помощью interactive rebase
git rebase -i HEAD~3

# В редакторе меняем на:
# pick abc123 WIP
# squash def456 fix
# squash ghi789 update

# Сохраняем, Git откроет редактор для нового сообщения
# Пишем: "feat: add new feature with tests and documentation"

# Результат: 1 чистый коммит вместо 3
git log --oneline
```

---

## 5. Работа с конфликтами

### Создание и разрешение конфликта

```bash
# Создаем файл
echo "Version 1.0" > version.txt
git add version.txt
git commit -m "Add version file"

# Создаем две ветки
git switch -c feature-a
echo "Version 2.0 - Feature A" > version.txt
git commit -am "Update version for Feature A"

git switch main
git switch -c feature-b
echo "Version 2.0 - Feature B" > version.txt
git commit -am "Update version for Feature B"

# Сливаем первую ветку
git switch main
git merge feature-a
# OK

# Пытаемся слить вторую
git merge feature-b
# CONFLICT!

# Смотрим конфликт
cat version.txt

# Разрешаем вручную
cat > version.txt << 'EOF'
Version 2.0 - Feature A and B
EOF

git add version.txt
git commit -m "Merge feature-b: resolve version conflict"

# Проверяем результат
git log --oneline --graph --all
```

---

## 6. Open Source вклад

### Полный цикл контрибуции

```bash
# 1. Fork репозитория на GitHub (через UI)
# Предположим: original-author/awesome-project

# 2. Клонировать свой fork
git clone git@github.com:your-username/awesome-project.git
cd awesome-project

# 3. Добавить upstream
git remote add upstream git@github.com:original-author/awesome-project.git
git remote -v

# 4. Создать ветку для фикса
git switch -c fix/typo-in-readme

# 5. Внести изменения
sed -i 's/teh/the/g' README.md
git add README.md
git commit -m "docs: fix typo in README"

# 6. Отправить в свой fork
git push -u origin fix/typo-in-readme

# 7. Создать Pull Request на GitHub

# 8. Автор запросил изменения
# Вносим правки
echo "Additional info" >> README.md
git commit -am "docs: add additional information"
git push origin fix/typo-in-readme
# PR автоматически обновится

# 9. После merge - синхронизировать fork
git switch main
git fetch upstream
git merge upstream/main
git push origin main

# 10. Удалить ветку
git branch -d fix/typo-in-readme
git push origin --delete fix/typo-in-readme
```

---

## 🎯 Дополнительные примеры

### Работа со stash

```bash
# Работаете над фичей
git switch -c feature/new-component
echo "component code" > component.js
# Не коммитили

# Срочно нужно переключиться
git stash save "WIP: new component"

# Исправляем баг в main
git switch main
# ... fix bug ...
git commit -am "fix: critical bug"

# Возвращаемся к фиче
git switch feature/new-component
git stash pop

# Продолжаем работу
```

### Git bisect для поиска бага

```bash
# Код работал на коммите abc123, сейчас сломан
git bisect start
git bisect bad HEAD
git bisect good abc123

# Git переключит на средний коммит
# Тестируете...
npm test

# Если работает:
git bisect good

# Если сломано:
git bisect bad

# Повторяете пока Git не найдет проблемный коммит

# Завершить
git bisect reset
```

---

Все примеры протестированы и готовы к использованию. Экспериментируйте!

[← Назад к оглавлению](../README.md)
