# Урок 7: Продвинутые операции Git

## 📌 Что вы узнаете в этом уроке

- Rebase и его отличия от merge
- Interactive rebase для редактирования истории
- Cherry-pick — выборочное применение коммитов
- Stash — временное сохранение изменений
- Reset, Revert, Restore — отмена изменений
- Reflog — восстановление потерянных коммитов
- Submodules и Subtrees
- Git Hooks

---

## 🔄 Rebase vs Merge

### Merge (слияние)

```
        C ── D (feature)
       ╱      ╲
A ── B ────── E ── M (merge commit)
```

**Плюсы:**
- ✅ Сохраняет полную историю
- ✅ Безопасен
- ✅ Показывает, когда ветки сливались

**Минусы:**
- ❌ Создает merge commits
- ❌ История может стать запутанной

### Rebase (перебазирование)

```
До:
        C ── D (feature)
       ╱
A ── B ── E (main)

После rebase:
A ── B ── E ── C' ── D' (feature)
```

**Плюсы:**
- ✅ Чистая линейная история
- ✅ Легче читать историю

**Минусы:**
- ❌ Переписывает историю
- ❌ Опасен для публичных веток

### Когда использовать

**Merge:**
- Объединение feature веток в main
- Публичные ветки
- Когда важна полная история

**Rebase:**
- Обновление feature ветки из main
- Приведение в порядок локальных коммитов
- Перед созданием PR

### Практический пример

```bash
# Ситуация: вы работали в feature, а main ушла вперед

# Вариант 1: Merge
git switch feature-login
git merge main
# История: ... ── M (merge commit)

# Вариант 2: Rebase (рекомендуется для feature веток)
git switch feature-login
git rebase main
# История: ... ── C' ── D' (линейная)
```

### Разрешение конфликтов при rebase

```bash
git rebase main
# CONFLICT ...

# Разрешите конфликт в файле
git add resolved-file.txt

# Продолжить rebase
git rebase --continue

# Или отменить
git rebase --abort
```

---

## ✏️ Interactive Rebase

**Interactive rebase** — редактирование истории коммитов.

### Основные команды

```bash
# Изменить последние 3 коммита
git rebase -i HEAD~3

# Или с конкретного коммита
git rebase -i abc123
```

### Интерфейс interactive rebase

```
pick a1b2c3d Add login form
pick d4e5f6g Fix typo
pick g7h8i9j Add tests

# Commands:
# p, pick = use commit
# r, reword = use commit, but edit message
# e, edit = use commit, but stop for amending
# s, squash = use commit, but meld into previous commit
# f, fixup = like squash, but discard commit message
# d, drop = remove commit
```

### Примеры использования

**1. Изменить сообщение коммита**

```
pick a1b2c3d Add login form
reword d4e5f6g Fix typo        ← изменить на reword
pick g7h8i9j Add tests
```

**2. Объединить коммиты (squash)**

```
pick a1b2c3d Add login form
squash d4e5f6g Fix typo         ← объединить с предыдущим
squash g7h8i9j Add tests         ← и этот тоже
```

Результат: 1 коммит вместо 3.

**3. Удалить коммит**

```
pick a1b2c3d Add login form
drop d4e5f6g Debug code          ← удалить
pick g7h8i9j Add tests
```

**4. Изменить порядок коммитов**

```
pick g7h8i9j Add tests           ← переместили вверх
pick a1b2c3d Add login form
pick d4e5f6g Fix typo
```

**5. Редактировать коммит**

```
pick a1b2c3d Add login form
edit d4e5f6g Fix typo             ← остановиться для правки
pick g7h8i9j Add tests
```

Затем:
```bash
# Внесите изменения
# ... edit files ...
git add .
git commit --amend
git rebase --continue
```

### Практический пример

```bash
# У вас есть 5 "грязных" коммитов:
git log --oneline
# a1b2c3d WIP
# d4e5f6g Add feature
# g7h8i9j Fix
# j9k8l7m Debug
# m7n6o5p Add tests

# Приведите их в порядок
git rebase -i HEAD~5

# Измените на:
pick d4e5f6g Add feature
fixup g7h8i9j Fix                # объединить
fixup j9k8l7m Debug              # объединить
pick m7n6o5p Add tests
drop a1b2c3d WIP                 # удалить

# Сохраните и закройте

# Теперь:
git log --oneline
# x1y2z3w Add tests
# a4b5c6d Add feature
```

**⚠️ ВАЖНО:** Никогда не редактируйте историю публичных веток!

---

## 🍒 Cherry-pick

**Cherry-pick** — применение конкретного коммита из другой ветки.

### Концепция

```
main:     A ── B ── C
                ╲
feature:         D ── E ── F
                      ↓
                 cherry-pick E
                      ↓
main:     A ── B ── C ── E'
```

### Использование

```bash
# Применить коммит из другой ветки
git cherry-pick abc123

# Применить несколько коммитов
git cherry-pick abc123 def456 ghi789

# Применить диапазон коммитов
git cherry-pick abc123..ghi789
```

### Когда использовать

1. **Hotfix в несколько веток**
   ```bash
   # Исправили баг в main
   git switch main
   git commit -m "Fix critical bug"

   # Нужно также в release-1.0
   git switch release-1.0
   git cherry-pick main
   ```

2. **Взять фичу из заброшенной ветки**
   ```bash
   # Есть хороший коммит в старой ветке
   git cherry-pick old-branch~3
   ```

3. **Выборочное применение изменений**

### Разрешение конфликтов

```bash
git cherry-pick abc123
# CONFLICT ...

# Разрешите конфликт
git add resolved-file.txt

# Продолжить
git cherry-pick --continue

# Или отменить
git cherry-pick --abort
```

---

## 💾 Stash — временное хранилище

**Stash** — временно сохранить изменения, не создавая коммит.

### Базовое использование

```bash
# Сохранить изменения
git stash

# Вернуть изменения
git stash pop

# Посмотреть список stash
git stash list
```

### Подробнее

```bash
# Сохранить с сообщением
git stash save "WIP: feature login"

# Сохранить включая untracked файлы
git stash -u

# Сохранить включая ignored файлы
git stash -a

# Посмотреть содержимое stash
git stash show
git stash show -p  # с изменениями

# Применить stash, но не удалять
git stash apply

# Применить конкретный stash
git stash apply stash@{1}

# Удалить stash
git stash drop stash@{0}

# Очистить все stash
git stash clear
```

### Практический сценарий

```bash
# Работаете над feature
git switch feature-login
# ... editing files ...

# Срочно нужно исправить баг в main
git stash save "WIP: login form"

# Переключаетесь на main
git switch main
# ... fix bug ...
git commit -am "Fix critical bug"

# Возвращаетесь к feature
git switch feature-login
git stash pop

# Продолжаете работу
```

### Создание ветки из stash

```bash
# Если stash конфликтует
git stash branch new-feature-branch stash@{0}
```

---

## ↩️ Reset, Revert, Restore

### Reset — перемещение HEAD

```bash
# Отменить последний коммит, оставить изменения
git reset HEAD~1
# или
git reset --mixed HEAD~1

# Отменить и оставить в staging
git reset --soft HEAD~1

# Отменить и удалить изменения (ОПАСНО!)
git reset --hard HEAD~1
```

**Типы reset:**

```
--soft:  Рабочая папка [✓]  Staging [✓]  История [изменена]
--mixed: Рабочая папка [✓]  Staging [✗]  История [изменена]
--hard:  Рабочая папка [✗]  Staging [✗]  История [изменена]
```

**Пример:**

```bash
# Отменить 3 последних коммита
git reset HEAD~3

# Вернуть ветку к конкретному коммиту
git reset --hard abc123
```

**⚠️ ОПАСНО:** `--hard` удаляет изменения безвозвратно!

### Revert — безопасная отмена

```bash
# Создать новый коммит, отменяющий изменения
git revert abc123

# Отменить последний коммит
git revert HEAD

# Отменить несколько коммитов
git revert HEAD~3..HEAD
```

**Разница между reset и revert:**

```
Reset (переписывает историю):
A ── B ── C ── D
          ↑
      reset → HEAD переместился

Revert (создает новый коммит):
A ── B ── C ── D ── E
                    ↑
                 отменяет D
```

**Когда использовать:**
- **Reset**: локальные коммиты, не опубликованные
- **Revert**: публичные коммиты

### Restore — отмена изменений в файлах

```bash
# Отменить изменения в файле
git restore file.txt

# Отменить все изменения
git restore .

# Убрать из staging
git restore --staged file.txt

# Восстановить из конкретного коммита
git restore --source=HEAD~2 file.txt
```

---

## 🔍 Reflog — журнал всех действий

**Reflog** — история всех перемещений HEAD.

### Просмотр reflog

```bash
# Полный reflog
git reflog

# Reflog для конкретной ветки
git reflog show main
```

**Результат:**

```
a1b2c3d HEAD@{0}: commit: Add feature
d4e5f6g HEAD@{1}: pull: Fast-forward
g7h8i9j HEAD@{2}: checkout: moving from feature to main
j9k8l7m HEAD@{3}: commit: Fix bug
```

### Восстановление потерянных коммитов

```bash
# Случайно удалили ветку
git branch -D feature-login
# Deleted branch feature-login (was abc123).

# Найти в reflog
git reflog
# abc123 HEAD@{1}: commit: Complete login feature

# Восстановить
git branch feature-login abc123
```

### Отмена reset

```bash
# Сделали reset
git reset --hard HEAD~3

# Передумали!
git reflog
# найти хеш до reset

git reset --hard a1b2c3d
```

**💡 Reflog — это страховка от ошибок!**

---

## 📦 Submodules

**Submodule** — вложенный Git-репозиторий внутри основного.

### Добавление submodule

```bash
# Добавить submodule
git submodule add https://github.com/user/library.git libs/library

# Структура:
# проект/
# ├── .gitmodules
# ├── libs/
# │   └── library/  ← submodule
# └── src/
```

### Клонирование проекта с submodules

```bash
# Вариант 1: клонировать и инициализировать
git clone https://github.com/user/project.git
cd project
git submodule init
git submodule update

# Вариант 2: одной командой
git clone --recurse-submodules https://github.com/user/project.git
```

### Обновление submodules

```bash
# Обновить один submodule
cd libs/library
git pull origin main

# Обновить все submodules
git submodule update --remote

# Обновить и переключить на последний commit
git submodule update --remote --merge
```

### Удаление submodule

```bash
# Удалить submodule
git submodule deinit libs/library
git rm libs/library
rm -rf .git/modules/libs/library
```

---

## 🎣 Git Hooks

**Hooks** — скрипты, которые запускаются при Git-событиях.

### Расположение

```
.git/hooks/
├── pre-commit.sample
├── pre-push.sample
├── commit-msg.sample
└── ...
```

### Создание hook

```bash
# Создать pre-commit hook
cat > .git/hooks/pre-commit << 'EOF'
#!/bin/sh

# Запретить commit если есть console.log
if git diff --cached | grep -q "console.log"; then
    echo "❌ Найден console.log! Удалите перед commit."
    exit 1
fi

# Запустить тесты
npm test
if [ $? -ne 0 ]; then
    echo "❌ Тесты не прошли!"
    exit 1
fi

echo "✅ Pre-commit проверки пройдены"
EOF

# Сделать исполняемым
chmod +x .git/hooks/pre-commit
```

### Популярные hooks

**pre-commit** — перед созданием коммита

```bash
#!/bin/sh
# Проверка форматирования
npm run lint
```

**commit-msg** — проверка сообщения коммита

```bash
#!/bin/sh
# Требовать формат: "feat: ", "fix: ", etc.
commit_msg=$(cat $1)
if ! echo "$commit_msg" | grep -qE "^(feat|fix|docs|style|refactor|test|chore):"; then
    echo "❌ Commit message должно начинаться с типа: feat|fix|docs|..."
    exit 1
fi
```

**pre-push** — перед push

```bash
#!/bin/sh
# Запретить push в main
branch=$(git rev-parse --abbrev-ref HEAD)
if [ "$branch" = "main" ]; then
    echo "❌ Прямой push в main запрещен!"
    exit 1
fi
```

### Husky — управление hooks

```bash
# Установить husky
npm install --save-dev husky

# Инициализировать
npx husky install

# Добавить hook
npx husky add .husky/pre-commit "npm test"
```

---

## 📋 Шпаргалка: продвинутые команды

```bash
# Rebase
git rebase main                      # rebase на main
git rebase -i HEAD~3                 # interactive rebase
git rebase --continue                # продолжить после конфликта
git rebase --abort                   # отменить rebase

# Cherry-pick
git cherry-pick abc123               # применить коммит
git cherry-pick abc123..def456       # диапазон коммитов

# Stash
git stash                            # сохранить изменения
git stash pop                        # вернуть и удалить
git stash apply                      # вернуть, не удаляя
git stash list                       # список stash

# Reset
git reset HEAD~1                     # отменить коммит (--mixed)
git reset --soft HEAD~1              # в staging
git reset --hard HEAD~1              # удалить (ОПАСНО)

# Revert
git revert abc123                    # отменить коммит

# Restore
git restore file.txt                 # отменить изменения
git restore --staged file.txt        # убрать из staging

# Reflog
git reflog                           # история HEAD
git reset --hard HEAD@{1}            # восстановить состояние
```

---

## 🔜 Что дальше?

Вы освоили продвинутые техники Git! Теперь вы знаете:
- ✅ Разницу между merge и rebase
- ✅ Как редактировать историю
- ✅ Как использовать stash
- ✅ Различные способы отмены изменений
- ✅ Как восстанавливать потерянное

**Следующий урок:** [Git Workflows](08-workflows.md)

---

[← Предыдущий урок: Совместная работа](06-collaboration.md) | [Назад к оглавлению](../README.md) | [Следующий урок: Git Workflows →](08-workflows.md)
