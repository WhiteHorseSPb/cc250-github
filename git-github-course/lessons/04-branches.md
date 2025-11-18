# Урок 4: Работа с ветками

## 📌 Что вы узнаете в этом уроке

- Что такое ветки и зачем они нужны
- Как создавать и переключать ветки
- Как сливать ветки (merge)
- Как разрешать конфликты
- Стратегии слияния
- Удаление веток
- Работа с удаленными ветками

---

## 🌿 Что такое ветки?

**Ветка (branch)** — это независимая линия разработки в Git.

### Аналогия с реальной жизнью

Представьте книгу с альтернативными концовками:

```
Глава 1 → Глава 2 → Глава 3
                        ↓
                   ┌────┴────┐
                   ↓         ↓
              Концовка A  Концовка B
              (ветка 1)   (ветка 2)
```

Так же работают ветки в Git!

### Зачем нужны ветки?

1. **Изолированная разработка фич**
   ```
   main:     A──B──C──D──E
               ╲
   feature:     F──G
   ```
   Работаете над новой фичей, не трогая основной код.

2. **Исправление багов**
   ```
   main:     A──B──C──D
               ╲
   bugfix:     E──F
   ```
   Срочное исправление в отдельной ветке.

3. **Эксперименты**
   ```
   main:         A──B──C
                   ╲
   experiment:     D──E (если не понравилось — просто удалите!)
   ```

4. **Командная работа**
   ```
   main:        A──────────G
                 ╲        ╱
   developer1:   B──C    ╱
                   ╲    ╱
   developer2:     D──E──F
   ```
   Каждый работает в своей ветке.

---

## 📊 Как устроены ветки в Git

Ветка — это просто **указатель на коммит**!

```
Коммиты:  A ← B ← C ← D
                     ↑
                   main (указатель)
                   HEAD (где мы сейчас)
```

Когда создаете новый коммит, ветка движется вперед:

```
До:   A ← B ← C ← D
                 ↑
               main

После commit:
      A ← B ← C ← D ← E
                     ↑
                   main
```

---

## 🔨 Создание и переключение веток

### Просмотр веток

```bash
# Список локальных веток
git branch

# Список всех веток (включая удаленные)
git branch -a

# Список с последними коммитами
git branch -v
```

**Результат:**
```
* main
  feature-login
  bugfix-header
```

`*` показывает текущую ветку.

### Создание новой ветки

```bash
# Создать ветку
git branch feature-navbar

# Проверить
git branch
```

**Результат:**
```
  feature-navbar
* main
```

**Важно:** Ветка создана, но мы все еще на `main`!

```
A ← B ← C ← D
           ↑ ↑
          main feature-navbar
           ↑
          HEAD
```

### Переключение на ветку

```bash
# Переключиться на ветку
git checkout feature-navbar

# Проверить
git branch
```

**Результат:**
```
* feature-navbar
  main
```

```
A ← B ← C ← D
           ↑ ↑
          main feature-navbar
               ↑
              HEAD
```

### Создать и сразу переключиться

```bash
# Старый способ
git checkout -b feature-login

# Новый способ (Git 2.23+)
git switch -c feature-login

# Или создать из конкретного коммита
git checkout -b bugfix a1b2c3d
```

### Переключение между ветками

```bash
# Старый способ
git checkout main
git checkout feature-login

# Новый способ (рекомендуется)
git switch main
git switch feature-login

# Вернуться на предыдущую ветку
git switch -
```

---

## 🎯 Практический пример: создание ветки

```bash
# 1. Убедимся, что мы на main
git switch main

# 2. Создадим ветку для новой фичи
git switch -c feature-user-profile

# 3. Создадим новый файл
cat > profile.html << EOF
<!DOCTYPE html>
<html>
<head>
    <title>Профиль пользователя</title>
</head>
<body>
    <h1>Профиль</h1>
    <p>Имя: Иван Иванов</p>
</body>
</html>
EOF

# 4. Закоммитим
git add profile.html
git commit -m "Добавлена страница профиля пользователя"

# 5. Добавим стили
cat > profile.css << EOF
h1 {
    color: blue;
}
EOF

git add profile.css
git commit -m "Добавлены стили для профиля"

# 6. Посмотрим на граф
git log --oneline --graph --all
```

**Результат:**
```
* e5f6g7h (HEAD -> feature-user-profile) Добавлены стили для профиля
* d4e5f6g Добавлена страница профиля пользователя
* c3d4e5f (main) Предыдущий коммит
```

---

## 🔀 Слияние веток (Merge)

После завершения работы в ветке, нужно **объединить** изменения с основной веткой.

### Fast-Forward Merge (простое слияние)

Когда в main не было новых коммитов:

```bash
# Переключаемся на main
git switch main

# Сливаем feature ветку
git merge feature-user-profile
```

**Что происходит:**

```
До merge:
main:     A ── B ── C
                    ╲
feature:             D ── E
                          ↑
                         HEAD

После merge (fast-forward):
main:     A ── B ── C ── D ── E
                              ↑
                          main, HEAD
```

**Результат:**
```
Updating c3d4e5f..e5f6g7h
Fast-forward
 profile.html | 10 ++++++++++
 profile.css  |  3 +++
 2 files changed, 13 insertions(+)
```

### Three-Way Merge (слияние с merge-коммитом)

Когда в обеих ветках были изменения:

```bash
# На main были коммиты
git switch main
echo "News" >> index.html
git commit -am "Добавлены новости"

# Сливаем feature
git merge feature-user-profile
```

**Что происходит:**

```
До merge:
              D ── E (feature)
             ╱
main: A ── B ── C ── F
                     ↑
                    HEAD

После merge:
              D ── E (feature)
             ╱      ╲
main: A ── B ── C ── F ── M
                          ↑
                        HEAD
```

M — это **merge-коммит**, который объединяет изменения.

**Результат:**
```
Merge made by the 'ort' strategy.
 profile.html | 10 ++++++++++
 profile.css  |  3 +++
 2 files changed, 13 insertions(+)
```

Git автоматически создаст merge-коммит с сообщением типа:
```
Merge branch 'feature-user-profile' into main
```

---

## ⚔️ Конфликты слияния

**Конфликт** возникает, когда изменения в двух ветках противоречат друг другу.

### Когда возникают конфликты?

Обе ветки изменили **одни и те же строки** в одном файле.

### Пример создания конфликта

```bash
# 1. На main изменяем index.html
git switch main
echo "<h1>Главная страница</h1>" > index.html
git commit -am "Обновлен заголовок на главной"

# 2. Создаем ветку и там тоже меняем index.html
git switch -c feature-redesign
echo "<h1>Добро пожаловать!</h1>" > index.html
git commit -am "Новый дизайн главной страницы"

# 3. Пытаемся слить
git switch main
git merge feature-redesign
```

**Результат:**
```
Auto-merging index.html
CONFLICT (content): Merge conflict in index.html
Automatic merge failed; fix conflicts and then commit the result.
```

💥 **Конфликт!**

### Как выглядит конфликт

```bash
git status
```

```
On branch main
You have unmerged paths.
  (fix conflicts and run "git commit")
  (use "git merge --abort" to abort the merge)

Unmerged paths:
  (use "git add <file>..." to mark resolution)
        both modified:   index.html
```

Откроем файл:

```html
<<<<<<< HEAD
<h1>Главная страница</h1>
=======
<h1>Добро пожаловать!</h1>
>>>>>>> feature-redesign
```

**Разбор маркеров:**
- `<<<<<<< HEAD` — начало изменений в текущей ветке (main)
- `=======` — разделитель
- `>>>>>>> feature-redesign` — конец изменений из сливаемой ветки

### Разрешение конфликта

**Вариант 1: Вручную**

Отредактируйте файл, оставив нужный вариант:

```html
<h1>Добро пожаловать на главную страницу!</h1>
```

Или оставьте оба варианта, или напишите что-то новое — решать вам!

**Вариант 2: Выбрать одну из версий**

```bash
# Взять версию из текущей ветки (main)
git checkout --ours index.html

# Взять версию из сливаемой ветки
git checkout --theirs index.html
```

**Завершение слияния:**

```bash
# 1. Отметить конфликт как разрешенный
git add index.html

# 2. Завершить merge
git commit

# Git предложит сообщение:
# "Merge branch 'feature-redesign' into main"
# Можете оставить как есть или изменить
```

### Отмена слияния

Если запутались:

```bash
# Отменить merge и вернуться к состоянию до него
git merge --abort
```

---

## 🛠️ Инструменты для разрешения конфликтов

### Графический инструмент

```bash
git mergetool
```

Git откроет настроенный инструмент (например, VS Code, Meld, KDiff3).

### Настройка VS Code как merge tool

```bash
git config --global merge.tool vscode
git config --global mergetool.vscode.cmd 'code --wait $MERGED'
```

### В VS Code

VS Code автоматически подсвечивает конфликты и предлагает кнопки:
- **Accept Current Change** — оставить версию из HEAD
- **Accept Incoming Change** — взять версию из сливаемой ветки
- **Accept Both Changes** — оставить оба варианта
- **Compare Changes** — сравнить в diff режиме

---

## 🎭 Стратегии слияния

### 1. Fast-Forward (по умолчанию, если возможно)

```bash
git merge feature-branch
```

Просто двигает указатель main вперед.

### 2. No Fast-Forward (всегда создавать merge-коммит)

```bash
git merge --no-ff feature-branch
```

**Зачем:**
- Сохраняет информацию, что была ветка
- История показывает логическую группировку коммитов

```
С --ff (fast-forward):
main: A ── B ── C ── D ── E

С --no-ff:
            D ── E
           ╱      ╲
main: A ── B ── C ── M
```

### 3. Squash (сжать все коммиты в один)

```bash
git merge --squash feature-branch
git commit -m "Добавлена фича: профиль пользователя"
```

**Что происходит:**
- Все изменения из ветки применяются
- Но записываются как ОДИН коммит
- История становится чище

```
feature: D ── E ── F ── G (4 коммита)
              ↓
main:   ... ── X (1 коммит с теми же изменениями)
```

**Когда использовать:**
- Много мелких "грязных" коммитов в feature ветке
- Хотите чистую историю в main

---

## 🗑️ Удаление веток

### Удаление локальной ветки

```bash
# Удалить ветку (только если она слита)
git branch -d feature-user-profile

# Принудительное удаление (даже если не слита)
git branch -D experimental-feature
```

**Результат:**
```
Deleted branch feature-user-profile (was e5f6g7h).
```

### Удаление удаленной ветки

```bash
# Удалить ветку на сервере (GitHub)
git push origin --delete feature-user-profile
```

### Очистка устаревших веток

```bash
# Показать ветки, которые уже слиты в main
git branch --merged main

# Показать ветки, которые НЕ слиты
git branch --no-merged main

# Удалить все слитые ветки (кроме текущей и main)
git branch --merged main | grep -v "main" | grep -v "^\*" | xargs git branch -d
```

---

## 🌍 Работа с удаленными ветками

### Просмотр удаленных веток

```bash
# Список удаленных веток
git branch -r

# Все ветки (локальные + удаленные)
git branch -a
```

**Результат:**
```
* main
  feature-login
  remotes/origin/main
  remotes/origin/feature-navbar
  remotes/origin/bugfix-header
```

### Отправка ветки на сервер

```bash
# Отправить ветку
git push origin feature-login

# Отправить и установить отслеживание
git push -u origin feature-login

# После -u можно просто:
git push
```

### Получение веток с сервера

```bash
# Скачать информацию о ветках (но не сливать)
git fetch origin

# Скачать и переключиться на удаленную ветку
git checkout -b feature-navbar origin/feature-navbar

# Новый способ (Git 2.23+)
git switch feature-navbar  # Git сам найдет удаленную ветку
```

### Отслеживание удаленных веток

```bash
# Установить отслеживание для текущей ветки
git branch -u origin/feature-login

# Проверить, какие ветки что отслеживают
git branch -vv
```

**Результат:**
```
* feature-login  a1b2c3d [origin/feature-login] Add login form
  main           d4e5f6g [origin/main: ahead 2] Latest changes
```

---

## 🎯 Практический пример: Полный workflow

Типичный рабочий процесс с ветками:

```bash
# 1. Обновляем main
git switch main
git pull origin main

# 2. Создаем ветку для новой фичи
git switch -c feature-shopping-cart

# 3. Работаем (несколько коммитов)
echo "cart.html" > cart.html
git add cart.html
git commit -m "Добавлена страница корзины"

echo "cart.js" > cart.js
git add cart.js
git commit -m "Добавлена логика корзины"

echo "cart.css" > cart.css
git add cart.css
git commit -m "Добавлены стили корзины"

# 4. Отправляем на GitHub
git push -u origin feature-shopping-cart

# 5. Создаем Pull Request на GitHub
# (через веб-интерфейс)

# 6. После одобрения — сливаем
git switch main
git pull origin main  # на всякий случай
git merge feature-shopping-cart

# 7. Отправляем main
git push origin main

# 8. Удаляем ветку
git branch -d feature-shopping-cart
git push origin --delete feature-shopping-cart
```

---

## 📋 Шпаргалка: работа с ветками

```bash
# Просмотр веток
git branch                    # локальные
git branch -r                 # удаленные
git branch -a                 # все
git branch -v                 # с последними коммитами

# Создание и переключение
git branch feature            # создать
git switch feature            # переключиться
git switch -c feature         # создать и переключиться
git switch -                  # предыдущая ветка

# Слияние
git merge feature             # слить feature в текущую ветку
git merge --no-ff feature     # с merge-коммитом
git merge --squash feature    # сжать в один коммит
git merge --abort             # отменить слияние

# Удаление
git branch -d feature         # удалить (если слита)
git branch -D feature         # удалить принудительно

# Удаленные ветки
git push origin feature       # отправить
git push -u origin feature    # отправить и отслеживать
git push origin --delete feature  # удалить на сервере
```

---

## ⚠️ Частые ошибки и как их избежать

### 1. Забыли переключиться на новую ветку

```bash
# ❌ Неправильно
git branch feature-login
# ... работаете, но все еще на main!

# ✅ Правильно
git switch -c feature-login
```

### 2. Пытаетесь переключиться с несохраненными изменениями

```
error: Your local changes to the following files would be overwritten by checkout:
        index.html
Please commit your changes or stash them before you switch branches.
```

**Решение:**
```bash
# Вариант 1: Закоммитить
git commit -am "WIP: работа в процессе"

# Вариант 2: Спрятать (stash)
git stash
git switch other-branch
# ... работа в другой ветке
git switch back
git stash pop
```

### 3. Слили не ту ветку

```bash
# Отменить последний merge (если еще не запушили)
git reset --hard HEAD~1
```

### 4. Конфликт при merge

**Не паникуйте!**
1. Посмотрите файлы с конфликтами: `git status`
2. Откройте каждый файл и разрешите конфликты
3. `git add <файл>` для каждого разрешенного
4. `git commit` для завершения

Или отмените: `git merge --abort`

---

## 🤔 Частые вопросы

### Q: Когда создавать новую ветку?

**A:** Всегда! Для каждой новой фичи, багфикса, эксперимента.

### Q: Можно ли переключиться на ветку с несохраненными изменениями?

**A:** Только если изменения не конфликтуют. Иначе используйте `git stash`.

### Q: В чем разница между `git switch` и `git checkout`?

**A:**
- `git checkout` — старая команда, делает много разного
- `git switch` — новая команда (Git 2.23+), только для веток
- Используйте `git switch` — это проще и понятнее

### Q: Нужно ли удалять ветки после слияния?

**A:** Рекомендуется. Это очищает список веток. Историю коммитов удаление не затронет.

### Q: Что делать, если случайно удалил ветку?

**A:**
```bash
# Найти хеш последнего коммита удаленной ветки
git reflog

# Восстановить
git branch feature-name <commit-hash>
```

---

## 🎯 Практические задания

### Задание 1: Создание и слияние ветки

1. Создайте репозиторий с файлом README.md
2. Создайте ветку `feature-about`
3. Добавьте файл `about.html`
4. Закоммитьте
5. Вернитесь на `main`
6. Слейте `feature-about`
7. Удалите ветку `feature-about`

### Задание 2: Разрешение конфликта

1. На main создайте `config.txt` с текстом "version=1.0"
2. Создайте ветку `update-version`
3. В ветке `update-version` измените на "version=2.0"
4. Вернитесь на main и измените на "version=1.5"
5. Попробуйте слить `update-version`
6. Разрешите конфликт, оставив "version=2.0"

<details>
<summary>Посмотреть решения</summary>

**Задание 1:**
```bash
mkdir branch-practice && cd branch-practice
git init
echo "# My Project" > README.md
git add README.md
git commit -m "Initial commit"

git switch -c feature-about
echo "<h1>About Us</h1>" > about.html
git add about.html
git commit -m "Add about page"

git switch main
git merge feature-about
git branch -d feature-about
```

**Задание 2:**
```bash
echo "version=1.0" > config.txt
git add config.txt
git commit -m "Add config"

git switch -c update-version
echo "version=2.0" > config.txt
git commit -am "Update to version 2.0"

git switch main
echo "version=1.5" > config.txt
git commit -am "Update to version 1.5"

git merge update-version
# Конфликт!

# Редактируем config.txt, оставляем version=2.0
echo "version=2.0" > config.txt
git add config.txt
git commit -m "Merge update-version: resolve conflict"
```

</details>

---

## 🔜 Что дальше?

Вы освоили работу с ветками — один из самых мощных инструментов Git! Теперь вы знаете:
- ✅ Как создавать и переключать ветки
- ✅ Как сливать ветки
- ✅ Как разрешать конфликты
- ✅ Разные стратегии слияния

Следующий шаг — научиться работать с GitHub!

**Следующий урок:** [Основы GitHub](05-github-basics.md)

---

[← Предыдущий урок: Базовые команды](03-basic-commands.md) | [Назад к оглавлению](../README.md) | [Следующий урок: Основы GitHub →](05-github-basics.md)
