# Урок 9: Troubleshooting и решение частых проблем

## 📌 Что вы узнаете в этом уроке

- Частые ошибки и как их исправить
- Восстановление потерянных данных
- Исправление истории
- Работа с конфликтами
- Проблемы с удаленными репозиториями
- Очистка и оптимизация репозитория
- Отладка Git

---

## 🆘 Частые ошибки и решения

### 1. "I committed to the wrong branch!"

**Проблема:** Сделали коммит в main вместо feature ветки.

```bash
# Ситуация:
# main: A ── B ── C ── X  ← случайный коммит
```

**Решение:**

```bash
# 1. Создать ветку с текущего состояния
git branch feature-fix

# 2. Откатить main на один коммит назад
git reset --hard HEAD~1

# 3. Переключиться на новую ветку
git switch feature-fix

# Теперь:
# main: A ── B ── C
# feature-fix: A ── B ── C ── X
```

---

### 2. "I need to undo the last commit"

**Проблема:** Последний коммит был ошибкой.

**Решение 1:** Отменить коммит, сохранить изменения

```bash
# Изменения вернутся в рабочую директорию
git reset HEAD~1

# Или оставить в staging area
git reset --soft HEAD~1
```

**Решение 2:** Полностью удалить коммит и изменения

```bash
# ⚠️ ОПАСНО! Изменения будут потеряны
git reset --hard HEAD~1
```

**Решение 3:** Для опубликованного коммита

```bash
# Создать новый коммит, отменяющий предыдущий
git revert HEAD
```

---

### 3. "I accidentally deleted a branch"

**Проблема:** Удалили ветку с важными изменениями.

```bash
git branch -D important-feature
# Deleted branch important-feature (was a1b2c3d).
```

**Решение:**

```bash
# 1. Найти в reflog
git reflog

# Результат:
# a1b2c3d HEAD@{1}: commit: Important changes

# 2. Восстановить ветку
git branch important-feature a1b2c3d

# Или сразу вернуться на этот коммит
git checkout -b important-feature a1b2c3d
```

---

### 4. "I committed secrets/passwords"

**Проблема:** Случайно закоммитили файл с паролями.

**Решение 1:** Если еще не запушили

```bash
# Удалить файл из последнего коммита
git rm --cached secrets.env
git commit --amend --no-edit

# Добавить в .gitignore
echo "secrets.env" >> .gitignore
git add .gitignore
git commit -m "Add secrets.env to gitignore"
```

**Решение 2:** Если уже запушили

```bash
# Использовать git filter-branch (старый способ)
git filter-branch --force --index-filter \
  'git rm --cached --ignore-unmatch secrets.env' \
  --prune-empty --tag-name-filter cat -- --all

# Или BFG Repo-Cleaner (рекомендуется)
# https://rtyley.github.io/bfg-repo-cleaner/
bfg --delete-files secrets.env
git reflog expire --expire=now --all
git gc --prune=now --aggressive

# Force push (⚠️ предупредите команду!)
git push --force --all
```

**⚠️ Важно:**
- Смените все пароли/токены!
- Секреты были в истории Git, они скомпрометированы

---

### 5. "Detached HEAD state"

**Проблема:** Переключились на коммит вместо ветки.

```
You are in 'detached HEAD' state...
```

**Что это значит:** HEAD указывает на коммит, а не на ветку.

**Решение 1:** Вернуться на ветку

```bash
git switch main
# или
git checkout main
```

**Решение 2:** Создать ветку из текущего состояния

```bash
git switch -c new-branch-name
# или
git checkout -b new-branch-name
```

---

### 6. "Merge conflicts everywhere!"

**Проблема:** Много конфликтов при слиянии.

**Решение:**

```bash
# 1. Посмотреть конфликтующие файлы
git status

# Результат:
# Unmerged paths:
#   both modified:   file1.js
#   both modified:   file2.js

# 2. Выбрать стратегию

# Вариант А: Взять все изменения из их ветки
git checkout --theirs file1.js
git add file1.js

# Вариант Б: Взять все свои изменения
git checkout --ours file2.js
git add file2.js

# Вариант В: Отменить merge и попробовать rebase
git merge --abort
git rebase their-branch
# Конфликты будут применяться по одному коммиту

# 3. Использовать merge tool
git mergetool

# 4. Завершить merge
git commit
```

---

### 7. "Cannot push: rejected"

**Проблема:**

```
! [rejected]        main -> main (fetch first)
error: failed to push some refs
```

**Причина:** На сервере есть коммиты, которых нет у вас локально.

**Решение:**

```bash
# 1. Получить изменения
git pull origin main

# 2. Если есть конфликты - разрешить
# ... resolve conflicts ...
git add .
git commit

# 3. Push
git push origin main
```

**Альтернатива:** Rebase вместо merge

```bash
git pull --rebase origin main
git push origin main
```

---

### 8. "I want to change the commit message"

**Проблема:** Опечатка в сообщении коммита.

**Решение 1:** Последний коммит (не запушен)

```bash
git commit --amend -m "Новое сообщение"
```

**Решение 2:** Последний коммит (уже запушен)

```bash
git commit --amend -m "Новое сообщение"
git push --force-with-lease origin branch-name
```

**Решение 3:** Старый коммит

```bash
git rebase -i HEAD~5  # последние 5 коммитов

# В редакторе изменить pick на reword:
reword a1b2c3d Old message
pick d4e5f6g Another commit

# Сохранить, Git откроет редактор для нового сообщения
```

---

### 9. "How do I undo a pushed commit?"

**Проблема:** Коммит уже на сервере, но нужно его отменить.

**Решение:** Используйте revert (не reset!)

```bash
# Создать коммит, отменяющий изменения
git revert abc123

# Для нескольких коммитов
git revert abc123 def456 ghi789

# Push
git push origin main
```

**❌ НЕ делайте:**

```bash
# Это сломает историю у всех!
git reset --hard HEAD~1
git push --force origin main
```

---

### 10. "I merged the wrong branch"

**Проблема:** Случайно слили не ту ветку.

**Решение 1:** Если merge commit был последним

```bash
git reset --hard HEAD~1
```

**Решение 2:** Если merge был не последним

```bash
# Найти хеш merge commit
git log --oneline --graph

# Revert merge commit
git revert -m 1 abc123
```

---

## 🔍 Восстановление потерянных данных

### Найти "потерянный" коммит

```bash
# Показать все действия
git reflog

# Искать по сообщению
git reflog | grep "commit message"

# Восстановить
git checkout abc123
git branch recovered-branch
```

### Восстановить удаленный файл

```bash
# Файл был удален в последнем коммите
git checkout HEAD~1 -- deleted-file.txt

# Файл был удален давно
git log --all --full-history -- deleted-file.txt
git checkout abc123 -- deleted-file.txt
```

### Восстановить после git reset --hard

```bash
# Это сработает, если не прошло много времени
git reflog
git reset --hard HEAD@{1}
```

---

## 🧹 Очистка репозитория

### Удалить неотслеживаемые файлы

```bash
# Посмотреть, что будет удалено (dry run)
git clean -n

# Удалить файлы
git clean -f

# Удалить файлы и директории
git clean -fd

# Удалить включая игнорируемые файлы
git clean -fdx
```

### Удалить старые ветки

```bash
# Локально - ветки, которые уже слиты
git branch --merged main | grep -v "main" | xargs git branch -d

# Удалить remote-tracking ветки, которых нет на сервере
git fetch --prune

# Или
git remote prune origin
```

### Оптимизация репозитория

```bash
# Сжать репозиторий
git gc --aggressive --prune=now

# Проверить размер
du -sh .git

# Найти большие файлы
git rev-list --objects --all \
  | git cat-file --batch-check='%(objecttype) %(objectname) %(objectsize) %(rest)' \
  | sed -n 's/^blob //p' \
  | sort --numeric-sort --key=2 \
  | tail -n 10
```

---

## 🔧 Исправление истории

### Объединить несколько коммитов

```bash
# Последние 3 коммита
git rebase -i HEAD~3

# В редакторе:
pick a1b2c3d First commit
squash d4e5f6g Second commit  ← объединить с первым
squash g7h8i9j Third commit   ← и этот тоже
```

### Разделить коммит

```bash
git rebase -i HEAD~3

# В редакторе:
edit a1b2c3d Commit to split

# Git остановится на этом коммите
git reset HEAD~1

# Создать несколько коммитов
git add file1.js
git commit -m "Part 1"

git add file2.js
git commit -m "Part 2"

git rebase --continue
```

### Удалить файл из всей истории

```bash
# ⚠️ Это переписывает историю!

# BFG Repo-Cleaner (рекомендуется)
bfg --delete-files large-file.bin
git reflog expire --expire=now --all
git gc --prune=now --aggressive

# Или git filter-branch
git filter-branch --tree-filter 'rm -f large-file.bin' HEAD
```

---

## 🐛 Отладка

### Найти коммит, который сломал код (git bisect)

```bash
# Начать bisect
git bisect start

# Текущее состояние сломано
git bisect bad

# Известный рабочий коммит
git bisect good abc123

# Git переключит на средний коммит
# Тестируете код...

# Если работает:
git bisect good

# Если сломано:
git bisect bad

# Повторяете, пока Git не найдет проблемный коммит

# Завершить
git bisect reset
```

### Автоматический bisect

```bash
git bisect start HEAD abc123
git bisect run npm test

# Git автоматически найдет коммит, где тесты упали
```

### Найти автора изменения (git blame)

```bash
# Кто менял каждую строку файла
git blame file.js

# С более читаемым форматом
git blame -w file.js  # игнорировать пробелы

# Для конкретных строк
git blame -L 10,20 file.js

# Посмотреть изменения до конкретного коммита
git blame abc123~ file.js
```

---

## 📋 Диагностика проблем

### Проверка конфигурации

```bash
# Вся конфигурация
git config --list --show-origin

# Проверка remote
git remote -v

# Проверка отслеживания веток
git branch -vv
```

### Проверка статуса

```bash
# Полный статус
git status

# Короткий статус
git status -s

# Показать игнорируемые файлы
git status --ignored
```

### Подробная информация о коммите

```bash
# Детали коммита
git show abc123

# Что изменилось
git show abc123 --stat

# Только конкретный файл
git show abc123:path/to/file.js
```

---

## ⚠️ Предотвращение проблем

### 1. Регулярно делайте backup

```bash
# Clone как backup
git clone /path/to/repo /path/to/backup

# Или bundle
git bundle create repo-backup.bundle --all
```

### 2. Используйте pre-commit hooks

```bash
# .git/hooks/pre-commit
#!/bin/sh

# Проверить, нет ли секретов
if git diff --cached | grep -E 'password|secret|api_key'; then
    echo "❌ Найдены подозрительные строки!"
    exit 1
fi

# Запустить тесты
npm test || exit 1
```

### 3. Защитите важные ветки

На GitHub: Settings → Branches → Add rule

- ✅ Require pull request reviews
- ✅ Require status checks
- ✅ Include administrators

### 4. Регулярно синхронизируйте

```bash
# Каждый день перед работой
git fetch --all --prune
git pull --rebase

# Каждую неделю
git gc
```

---

## 📋 Шпаргалка: решение проблем

```bash
# Отменить последний коммит
git reset HEAD~1                   # сохранить изменения
git reset --hard HEAD~1            # удалить изменения

# Восстановить удаленную ветку
git reflog
git branch branch-name abc123

# Изменить последний commit message
git commit --amend -m "New message"

# Отменить merge
git merge --abort                  # во время merge
git reset --hard HEAD~1            # после merge

# Восстановить файл
git checkout HEAD -- file.txt

# Очистить неотслеживаемые файлы
git clean -fd

# Найти проблемный коммит
git bisect start
git bisect bad
git bisect good abc123

# Удалить файл из истории
bfg --delete-files secret.txt
git gc --prune=now --aggressive
```

---

## 🆘 Когда всё совсем плохо

### Nuclear option: начать заново

```bash
# 1. Создать backup текущего кода
cp -r project-dir project-backup

# 2. Клонировать репозиторий заново
cd ..
rm -rf project-dir
git clone git@github.com:user/repo.git project-dir

# 3. Скопировать изменения из backup
# Вручную копируете нужные изменения
```

### Попросить помощи

- 💬 Stack Overflow с тегом `git`
- 📚 Официальная документация Git
- 👥 Спросить коллег
- 🎓 Git IRC: #git на Freenode

---

## 🔜 Что дальше?

Вы научились решать проблемы в Git! Теперь вы знаете:
- ✅ Как исправлять частые ошибки
- ✅ Как восстанавливать потерянные данные
- ✅ Как отлаживать проблемы
- ✅ Как предотвращать проблемы

**Следующий урок:** [Лучшие практики](10-best-practices.md)

---

[← Предыдущий урок: Git Workflows](08-workflows.md) | [Назад к оглавлению](../README.md) | [Следующий урок: Лучшие практики →](10-best-practices.md)
