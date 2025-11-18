# Упражнения для практики

Практические задания для закрепления знаний Git и GitHub.

## 📚 Уровни сложности

- 🟢 **Легкий** — базовые команды
- 🟡 **Средний** — ветки, слияния, конфликты
- 🔴 **Сложный** — продвинутые техники

---

## 🟢 Уровень 1: Основы

### Упражнение 1.1: Первый репозиторий

**Задача:** Создайте репозиторий и сделайте несколько коммитов.

**Шаги:**
1. Создайте папку `git-practice-1`
2. Инициализируйте Git репозиторий
3. Создайте файл `hello.txt` с текстом "Hello, Git!"
4. Сделайте первый коммит
5. Измените текст на "Hello, World!"
6. Сделайте второй коммит
7. Посмотрите историю коммитов

<details>
<summary>Показать решение</summary>

```bash
mkdir git-practice-1
cd git-practice-1
git init

echo "Hello, Git!" > hello.txt
git add hello.txt
git commit -m "Add hello.txt"

echo "Hello, World!" > hello.txt
git add hello.txt
git commit -m "Update greeting"

git log
git log --oneline
```
</details>

---

### Упражнение 1.2: Работа с .gitignore

**Задача:** Настройте игнорирование файлов.

**Шаги:**
1. Создайте файлы: `app.js`, `config.json`, `secret.key`
2. Создайте `.gitignore` чтобы игнорировать `secret.key` и все `.log` файлы
3. Добавьте `app.js` и `config.json` в репозиторий
4. Создайте `debug.log` и убедитесь что он игнорируется
5. Закоммитьте `.gitignore`

<details>
<summary>Показать решение</summary>

```bash
touch app.js config.json secret.key

cat > .gitignore << 'EOF'
secret.key
*.log
EOF

git add app.js config.json .gitignore
git status  # secret.key не должен отображаться

touch debug.log
git status  # debug.log не должен отображаться

git commit -m "Add app files and gitignore"
```
</details>

---

### Упражнение 1.3: Просмотр изменений

**Задача:** Научитесь просматривать изменения.

**Шаги:**
1. Создайте файл `calculator.js` с простой функцией
2. Закоммитьте
3. Добавьте еще одну функцию
4. Посмотрите diff (не коммитя)
5. Добавьте в staging
6. Посмотрите staged diff
7. Закоммитьте

<details>
<summary>Показать решение</summary>

```bash
cat > calculator.js << 'EOF'
function add(a, b) {
    return a + b;
}
EOF

git add calculator.js
git commit -m "Add calculator with add function"

cat >> calculator.js << 'EOF'

function subtract(a, b) {
    return a - b;
}
EOF

git diff  # показать изменения

git add calculator.js
git diff --staged  # показать staged изменения

git commit -m "Add subtract function"
```
</details>

---

## 🟡 Уровень 2: Ветки и слияния

### Упражнение 2.1: Создание и слияние веток

**Задача:** Работа с несколькими ветками.

**Шаги:**
1. Создайте репозиторий с файлом `menu.txt`
2. Создайте ветку `feature/breakfast` и добавьте завтрак
3. Создайте ветку `feature/lunch` (от main) и добавьте обед
4. Слейте обе ветки в main
5. Удалите feature ветки

<details>
<summary>Показать решение</summary>

```bash
mkdir restaurant
cd restaurant
git init

echo "=== Меню ===" > menu.txt
git add menu.txt
git commit -m "Add menu"

git switch -c feature/breakfast
cat >> menu.txt << 'EOF'

Завтрак:
- Омлет
- Блинчики
EOF
git commit -am "Add breakfast menu"

git switch main
git switch -c feature/lunch
cat >> menu.txt << 'EOF'

Обед:
- Суп
- Салат
EOF
git commit -am "Add lunch menu"

git switch main
git merge feature/breakfast
git merge feature/lunch

git branch -d feature/breakfast
git branch -d feature/lunch

cat menu.txt
git log --oneline --graph
```
</details>

---

### Упражнение 2.2: Разрешение конфликтов

**Задача:** Создайте и разрешите merge conflict.

**Шаги:**
1. Создайте файл `price.txt` с ценой "100"
2. В ветке `discount-10` измените на "90"
3. В ветке `discount-20` (от main) измените на "80"
4. Слейте обе ветки, разрешите конфликт
5. Итоговая цена должна быть "80" (лучшая скидка)

<details>
<summary>Показать решение</summary>

```bash
mkdir shop
cd shop
git init

echo "100" > price.txt
git add price.txt
git commit -m "Set initial price"

git switch -c discount-10
echo "90" > price.txt
git commit -am "Apply 10% discount"

git switch main
git switch -c discount-20
echo "80" > price.txt
git commit -am "Apply 20% discount"

git switch main
git merge discount-10  # OK

git merge discount-20  # CONFLICT!

# Разрешить конфликт
echo "80" > price.txt
git add price.txt
git commit -m "Merge discount-20: apply better discount"

git log --oneline --graph --all
```
</details>

---

### Упражнение 2.3: Rebase практика

**Задача:** Используйте rebase вместо merge.

**Шаги:**
1. Создайте main с тремя коммитами
2. Создайте ветку feature от второго коммита
3. Добавьте два коммита в feature
4. Добавьте один коммит в main
5. Сделайте rebase feature на main
6. Посмотрите линейную историю

<details>
<summary>Показать решение</summary>

```bash
mkdir rebase-practice
cd rebase-practice
git init

echo "A" > file.txt
git add file.txt
git commit -m "Commit A"

echo "B" >> file.txt
git commit -am "Commit B"

git switch -c feature

echo "C" >> file.txt
git commit -am "Commit C"

echo "D" >> file.txt
git commit -am "Commit D"

git switch main
echo "E" >> file.txt
git commit -am "Commit E"

git switch feature
git rebase main

git log --oneline --graph --all
# Должна быть линейная история: A-B-E-C-D
```
</details>

---

## 🔴 Уровень 3: Продвинутый

### Упражнение 3.1: Interactive Rebase

**Задача:** Очистите историю с помощью interactive rebase.

**Шаги:**
1. Создайте 5 коммитов:
   - "Add feature"
   - "Fix typo"
   - "WIP"
   - "More fixes"
   - "Done"
2. Используя interactive rebase:
   - Объедините все в один коммит "Add complete feature"
   - Или: оставьте только "Add feature", остальные squash

<details>
<summary>Показать решение</summary>

```bash
mkdir interactive-rebase
cd interactive-rebase
git init

echo "feature" > feature.txt
git add feature.txt
git commit -m "Add feature"

echo "fix1" >> feature.txt
git commit -am "Fix typo"

echo "wip" >> feature.txt
git commit -am "WIP"

echo "fix2" >> feature.txt
git commit -am "More fixes"

echo "done" >> feature.txt
git commit -am "Done"

# Редактировать последние 5 коммитов
git rebase -i HEAD~5

# В редакторе:
# pick abc1 Add feature
# squash abc2 Fix typo
# squash abc3 WIP
# squash abc4 More fixes
# squash abc5 Done

# Сохранить, изменить сообщение на "Add complete feature"

git log --oneline
# Должен остаться 1 коммит
```
</details>

---

### Упражнение 3.2: Cherry-pick

**Задача:** Выборочно применить коммиты из другой ветки.

**Шаги:**
1. В ветке `experimental` создайте 3 коммита:
   - Коммит A: добавить функцию `foo()`
   - Коммит B: добавить функцию `bar()` (с багом)
   - Коммит C: добавить функцию `baz()`
2. В main cherry-pick только коммиты A и C (пропустив B)

<details>
<summary>Показать решение</summary>

```bash
mkdir cherry-pick-practice
cd cherry-pick-practice
git init

echo "main" > main.txt
git add main.txt
git commit -m "Initial commit"

git switch -c experimental

cat > code.js << 'EOF'
function foo() {
    return "foo";
}
EOF
git add code.js
git commit -m "Add foo function"
# Запомните хеш: abc123

cat >> code.js << 'EOF'

function bar() {
    return "bar"; // bug here
}
EOF
git commit -am "Add bar function"

cat >> code.js << 'EOF'

function baz() {
    return "baz";
}
EOF
git commit -am "Add baz function"
# Запомните хеш: def456

git switch main
git log experimental --oneline

# Cherry-pick только foo и baz
git cherry-pick abc123  # foo
git cherry-pick def456  # baz

cat code.js
# Должны быть foo и baz, но НЕ bar
```
</details>

---

### Упражнение 3.3: Stash workflow

**Задача:** Используйте stash для работы с незавершенными изменениями.

**Шаги:**
1. Начните работу над feature
2. Срочно нужно исправить баг в main
3. Используйте stash для сохранения работы
4. Исправьте баг
5. Вернитесь к feature и восстановите работу

<details>
<summary>Показать решение</summary>

```bash
mkdir stash-practice
cd stash-practice
git init

echo "app version 1.0" > app.js
git add app.js
git commit -m "Initial version"

# Начинаем работу над feature
git switch -c feature/new-ui
echo "UI component" >> app.js
echo "More UI code" >> ui.js
# НЕ коммитим!

# Срочно нужно в main
git status  # есть изменения
git stash save "WIP: new UI feature"

git switch main

# Исправляем баг
sed -i 's/1.0/1.0.1/' app.js
git commit -am "fix: critical bug"

# Возвращаемся к feature
git switch feature/new-ui
git stash list
git stash pop

# Продолжаем работу
echo "Final UI code" >> ui.js
git add .
git commit -m "feat: add new UI"
```
</details>

---

### Упражнение 3.4: Reflog спасение

**Задача:** "Случайно" удалите ветку и восстановите её.

**Шаги:**
1. Создайте ветку `important-feature` с коммитами
2. Переключитесь на main
3. "Случайно" удалите ветку: `git branch -D important-feature`
4. Восстановите ветку используя reflog

<details>
<summary>Показать решение</summary>

```bash
mkdir reflog-practice
cd reflog-practice
git init

echo "main" > main.txt
git add main.txt
git commit -m "Main"

git switch -c important-feature
echo "important code" > feature.js
git add feature.js
git commit -m "Add important feature"

echo "more important code" >> feature.js
git commit -am "Enhance feature"

git switch main

# Упс! Удалили ветку
git branch -D important-feature
# Deleted branch important-feature (was abc123)

# Восстановление
git reflog
# Найти последний коммит: abc123 HEAD@{1}: commit: Enhance feature

git branch important-feature abc123

# Или сразу переключиться
git switch -c important-feature abc123

git log --oneline
# Ветка восстановлена!
```
</details>

---

## 🎯 Проектные задания

### Проект 1: Todo App

**Задача:** Создайте простое todo-приложение используя Git Flow.

**Требования:**
1. Используйте ветки: `main`, `develop`, `feature/*`
2. Реализуйте фичи в отдельных ветках:
   - `feature/add-task`
   - `feature/delete-task`
   - `feature/mark-complete`
3. Каждую фичу сливайте в `develop`
4. После завершения всех фич, создайте `release/1.0.0`
5. Слейте release в `main` с тегом `v1.0.0`

---

### Проект 2: Командная разработка (симуляция)

**Задача:** Симулируйте работу 2-3 разработчиков.

**Требования:**
1. Создайте "удаленный" репозиторий (bare)
2. Создайте 2-3 папки (dev1, dev2, dev3)
3. Каждый "разработчик" работает над своей фичей
4. Используйте Pull Request workflow
5. Создайте и разрешите минимум один merge conflict

---

### Проект 3: Open Source вклад

**Задача:** Сделайте реальный вклад в Open Source проект.

**Шаги:**
1. Найдите проект на GitHub с label "good first issue"
2. Сделайте fork
3. Исправьте issue
4. Создайте Pull Request
5. Ответьте на review комментарии (если есть)
6. Дождитесь merge!

**Рекомендуемые проекты для начинающих:**
- first-contributions/first-contributions
- freeCodeCamp/freeCodeCamp
- любой проект с good-first-issue label

---

## 📝 Проверочные вопросы

После каждого уровня проверьте себя:

### Уровень 1
- [ ] Могу создать репозиторий и сделать коммит
- [ ] Понимаю git add, git commit, git status
- [ ] Знаю как работает .gitignore
- [ ] Могу просмотреть историю и diff

### Уровень 2
- [ ] Умею создавать и переключать ветки
- [ ] Могу слить ветки (merge)
- [ ] Умею разрешать конфликты
- [ ] Понимаю разницу между merge и rebase

### Уровень 3
- [ ] Умею использовать interactive rebase
- [ ] Знаю когда использовать cherry-pick
- [ ] Понимаю работу stash
- [ ] Могу восстановить потерянные данные с reflog
- [ ] Знаю как исправить историю

---

## 🏆 Бонусные задания

### Бонус 1: Git Bisect

Создайте репозиторий с 10 коммитами. В 7-м коммите внесите "баг" (измените вывод программы). Используйте `git bisect` чтобы найти проблемный коммит.

### Бонус 2: Git Hooks

Создайте pre-commit hook который:
- Проверяет что нет `console.log` в JavaScript файлах
- Запускает линтер
- Запускает тесты

### Бонус 3: GitHub Actions

Создайте GitHub Action workflow который:
- Запускается на каждом PR
- Проверяет код линтером
- Запускает тесты
- Билдит проект

---

## 💡 Советы

1. **Не бойтесь экспериментировать** — Git очень сложно сломать
2. **Практикуйтесь ежедневно** — создайте привычку
3. **Используйте тестовые репозитории** — для опасных операций
4. **Читайте чужой код** — смотрите как другие используют Git
5. **Участвуйте в Open Source** — лучшая практика

---

Удачи в выполнении упражнений! 🚀

[← Назад к оглавлению](../README.md)
