# Урок 8: Git Workflows и стратегии ветвления

## 📌 Что вы узнаете в этом уроке

- Что такое Git Workflow
- Git Flow — классический workflow
- GitHub Flow — упрощенный workflow
- GitLab Flow — гибридный подход
- Trunk-Based Development
- Как выбрать workflow для команды
- Release Management
- Версионирование (Semantic Versioning)

---

## 🔄 Что такое Git Workflow?

**Git Workflow** — это соглашение о том, как команда использует Git.

### Зачем нужен workflow?

- 📋 Организация работы команды
- 🔄 Процесс релизов
- 🐛 Управление багфиксами
- 👥 Координация разработчиков
- 📦 Управление версиями

---

## 🌊 Git Flow

**Git Flow** — классический workflow с несколькими типами веток.

### Структура веток

```
main (production)           ─●─────────────●─────────●─────
                           ╱               ╱           ╲
develop (integration)  ───●───●───●───●───●─────●───●───●───
                         ╱         ╲   ╱             ╱
feature branches       ──●───●─────●─●             ╱
                                               ╱
release branches                          ────●───●
                                                 ╲
hotfix branches                                  ●───●
```

### Типы веток

**1. main** — production код
- Всегда стабильная версия
- Каждый коммит = релиз
- Защищена от прямых коммитов

**2. develop** — integration ветка
- Последние изменения для следующего релиза
- Сюда сливаются feature ветки

**3. feature/** — новые фичи
- Создаются из `develop`
- Сливаются обратно в `develop`
- Именование: `feature/user-auth`, `feature/payment`

**4. release/** — подготовка релиза
- Создается из `develop`
- Только багфиксы и мета-изменения
- Сливается в `main` и `develop`

**5. hotfix/** — срочные исправления
- Создается из `main`
- Сливается в `main` и `develop`

### Практический пример Git Flow

```bash
# 1. Инициализация
git checkout -b develop

# 2. Новая фича
git checkout -b feature/user-login develop
# ... работа ...
git commit -am "Add login functionality"

# 3. Завершение фичи
git checkout develop
git merge --no-ff feature/user-login
git branch -d feature/user-login
git push origin develop

# 4. Подготовка релиза
git checkout -b release/1.0.0 develop
# ... финальные правки, обновление версии ...
git commit -am "Bump version to 1.0.0"

# 5. Релиз
git checkout main
git merge --no-ff release/1.0.0
git tag -a v1.0.0 -m "Version 1.0.0"
git push origin main --tags

# Обновить develop
git checkout develop
git merge --no-ff release/1.0.0
git branch -d release/1.0.0

# 6. Hotfix (если нужен)
git checkout -b hotfix/1.0.1 main
# ... исправление ...
git commit -am "Fix critical bug"

git checkout main
git merge --no-ff hotfix/1.0.1
git tag -a v1.0.1 -m "Version 1.0.1"

git checkout develop
git merge --no-ff hotfix/1.0.1
git branch -d hotfix/1.0.1
```

### Когда использовать Git Flow

✅ **Подходит для:**
- Продуктов с запланированными релизами
- Desktop приложений
- Mobile apps (AppStore/Google Play)
- Библиотек с версионированием

❌ **Не подходит для:**
- Continuous Deployment
- Web-приложений с частыми деплоями
- Маленьких команд

---

## 🚀 GitHub Flow

**GitHub Flow** — упрощенный workflow для continuous deployment.

### Структура

```
main (production)  ─●─────────●─────────●─────────●───
                     ╲       ╱         ╱         ╱
feature-1            ●───●───●       ╱         ╱
feature-2                    ╲     ●───●───● ╱
feature-3                     ╲           ╱
                               ●───●───●───●
```

### Принципы

1. **main всегда деплоибельна**
2. **Создавайте ветки от main**
3. **Открывайте Pull Request**
4. **Review и обсуждение**
5. **Deploy для тестирования**
6. **Merge в main**
7. **Deploy в production**

### Практический пример

```bash
# 1. Обновить main
git checkout main
git pull origin main

# 2. Создать ветку
git checkout -b fix-header-bug

# 3. Работа и коммиты
git commit -am "Fix header alignment"
git commit -am "Add tests for header"

# 4. Push
git push -u origin fix-header-bug

# 5. Create Pull Request на GitHub

# 6. Review, тестирование

# 7. Merge PR (на GitHub)

# 8. Deploy в production автоматически

# 9. Локально - обновить main
git checkout main
git pull origin main
git branch -d fix-header-bug
```

### Когда использовать GitHub Flow

✅ **Подходит для:**
- Web-приложения
- SaaS продукты
- Continuous Deployment
- Маленькие и средние команды
- Open Source проекты

❌ **Не подходит для:**
- Продукты с запланированными релизами
- Когда нужно поддерживать несколько версий

---

## 🦊 GitLab Flow

**GitLab Flow** — комбинация Git Flow и GitHub Flow.

### Варианты

**1. Production branch**

```
main (development)  ─●───●───●───●───●───●───
                      ╲       ╲       ╲
production           ─●───────●───────●───
```

- `main` — разработка
- `production` — production
- Cherry-pick или merge в production

**2. Environment branches**

```
main          ─●───●───●───●───●───●───
                ╲       ╲       ╲
staging        ─●───────●───────●───
                 ╲       ╲       ╲
production      ─●───────●───────●───
```

**3. Release branches**

```
main          ─●───●───●───●───●───●───
                ╲       ╲       ╲
2.3-stable     ─●───●───●
2.4-stable              ╲───●───●
2.5-stable                   ╲───●───●
```

### Практический пример

```bash
# 1. Разработка в main
git checkout main
git checkout -b feature/new-dashboard
# ... работа ...
git push origin feature/new-dashboard
# Create MR (Merge Request)
# Merge в main

# 2. Deploy в staging
git checkout staging
git merge main
git push origin staging
# Автоматический deploy в staging окружение

# 3. Тестирование в staging
# QA команда тестирует

# 4. Deploy в production
git checkout production
git merge staging
git push origin production
# Автоматический deploy в production
```

### Когда использовать GitLab Flow

✅ **Подходит для:**
- Несколько окружений (staging, production)
- Поддержка нескольких версий
- Контроль процесса релиза

---

## 🌳 Trunk-Based Development

**Trunk-Based Development** — все коммитят в одну ветку (trunk/main).

### Структура

```
main  ─●───●───●───●───●───●───●───●───●───
       │   │   │   │   │   │   │   │   │
       dev1│dev2│dev1│dev3│dev2│dev1│dev3│
```

### Принципы

1. **Одна главная ветка** (main/trunk)
2. **Короткоживущие feature ветки** (< 1 дня)
3. **Частые коммиты** в main
4. **Feature Flags** для незавершенных фич
5. **Continuous Integration**

### Практический пример

```bash
# 1. Маленькая фича (несколько часов работы)
git checkout -b quick-feature
# ... работа 2-3 часа ...
git commit -am "Add feature"
git push origin quick-feature
# Create PR, fast review, merge

# 2. Большая фича с feature flag
git checkout main
# Добавить код, но скрыть за флагом
cat > feature.js << 'EOF'
if (featureFlags.newDashboard) {
    // Новый код (незавершенный)
} else {
    // Старый код (работает)
}
EOF

git commit -am "Add new dashboard (behind feature flag)"
git push origin main

# 3. Когда фича готова - убрать флаг
git commit -am "Enable new dashboard for all users"
```

### Feature Flags пример

```javascript
// config/features.js
const featureFlags = {
    newDashboard: process.env.ENABLE_NEW_DASHBOARD === 'true',
    darkMode: true,
    aiAssistant: process.env.NODE_ENV === 'development'
};

// Использование
if (featureFlags.newDashboard) {
    return <NewDashboard />;
} else {
    return <OldDashboard />;
}
```

### Когда использовать Trunk-Based

✅ **Подходит для:**
- Mature команды
- Continuous Deployment
- Микросервисы
- Высокая автоматизация тестирования

❌ **Требует:**
- Хорошее покрытие тестами
- Быстрый CI/CD
- Культура качества кода

---

## 📊 Сравнение Workflows

| Характеристика | Git Flow | GitHub Flow | GitLab Flow | Trunk-Based |
|---------------|----------|-------------|-------------|-------------|
| **Сложность** | Высокая | Низкая | Средняя | Средняя |
| **Ветки** | Много | Мало | Средне | Минимум |
| **Релизы** | Запланированные | Continuous | Гибкие | Continuous |
| **Размер команды** | Большие | Любой | Средние-Большие | Средние |
| **Подходит для** | Desktop/Mobile | Web Apps | Enterprise | High-velocity |
| **Обучение** | Долгое | Быстрое | Среднее | Среднее |

---

## 🎯 Выбор Workflow для команды

### Факторы выбора

**1. Тип продукта**
- Web app → GitHub Flow, Trunk-Based
- Mobile app → Git Flow
- Enterprise → GitLab Flow

**2. Размер команды**
- 1-5 человек → GitHub Flow
- 5-20 → GitHub/GitLab Flow
- 20+ → Git Flow, GitLab Flow

**3. Частота релизов**
- Несколько раз в день → Trunk-Based
- Ежедневно/еженедельно → GitHub Flow
- По расписанию → Git Flow

**4. Окружения**
- Production только → GitHub Flow
- Staging + Production → GitLab Flow
- Много окружений → Git Flow/GitLab Flow

---

## 📦 Release Management

### Semantic Versioning (SemVer)

**Формат:** `MAJOR.MINOR.PATCH` (например, 2.4.1)

- **MAJOR** (2) — несовместимые изменения API
- **MINOR** (4) — новая функциональность (обратно совместимая)
- **PATCH** (1) — багфиксы

**Примеры:**
- `1.0.0` → `1.0.1` — исправлен баг
- `1.0.1` → `1.1.0` — добавлена новая фича
- `1.1.0` → `2.0.0` — breaking changes

### Создание релиза

```bash
# 1. Обновить версию в package.json
npm version minor  # 1.0.0 → 1.1.0

# 2. Создать тег
git tag -a v1.1.0 -m "Release version 1.1.0

New features:
- User authentication
- Dark mode
- Export to PDF

Bug fixes:
- Fixed header alignment
- Resolved memory leak
"

# 3. Push с тегами
git push origin main --tags

# 4. Создать Release на GitHub
# Откройте GitHub → Releases → Draft a new release
# Выберите тег v1.1.0
# Добавьте описание
# Прикрепите бинарные файлы (если нужно)
```

### CHANGELOG.md

```markdown
# Changelog

All notable changes to this project will be documented in this file.

## [1.1.0] - 2024-01-15

### Added
- User authentication with JWT
- Dark mode support
- Export to PDF functionality

### Changed
- Improved performance of dashboard
- Updated dependencies

### Fixed
- Header alignment on mobile devices
- Memory leak in user list component

### Deprecated
- Old API endpoints (will be removed in 2.0.0)

## [1.0.1] - 2024-01-10

### Fixed
- Critical security vulnerability in login

## [1.0.0] - 2024-01-01

### Added
- Initial release
- Basic CRUD operations
- User management
```

---

## 🏷️ Работа с тегами

```bash
# Создать легковесный тег
git tag v1.0.0

# Создать аннотированный тег (рекомендуется)
git tag -a v1.0.0 -m "Version 1.0.0"

# Посмотреть теги
git tag
git tag -l "v1.*"

# Посмотреть информацию о теге
git show v1.0.0

# Создать тег для старого коммита
git tag -a v0.9.0 abc123 -m "Version 0.9.0"

# Отправить теги
git push origin v1.0.0        # один тег
git push origin --tags        # все теги

# Удалить тег
git tag -d v1.0.0            # локально
git push origin :refs/tags/v1.0.0  # на сервере
```

---

## 🎯 Практические рекомендации

### Для маленькой команды (1-5 человек)

```
Используйте: GitHub Flow

Структура:
- main (защищена)
- feature/* ветки
- Pull Requests
- Автоматический deploy после merge

Процесс:
1. Задача из backlog
2. Создать ветку
3. Работа
4. PR + review
5. Merge → автодеплой
```

### Для средней команды (5-20 человек)

```
Используйте: GitHub Flow + GitLab Flow

Структура:
- main
- staging (для тестирования)
- production (для продакшена)
- feature/* ветки

Процесс:
1. Разработка в feature
2. PR в main
3. Auto-deploy в staging
4. QA тестирование
5. Manual deploy в production
```

### Для большой команды (20+ человек)

```
Используйте: Git Flow или GitLab Flow

Структура:
- main
- develop
- feature/*
- release/*
- hotfix/*
- Несколько окружений

Процесс:
- Четкий process для всех
- Release manager
- Запланированные релизы
- Строгий review process
```

---

## 📋 Шпаргалка: команды для workflows

```bash
# Git Flow
git checkout develop
git checkout -b feature/new-feature
git checkout develop && git merge --no-ff feature/new-feature
git checkout -b release/1.0.0 develop
git checkout main && git merge --no-ff release/1.0.0
git tag -a v1.0.0

# GitHub Flow
git checkout main && git pull
git checkout -b fix-bug
git push -u origin fix-bug
# Create PR on GitHub
# Merge PR
git checkout main && git pull

# Versioning
npm version patch  # 1.0.0 → 1.0.1
npm version minor  # 1.0.1 → 1.1.0
npm version major  # 1.1.0 → 2.0.0

# Tags
git tag -a v1.0.0 -m "Version 1.0.0"
git push origin --tags
```

---

## 🔜 Что дальше?

Вы освоили Git Workflows! Теперь вы знаете:
- ✅ Разные стратегии ветвления
- ✅ Когда использовать какой workflow
- ✅ Как управлять релизами
- ✅ Semantic Versioning

**Следующий урок:** [Troubleshooting и решение проблем](09-troubleshooting.md)

---

[← Предыдущий урок: Продвинутый Git](07-advanced-git.md) | [Назад к оглавлению](../README.md) | [Следующий урок: Troubleshooting →](09-troubleshooting.md)
