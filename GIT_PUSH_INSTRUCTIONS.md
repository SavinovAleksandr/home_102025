# 📤 Инструкция: Как загрузить файлы на GitHub

## ✅ ЧТО УЖЕ ГОТОВО

Все файлы подготовлены и закоммичены локально!

---

## 🚀 ВАРИАНТ 1: Через веб-интерфейс (САМЫЙ ПРОСТОЙ)

### Шаги:

1. Откройте https://github.com/SavinovAleksandr/home_102025

2. На странице репозитория нажмите **"Add file"** → **"Upload files"**

3. Перетащите ВСЕ файлы из вашей папки:
   - `index.html`
   - `.gitignore`
   - `README.md`
   - `QUICK_START.md`
   - `SETUP_GUIDE.md`
   - `COMPARISON.md`
   - `PROJECT_SUMMARY.md`
   - `START_HERE.md`
   - Папку `images/` с файлом `.gitkeep`

4. Внизу страницы:
   - Оставьте "Commit changes"
   - Добавьте комментарий: "Initial commit: сайт с QR-кодами"
   - Нажмите **"Commit changes"**

5. Перейдите в **Settings** → **Pages** → выберите `main` → **Save**

**ГОТОВО!** ✅ Сайт доступен через 1-2 минуты!

---

## 💻 ВАРИАНТ 2: Через терминал/командную строку

### Шаг 1: Настройте git (если еще не сделали)

```bash
git config --global user.name "Ваше Имя"
git config --global user.email "ваш@email.com"
```

### Шаг 2: Авторизуйтесь на GitHub

**Вариант А: Personal Access Token**

1. Откройте https://github.com/settings/tokens
2. Нажмите "Generate new token (classic)"
3. Дайте ему имя: "home_102025"
4. Выберите срок: "No expiration"
5. Отметьте права: `repo` (все галочки)
6. Нажмите "Generate token"
7. **Скопируйте токен** (покажите только один раз!)

**Вариант Б: GitHub CLI** (проще!)

```bash
# Установите GitHub CLI (если нет)
# На macOS:
brew install gh

# Авторизуйтесь:
gh auth login
# Следуйте инструкциям на экране
```

### Шаг 3: Загрузите файлы

```bash
# В папке с файлами выполните:

# 1. Установите remote (если еще не сделали)
git remote add origin https://github.com/SavinovAleksandr/home_102025.git

# 2. Загрузите файлы
git push -u origin main
```

**Если спросит пароль:**
- **Username**: SavinovAleksandr
- **Password**: Вставьте Personal Access Token (НЕ ваш обычный пароль!)

---

## 🔧 ВАРИАНТ 3: Через GitHub Desktop

### Шаги:

1. Скачайте и установите [GitHub Desktop](https://desktop.github.com/)

2. Откройте приложение

3. **File** → **Clone Repository** → **URL**

4. Вставьте: `https://github.com/SavinovAleksandr/home_102025.git`

5. Выберите папку для клонирования

6. Нажмите **Clone**

7. Теперь добавьте файлы в папку клона

8. В GitHub Desktop увидите изменения

9. Добавьте комментарий: "Initial commit"

10. Нажмите **"Commit to main"** → **"Push origin"**

**ГОТОВО!** ✅

---

## 🎯 ПОСЛЕ ЗАГРУЗКИ ФАЙЛОВ

### Включите GitHub Pages:

1. Откройте https://github.com/SavinovAleksandr/home_102025

2. Нажмите вкладку **Settings**

3. Прокрутите вниз до **"Pages"** (слева в меню)

4. В разделе **"Source"** выберите **"Deploy from a branch"**

5. В ветке выберите **main**

6. Нажмите **Save**

7. Подождите 1-2 минуты

8. Обновите страницу Settings → Pages

9. Увидите адрес:
   ```
   https://savinovaleksandr.github.io/home_102025/
   ```

**Откройте этот адрес - ваш сайт работает!** 🎉

---

## 🔗 АДРЕСА ДЛЯ QR-КОДОВ

После включения GitHub Pages ваш сайт будет доступен по адресу:
```
https://savinovaleksandr.github.io/home_102025/
```

**Создайте 3 QR-кода:**

1. **Фото**: `https://savinovaleksandr.github.io/home_102025/#photos`
2. **Видео**: `https://savinovaleksandr.github.io/home_102025/#video`
3. **Карта**: `https://savinovaleksandr.github.io/home_102025/#map`

---

## ❓ ЕСЛИ ЧТО-ТО НЕ РАБОТАЕТ

### Ошибка: "Authentication failed"
- Используйте Personal Access Token вместо пароля
- Или попробуйте веб-интерфейс

### Ошибка: "Repository not found"
- Убедитесь что репозиторий существует
- Проверьте права доступа

### Ошибка: "Permission denied"
- Создайте SSH ключ
- Или используйте веб-интерфейс

### Сайт не открывается после включения Pages
- Подождите 2-3 минуты
- Очистите кеш браузера
- Проверьте что файл называется `index.html`

---

## 📞 НУЖНА ПОМОЩЬ?

Если что-то не получается:
1. Попробуйте **Вариант 1** (веб-интерфейс) - он самый простой
2. Читайте подробную документацию в `README.md`
3. Проверьте `QUICK_START.md` для пошаговых инструкций

---

**Главное: файлы готовы! Осталось только загрузить их на GitHub одним из способов выше.** 🚀

