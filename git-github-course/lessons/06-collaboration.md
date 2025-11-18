# Урок 6: Совместная работа и Pull Requests

## 📌 Что вы узнаете в этом уроке

- Что такое Pull Request (PR)
- Как создать Pull Request
- Code Review — ревью кода
- Работа с комментариями в PR
- Процесс merge Pull Request
- Работа в команде
- GitHub Flow
- Защита веток (Branch Protection)

---

## 🔄 Что такое Pull Request?

**Pull Request (PR)** — это предложение изменений в проект.

### Концепция

```
Ваша ветка:    A ── B ── C ── D ── E
                              ↓
                         Pull Request
                              ↓
Главная ветка: A ── B ── C ───?─── F

"Пожалуйста, влейте мои изменения D и E в главную ветку"
```

### Зачем нужны Pull Requests?

1. **Code Review** — коллеги проверяют код перед слиянием
2. **Обсуждение** — можно обсудить реализацию
3. **Тестирование** — CI/CD автоматически тестирует изменения
4. **Документация** — история почему было принято решение
5. **Контроль качества** — предотвращение багов

---

## 🚀 Создание Pull Request

### Сценарий 1: В своем репозитории

```bash
# 1. Убедитесь, что main актуальна
git switch main
git pull origin main

# 2. Создайте ветку для фичи
git switch -c feature-dark-mode

# 3. Сделайте изменения
cat > dark-mode.css << EOF
body.dark-mode {
    background: #1a1a1a;
    color: #ffffff;
}
EOF

git add dark-mode.css
git commit -m "Add dark mode styles"

# 4. Отправьте ветку на GitHub
git push -u origin feature-dark-mode
```

**На GitHub:**

1. Перейдите в репозиторий
2. Увидите сообщение: "feature-dark-mode had recent pushes"
3. Нажмите **Compare & pull request**
4. Заполните:
   - **Title**: "Add dark mode support"
   - **Description**:
     ```markdown
     ## Изменения
     - Добавлены стили для темной темы
     - Реализован переключатель темы

     ## Тестирование
     - [x] Протестировано в Chrome
     - [x] Протестировано в Firefox
     - [ ] Протестировано в Safari

     Closes #42
     ```
5. Выберите **reviewers** (кто будет проверять)
6. Добавьте **labels** (feature, bug, etc.)
7. Нажмите **Create pull request**

### Сценарий 2: В чужом проекте (Open Source вклад)

```bash
# 1. Сделайте Fork репозитория на GitHub

# 2. Клонируйте ваш fork
git clone git@github.com:ваш-username/awesome-project.git
cd awesome-project

# 3. Добавьте upstream (оригинальный репозиторий)
git remote add upstream git@github.com:original-author/awesome-project.git

# 4. Создайте ветку
git switch -c fix-typo-in-readme

# 5. Сделайте изменения
# Исправьте опечатку в README.md
git add README.md
git commit -m "Fix typo in README"

# 6. Отправьте в ваш fork
git push -u origin fix-typo-in-readme

# 7. На GitHub создайте Pull Request
# base repository: original-author/awesome-project
# base: main
# head repository: ваш-username/awesome-project
# compare: fix-typo-in-readme
```

---

## 📝 Хороший Pull Request

### Структура описания PR

```markdown
## Описание
Краткое описание того, что делает PR в 1-2 предложениях.

## Тип изменения
- [ ] Bug fix (исправление бага)
- [x] New feature (новая функциональность)
- [ ] Breaking change (изменения, ломающие обратную совместимость)
- [ ] Documentation update (обновление документации)

## Изменения
- Добавлен компонент UserProfile
- Обновлены стили для мобильных устройств
- Исправлена ошибка валидации формы

## Скриншоты (если применимо)
![Before](url-to-before-image)
![After](url-to-after-image)

## Как тестировать
1. Запустите `npm install`
2. Запустите `npm run dev`
3. Откройте http://localhost:3000/profile
4. Проверьте, что профиль отображается корректно

## Чеклист
- [x] Код следует стандартам проекта
- [x] Выполнен self-review кода
- [x] Код прокомментирован в сложных местах
- [x] Обновлена документация
- [x] Изменения не генерируют новых предупреждений
- [x] Добавлены тесты
- [x] Все тесты проходят локально
- [x] Зависимые изменения были слиты

## Связанные Issues
Closes #123
Related to #456

## Дополнительный контекст
Добавьте любую дополнительную информацию о PR здесь.
```

### Советы для хорошего PR

✅ **DO (Делайте):**
- Делайте PR маленькими и фокусированными
- Одна фича = один PR
- Пишите понятное описание
- Добавляйте скриншоты для UI изменений
- Ссылайтесь на Issues
- Тестируйте локально перед созданием PR

❌ **DON'T (Не делайте):**
- Не создавайте огромные PR (1000+ строк)
- Не смешивайте разные фичи в одном PR
- Не оставляйте пустое описание
- Не включайте форматирование/рефакторинг вместе с логическими изменениями
- Не коммитьте закомментированный код
- Не включайте изменения в node_modules, .env, etc.

---

## 👀 Code Review

**Code Review** — процесс проверки кода коллегами.

### Как проверять Pull Request

**На GitHub:**

1. Откройте PR
2. Перейдите на вкладку **Files changed**
3. Просмотрите изменения
4. Добавьте комментарии:
   - Наведите на строку → нажмите **+**
   - Напишите комментарий
   - **Add single comment** или **Start a review**

**Локально:**

```bash
# Получить изменения из PR
git fetch origin pull/123/head:pr-123
git switch pr-123

# Просмотреть изменения
git log main..pr-123
git diff main...pr-123

# Тестировать
npm test
npm run dev
```

### Типы комментариев

**1. Вопросы**
```
Почему мы используем setTimeout здесь?
Можно ли использовать async/await?
```

**2. Предложения**
```
Suggestion:
Можно упростить эту функцию:

function sum(a, b) {
  return a + b;
}
```

**3. Проблемы**
```
⚠️ Здесь возможна утечка памяти.
Event listener не удаляется при unmount.
```

**4. Нитпики (мелочи)**
```
nit: Можно переименовать `data` в `userData` для ясности
```

**5. Похвала**
```
👍 Отличное решение! Очень элегантный код.
```

### Завершение ревью

После проверки всего кода:

1. Нажмите **Review changes**
2. Добавьте общий комментарий
3. Выберите:
   - **Comment** — просто комментарий
   - **Approve** — одобрить (PR готов к merge)
   - **Request changes** — требуются изменения
4. **Submit review**

---

## 💬 Работа с комментариями

### Ответ на комментарии

```bash
# Получите последние изменения
git switch feature-dark-mode
git pull origin feature-dark-mode

# Внесите исправления
# ... редактируйте код ...

# Закоммитьте
git add .
git commit -m "Address review comments: fix memory leak"

# Отправьте
git push origin feature-dark-mode

# Комментарии автоматически обновятся в PR!
```

### Разрешение комментария

На GitHub нажмите **Resolve conversation** когда исправили замечание.

### Обновление PR после изменений в main

```bash
# Вариант 1: Merge (простой)
git switch feature-dark-mode
git merge main
git push origin feature-dark-mode

# Вариант 2: Rebase (чистая история)
git switch feature-dark-mode
git pull origin main --rebase
git push --force-with-lease origin feature-dark-mode
```

---

## ✅ Merge Pull Request

### Стратегии merge

**1. Merge commit (по умолчанию)**

```
feature: D ── E ── F
        ╱          ╲
main:  A ── B ── C ── M (merge commit)
```

Сохраняет всю историю и контекст PR.

**2. Squash and merge**

```
feature: D ── E ── F (3 коммита)
              ↓
main:  A ── B ── C ── S (1 squashed commit)
```

Все коммиты из PR сжимаются в один. Чистая история.

**3. Rebase and merge**

```
feature: D ── E ── F
              ↓
main:  A ── B ── C ── D' ── E' ── F'
```

Коммиты "перемещаются" на вершину main. Линейная история.

### Как выполнить merge

**На GitHub:**

1. Откройте PR
2. Убедитесь, что:
   - ✅ Все проверки пройдены (CI/CD)
   - ✅ Нет конфликтов
   - ✅ Есть Approvals (если требуется)
3. Нажмите **Merge pull request**
4. Выберите стратегию:
   - **Create a merge commit**
   - **Squash and merge**
   - **Rebase and merge**
5. **Confirm merge**
6. Удалите ветку (опционально): **Delete branch**

**Через командную строку:**

```bash
# Переключиться на main
git switch main

# Обновить main
git pull origin main

# Слить PR ветку
git merge feature-dark-mode

# Отправить
git push origin main

# Удалить ветку
git branch -d feature-dark-mode
git push origin --delete feature-dark-mode
```

---

## 👥 Работа в команде

### Типичный workflow команды

```
1. Получить задачу из Issue/Project
   ↓
2. Создать ветку от main
   ↓
3. Разработка
   ↓
4. Коммиты (маленькие, атомарные)
   ↓
5. Push в свою ветку
   ↓
6. Создать Pull Request
   ↓
7. Code Review от коллег
   ↓
8. Исправить замечания
   ↓
9. Approvals получены
   ↓
10. Merge в main
```

### Соглашения в команде

**Именование веток:**
```
feature/user-authentication
bugfix/header-alignment
hotfix/critical-security-issue
refactor/optimize-database-queries
docs/update-api-documentation
```

**Commit messages:**
```
feat: add user login
fix: resolve header alignment issue
docs: update README installation steps
refactor: optimize database queries
test: add unit tests for auth module
```

**PR titles:**
```
[Feature] Add user authentication
[Bugfix] Fix header alignment on mobile
[Hotfix] Patch critical security vulnerability
```

---

## 🔒 Защита веток (Branch Protection)

**Branch Protection** — правила, которые применяются к ветке (обычно main).

### Настройка защиты

**На GitHub:**

1. Settings → Branches
2. Add rule
3. Branch name pattern: `main`
4. Включите правила:
   - ✅ **Require a pull request before merging**
     - Require approvals: 1-6
   - ✅ **Require status checks to pass**
     - CI/CD должны пройти
   - ✅ **Require branches to be up to date**
     - Ветка должна быть обновлена перед merge
   - ✅ **Require conversation resolution**
     - Все комментарии должны быть разрешены
   - ✅ **Do not allow bypassing the above settings**
     - Даже администраторы не могут обойти
5. Save changes

### Типичные правила для main

```
✅ Нельзя пушить напрямую в main
✅ Только через Pull Request
✅ Минимум 1-2 approvals
✅ Все тесты должны пройти
✅ Ветка должна быть обновлена
✅ Все комментарии разрешены
```

---

## 🌊 GitHub Flow

**GitHub Flow** — простой workflow для команд.

### Принципы

1. `main` всегда деплоибельна (рабочая)
2. Создавайте ветки от `main` для каждой фичи
3. Регулярно коммитьте в свою ветку
4. Открывайте PR рано (можно как Draft)
5. После ревью и тестов — мержите
6. Сразу деплойте после merge

### Схема

```
main (production):  A ─────────── M ────────── N
                     ╲           ╱            ╱
feature-1:            B ── C ── D            ╱
                                 ╲          ╱
feature-2:                        E ── F ── G

Каждая фича:
1. Branch от main
2. Разработка
3. PR
4. Review
5. Merge
6. Deploy
```

### Пример GitHub Flow

```bash
# 1. Обновить main
git switch main
git pull origin main

# 2. Новая фича
git switch -c feature-user-profile

# 3. Разработка (несколько коммитов)
# ... работа ...
git commit -m "Add profile component"
git commit -m "Add profile styles"
git commit -m "Add profile tests"

# 4. Push
git push -u origin feature-user-profile

# 5. Create Pull Request on GitHub

# 6. После merge и deploy
git switch main
git pull origin main
git branch -d feature-user-profile
```

---

## 🎯 Draft Pull Requests

**Draft PR** — черновик PR, который еще не готов к ревью.

### Когда использовать

- 🔨 Работа еще не завершена
- 💬 Хотите получить ранний фидбек
- 🚧 Показать прогресс команде
- ❓ Обсудить подход до завершения

### Создание

1. При создании PR выберите **Create draft pull request**
2. Работайте над кодом
3. Когда готово: **Ready for review**

---

## 🔧 Практические примеры

### Пример 1: Создание фичи в команде

```bash
# Dev 1: Feature A
git switch -c feature-shopping-cart
# ... work ...
git push -u origin feature-shopping-cart
# Create PR → Review → Merge

# Dev 2: Feature B (параллельно)
git switch -c feature-payment
# ... work ...
git push -u origin feature-payment
# Create PR → Review → Merge

# Dev 3: Bugfix (срочный)
git switch main
git pull
git switch -c hotfix-security
# ... fix ...
git push -u origin hotfix-security
# Create PR → Fast review → Merge → Deploy
```

### Пример 2: Конфликты при merge PR

```bash
# Ваш PR имеет конфликты с main

# Обновите вашу ветку
git switch feature-dark-mode
git pull origin main

# Разрешите конфликты
# ... edit files ...
git add .
git commit -m "Resolve merge conflicts with main"

# Push
git push origin feature-dark-mode

# PR автоматически обновится
```

---

## 📋 Шпаргалка: Pull Requests

```bash
# Создание PR
git switch -c feature-name          # создать ветку
# ... work & commits ...
git push -u origin feature-name     # отправить
# Создать PR на GitHub

# Обновление PR
git switch feature-name
# ... make changes ...
git commit -am "Address review comments"
git push origin feature-name

# Синхронизация с main
git switch feature-name
git merge main                      # или
git pull origin main --rebase

# Получение чужого PR для тестирования
git fetch origin pull/123/head:pr-123
git switch pr-123

# После merge
git switch main
git pull origin main
git branch -d feature-name
```

---

## ❓ Частые вопросы

**Q: Сколько approvals нужно?**
A: Зависит от команды. Обычно 1-2 для маленьких команд, 2+ для больших.

**Q: Можно ли мержить свой PR самому?**
A: Технически да, но в командах обычно запрещено правилами.

**Q: Что делать с PR, который долго не мержится?**
A: Регулярно синхронизируйте с main, чтобы избежать больших конфликтов.

**Q: Draft PR vs обычный PR?**
A: Draft = "Еще работаю, но хочу показать". Обычный = "Готово к ревью".

**Q: Merge commit vs Squash vs Rebase?**
A:
- Merge commit: сохраняет всю историю
- Squash: чистая история, но теряется детализация
- Rebase: линейная история

---

## 🔜 Что дальше?

Вы освоили совместную работу через Pull Requests! Теперь вы знаете:
- ✅ Как создавать и описывать PR
- ✅ Как делать Code Review
- ✅ Как работать с комментариями
- ✅ Разные стратегии merge
- ✅ GitHub Flow

Следующий шаг — продвинутые техники Git!

**Следующий урок:** [Продвинутые операции Git](07-advanced-git.md)

---

[← Предыдущий урок: Основы GitHub](05-github-basics.md) | [Назад к оглавлению](../README.md) | [Следующий урок: Продвинутый Git →](07-advanced-git.md)
