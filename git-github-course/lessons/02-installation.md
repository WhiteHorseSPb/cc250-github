# Урок 2: Установка и настройка Git

## 📌 Что вы узнаете в этом уроке

- Как установить Git на Windows, macOS и Linux
- Как проверить версию Git
- Как настроить Git для первого использования
- Как настроить SSH-ключи для GitHub
- Основные параметры конфигурации

---

## 💻 Установка Git

### Windows

#### Вариант 1: Git for Windows (рекомендуется)

1. Перейдите на [https://git-scm.com/download/win](https://git-scm.com/download/win)
2. Скачайте установщик
3. Запустите установщик

**Рекомендуемые настройки при установке:**
- ✅ Добавить Git Bash
- ✅ Использовать Git из командной строки и сторонних приложений
- ✅ Использовать встроенный OpenSSH
- ✅ Использовать библиотеку OpenSSL
- ✅ Checkout Windows-style, commit Unix-style line endings
- ✅ Использовать MinTTY
- ✅ Default (fast-forward or merge)
- ✅ Git Credential Manager

#### Вариант 2: Через пакетный менеджер

```bash
# Chocolatey
choco install git

# Scoop
scoop install git

# Winget
winget install --id Git.Git -e --source winget
```

### macOS

#### Вариант 1: Homebrew (рекомендуется)

```bash
# Установка Homebrew (если еще не установлен)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Установка Git
brew install git
```

#### Вариант 2: Официальный установщик

1. Перейдите на [https://git-scm.com/download/mac](https://git-scm.com/download/mac)
2. Скачайте и запустите установщик

#### Вариант 3: Xcode Command Line Tools

```bash
xcode-select --install
```

### Linux

#### Ubuntu/Debian

```bash
sudo apt update
sudo apt install git
```

#### Fedora

```bash
sudo dnf install git
```

#### CentOS/RHEL

```bash
sudo yum install git
```

#### Arch Linux

```bash
sudo pacman -S git
```

---

## ✅ Проверка установки

После установки откройте терминал (или Git Bash в Windows) и выполните:

```bash
git --version
```

**Ожидаемый результат:**
```
git version 2.43.0
```

Версия может отличаться — это нормально. Главное, что команда выполнилась без ошибок!

---

## ⚙️ Первоначальная настройка Git

После установки Git нужно настроить. Эти настройки будут использоваться во всех ваших проектах.

### 1. Установка имени и email

Это обязательная настройка! Ваше имя и email будут отображаться в каждом коммите.

```bash
git config --global user.name "Ваше Имя"
git config --global user.email "your.email@example.com"
```

**Пример:**
```bash
git config --global user.name "Иван Иванов"
git config --global user.email "ivan.ivanov@gmail.com"
```

**⚠️ Важно:**
- Используйте **реальное имя** (не никнейм)
- Используйте email, который вы указали на GitHub (если планируете использовать GitHub)
- Эти данные **публичны** и видны всем в истории коммитов

### 2. Проверка настроек

```bash
# Посмотреть конкретную настройку
git config user.name
git config user.email

# Посмотреть все настройки
git config --list

# Посмотреть все настройки с указанием файла
git config --list --show-origin
```

---

## 🔧 Важные настройки Git

### Редактор по умолчанию

Git иногда открывает текстовый редактор (например, для написания сообщений коммитов).

```bash
# VS Code (рекомендуется для начинающих)
git config --global core.editor "code --wait"

# Sublime Text
git config --global core.editor "subl -n -w"

# Nano (простой терминальный редактор)
git config --global core.editor "nano"

# Vim
git config --global core.editor "vim"
```

### Автоматическое преобразование окончаний строк

Разные операционные системы используют разные символы для окончания строк:
- **Windows**: `\r\n` (CRLF)
- **macOS/Linux**: `\n` (LF)

```bash
# Windows
git config --global core.autocrlf true

# macOS/Linux
git config --global core.autocrlf input
```

**Что это означает:**
- `true` — Git автоматически конвертирует LF в CRLF при checkout и обратно при commit
- `input` — Git конвертирует CRLF в LF при commit, но не меняет при checkout

### Цветной вывод

```bash
git config --global color.ui auto
```

Это делает вывод Git цветным и более читаемым!

### Имя ветки по умолчанию

```bash
git config --global init.defaultBranch main
```

Теперь при создании нового репозитория главная ветка будет называться `main` (а не `master`).

---

## 🔑 Настройка SSH-ключей для GitHub

SSH-ключи позволяют безопасно подключаться к GitHub без ввода пароля каждый раз.

### Шаг 1: Проверка существующих SSH-ключей

```bash
ls -al ~/.ssh
```

Если видите файлы `id_rsa` и `id_rsa.pub` (или `id_ed25519` и `id_ed25519.pub`), ключи уже есть.

### Шаг 2: Генерация нового SSH-ключа

```bash
ssh-keygen -t ed25519 -C "your.email@example.com"
```

**Если ваша система не поддерживает ed25519:**
```bash
ssh-keygen -t rsa -b 4096 -C "your.email@example.com"
```

**Процесс генерации:**
```
Generating public/private ed25519 key pair.
Enter file in which to save the key (/home/user/.ssh/id_ed25519):
# Нажмите Enter (использовать путь по умолчанию)

Enter passphrase (empty for no passphrase):
# Введите пароль (или оставьте пустым, но это менее безопасно)

Enter same passphrase again:
# Повторите пароль
```

### Шаг 3: Добавление SSH-ключа в ssh-agent

#### macOS/Linux:

```bash
# Запуск ssh-agent
eval "$(ssh-agent -s)"

# Добавление ключа
ssh-add ~/.ssh/id_ed25519
```

#### Windows (Git Bash):

```bash
# Запуск ssh-agent
eval "$(ssh-agent -s)"

# Добавление ключа
ssh-add ~/.ssh/id_ed25519
```

### Шаг 4: Копирование публичного ключа

```bash
# Linux/macOS
cat ~/.ssh/id_ed25519.pub

# Windows (Git Bash)
cat ~/.ssh/id_ed25519.pub

# Или скопировать в буфер обмена (macOS)
pbcopy < ~/.ssh/id_ed25519.pub

# Windows
clip < ~/.ssh/id_ed25519.pub

# Linux (требуется xclip)
xclip -selection clipboard < ~/.ssh/id_ed25519.pub
```

**Результат будет примерно таким:**
```
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIGQwVz... your.email@example.com
```

### Шаг 5: Добавление SSH-ключа на GitHub

1. Откройте [GitHub](https://github.com)
2. Нажмите на ваш аватар → **Settings**
3. В боковом меню выберите **SSH and GPG keys**
4. Нажмите **New SSH key**
5. Заполните:
   - **Title**: например, "Мой ноутбук"
   - **Key**: вставьте скопированный публичный ключ
6. Нажмите **Add SSH key**

### Шаг 6: Проверка подключения

```bash
ssh -T git@github.com
```

**Ожидаемый результат:**
```
Hi username! You've successfully authenticated, but GitHub does not provide shell access.
```

Если видите это сообщение — всё работает! 🎉

---

## 📋 Уровни конфигурации Git

Git имеет три уровня конфигурации:

### 1. System (система)

```bash
git config --system user.name "Имя"
```

- Применяется ко всем пользователям системы
- Файл: `/etc/gitconfig` (Linux/macOS) или `C:\Program Files\Git\etc\gitconfig` (Windows)
- Требует прав администратора

### 2. Global (глобальный)

```bash
git config --global user.name "Имя"
```

- Применяется ко всем репозиториям текущего пользователя
- Файл: `~/.gitconfig` или `~/.config/git/config`
- **Используется чаще всего**

### 3. Local (локальный)

```bash
git config --local user.name "Имя"
# или просто
git config user.name "Имя"
```

- Применяется только к текущему репозиторию
- Файл: `.git/config` внутри репозитория
- **Переопределяет global настройки**

### Приоритет

```
Local > Global > System
```

---

## 🎨 Полезные алиасы (сокращения)

Алиасы позволяют создавать короткие команды:

```bash
# Красивый лог
git config --global alias.lg "log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit"

# Короткий статус
git config --global alias.st "status -s"

# Последний коммит
git config --global alias.last "log -1 HEAD"

# Отменить последний коммит (оставив изменения)
git config --global alias.undo "reset HEAD~1 --mixed"

# Список алиасов
git config --global alias.aliases "config --get-regexp alias"
```

**Использование:**
```bash
git lg      # вместо длинной команды log
git st      # вместо status -s
git last    # вместо log -1 HEAD
```

---

## 🔍 Просмотр конфигурации

### Просмотр всех настроек

```bash
git config --list
```

### Просмотр конкретной настройки

```bash
git config user.name
git config user.email
git config core.editor
```

### Просмотр с указанием источника

```bash
git config --list --show-origin
```

**Результат:**
```
file:/home/user/.gitconfig  user.name=Иван Иванов
file:/home/user/.gitconfig  user.email=ivan@example.com
file:.git/config           core.repositoryformatversion=0
```

---

## 🛠️ Редактирование конфигурации

### Через командную строку

```bash
# Установить значение
git config --global user.name "Новое Имя"

# Удалить настройку
git config --global --unset user.name

# Удалить секцию
git config --global --remove-section alias
```

### Через редактор

```bash
# Открыть global конфиг в редакторе
git config --global --edit

# Открыть local конфиг
git config --edit
```

---

## 📝 Рекомендуемая минимальная конфигурация

Скопируйте и выполните эти команды (заменив данные на свои):

```bash
# Обязательно
git config --global user.name "Ваше Имя"
git config --global user.email "your.email@example.com"

# Рекомендуется
git config --global init.defaultBranch main
git config --global core.editor "code --wait"
git config --global color.ui auto

# Для Windows
git config --global core.autocrlf true

# Для macOS/Linux
git config --global core.autocrlf input

# Полезные алиасы
git config --global alias.st "status -s"
git config --global alias.co "checkout"
git config --global alias.br "branch"
git config --global alias.cm "commit -m"
git config --global alias.lg "log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit"
```

---

## ❓ Частые вопросы

### Q: Нужно ли настраивать Git для каждого проекта?

**A:** Нет! Настройки `--global` применяются ко всем вашим проектам. Настройки для конкретного проекта нужны редко.

### Q: Что делать, если указал неправильный email?

**A:** Просто выполните команду еще раз с правильным email:
```bash
git config --global user.email "correct.email@example.com"
```

### Q: Можно ли использовать разные email для разных проектов?

**A:** Да! Перейдите в директорию проекта и выполните:
```bash
git config user.email "work.email@company.com"
```
(без `--global`)

### Q: Обязательно ли настраивать SSH?

**A:** Нет, можно использовать HTTPS. Но SSH удобнее, так как не требует ввода пароля каждый раз.

### Q: Где хранятся настройки?

**A:**
- Global: `~/.gitconfig`
- Local: `.git/config` в каждом репозитории

---

## 🎯 Проверьте себя

Выполните эти команды и убедитесь, что всё настроено:

```bash
# 1. Проверка версии
git --version

# 2. Проверка имени
git config user.name

# 3. Проверка email
git config user.email

# 4. Проверка всех настроек
git config --list

# 5. Проверка SSH (если настраивали)
ssh -T git@github.com
```

Если все команды выполнились успешно — вы готовы к работе с Git! ✅

---

## 🔜 Что дальше?

Теперь Git установлен и настроен! Пора создать свой первый репозиторий и начать работать с основными командами.

**Следующий урок:** [Базовые команды Git](03-basic-commands.md)

---

## 📚 Дополнительные материалы

- [Официальная документация по настройке Git](https://git-scm.com/book/ru/v2/%D0%92%D0%B2%D0%B5%D0%B4%D0%B5%D0%BD%D0%B8%D0%B5-%D0%9F%D0%B5%D1%80%D0%B2%D0%BE%D0%BD%D0%B0%D1%87%D0%B0%D0%BB%D1%8C%D0%BD%D0%B0%D1%8F-%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-Git)
- [GitHub: Connecting to GitHub with SSH](https://docs.github.com/en/authentication/connecting-to-github-with-ssh)
- [Список полезных алиасов для Git](https://github.com/GitAlias/gitalias)

---

[← Предыдущий урок: Введение в Git](01-introduction.md) | [Назад к оглавлению](../README.md) | [Следующий урок: Базовые команды →](03-basic-commands.md)
