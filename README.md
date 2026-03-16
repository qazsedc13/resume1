# Николай Ковалёв - Резюме

![License](https://img.shields.io/github/license/qazsedc13/resume1)
![HTML5](https://img.shields.io/badge/HTML5-5-orange)
![CSS3](https://img.shields.io/badge/CSS3-3-blue)

Персональный сайт-резюме Николая Ковалёва — **Data Engineer**. Профессиональный онлайн-профиль с информацией об опыте работы, навыках, технологическом стеке и контактах.

---

## 💼 Должность

**Data Engineer** | Желаемая зарплата: 250 000 ₽

Опыт работы в Сбербанке: 8+ лет (2017 — настоящее время)

---

## 🎨 Дизайн-концепции

Проект содержит несколько вариантов дизайна в разных ветках:

| Ветка | Дизайн | Описание |
|--------|---------|----------|
| `develop` | Maximalist Chaos | Яркий неоновый стиль с анимациями |
| `brutal-minimal` | Brutally Minimal | Чистый минимализм, бело-чёрный |
| `geometric` | Geometric | Геометрические формы, синие акценты |
| `industrial` | Industrial | Тёмный индустриальный стиль |
| `data-pipeline` | Data Pipeline Dashboard | Интерфейс как в Grafana/Datadog |
| `airflow-ui` | Airflow UI | DAG-подобный интерфейс Apache Airflow |

Для просмотра определённого варианта:
```bash
git checkout <branch-name>
```

---

## 🚀 Запуск

```bash
# Запуск локального сервера
python -m http.server 8000

# Открыть в браузере
# http://localhost:8000
```

---

## 📁 Структура

```
resume1/
├── index.html           # Основная страница (текущая ветка)
├── style.css           # Стили
├── headshot.jpg        # Фото профиля
├── job.png             # Favicon
├── README.md           # Документация
├── AGENTS.md          # Инструкции для AI-агентов
└── tester/            # Старый тестовый шаблон
```

---

## 🛠 Технологии

- **HTML5** + **CSS3** (без фреймворков)
- **Шрифты**: JetBrains Mono, Inter, IBM Plex Mono
- **Тёмная тема** для большинства вариантов

---

## 📋 Контакты

- Email: 1nikolaykovalev@gmail.com
- Телефон: +7 (999) 451-91-74
- VK: vk.com/kovalevnikolay

### 1. Клонирование репозитория
```bash
git clone git@github.com:qazsedc13/resume1.git
cd resume1
```

### 2. Открытие сайта
Откройте `index.html` в браузере:
```bash
# Windows
start index.html

# macOS
open index.html

# Linux
xdg-open index.html
```

### 3. Просмотр тестового шаблона
Для знакомства с альтернативной версией откройте:
```bash
# Windows
start tester\index.html

# macOS/Linux
open tester/index.html
```

---

## 💡 Работа с проектом

### Просмотр резюме

Сайт содержит следующие разделы:
- **Шапка**: Фотография, имя, должность, контактная информация
- **Персональная информация**: Личные качества и интересы
- **Опыт работы**: Места работы с датамми и обязанностями
- **Образование**: Учебные заведения и квалификация
- **Навыки**: Профессиональные компетенции
- **Контакты**: Ссылки на социальные сети

### Редактирование контента

Для обновления информации измените `index.html`:
```html
<div id="name">
    <h1>Ваше Имя</h1>
    <h2>Ваша Должность</h2>
</div>

<div id="contactDetails">
    <ul>
        <li>e: <a href="mailto:your@email.com">your@email.com</a></li>
        <li>m: +7XXX-XXX-XX-XX</li>
    </ul>
</div>
```

### Настройка стилей

Отредактируйте `style.css` для изменения дизайна:
```css
a {	
    color: #498887;  /* Основной цвет ссылок */
}

a:hover {	
    color: #B13EDC;  /* Цвет при наведении */
}
```

### Социальные иконки

Добавьте или измените ссылки на социальные сети:
```html
<a href="https://linkedin.com/in/yourprofile">
    <i class="fa fa-linkedin fa-lg fa-fw"></i>
</a>
```

---

## 📁 Структура проекта

| Файл / Директория | Описание |
| :--- | :--- |
| `index.html` | Основная страница резюме |
| `style.css` | Таблица стилей для основного резюме |
| `headshot.jpg` | Фотография профиля |
| `job.png` | Favicon сайта |
| `tester/` | Экспериментальный шаблон сайта |
| `tester/index.html` | Главная страница тестового шаблона |
| `tester/assets/` | Ресурсы шаблона (CSS, JS, шрифты) |
| `tester/assets/css/` | Стили тестового шаблона |
| `tester/assets/js/` | JavaScript файлы |
| `tester/assets/sass/` | SASS исходники |
| `tester/assets/fonts/` | Веб-шрифты |
| `tester/images/` | Изображения для портфолио |
| `tester/elements.html` | Страница элементов шаблона |
| `tester/generic.html` | Пример внутренней страницы |

---

## 🔧 Управление проектом

**Предпросмотр в браузере:**
```bash
# Запуск локального сервера (опционально)
python -m http.server 8000
# Откройте http://localhost:8000/
```

**Валидация HTML:**
Проверьте корректность разметки через [W3C Validator](https://validator.w3.org/):
```bash
# Перетащите index.html на https://validator.w3.org/
```

**Сборка тестового шаблона:**
Если требуется скомпилировать SASS:
```bash
cd tester/assets
sass sass/style.scss css/style.css
```

---

## ⚠️ Устранение неполадок

**Шрифты не загружаются:**
Проверьте подключение к интернету. Google Fonts требует сетевого доступа:
```html
<link href='https://fonts.googleapis.com/css?family=Rokkitt' rel='stylesheet'>
```

**Иконки не отображаются:**
Убедитесь, что Font Awesome CDN доступен:
```html
<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/font-awesome/4.5.0/css/font-awesome.min.css">
```

**Изображения не загружаются:**
Проверьте пути к файлам:
- `headshot.jpg` должен быть в корне проекта
- `job.png` должен быть в корне проекта

**Вёрстка "едет" на мобильных:**
Добавьте viewport meta tag (уже присутствует):
```html
<meta name="viewport" content="width=device-width"/>
```

**Устаревший браузер:**
Для IE9 и ниже подключите html5shiv:
```html
<!--[if lt IE 9]>
<script src="//html5shiv.googlecode.com/svn/trunk/html5.js"></script>
<![endif]-->
```

---

## 📄 Лицензия

Проект распространяется под лицензией **MIT**.

---

## 📬 Контакты

- **Автор**: [qazsedc13](https://github.com/qazsedc13)
- **Репозиторий**: [resume1](https://github.com/qazsedc13/resume1)
- **Персона**: Ковалёв Николай Иванович
- **Email**: 1nikolaykovalev@gmail.com
- **Сайт**: [qazsedc13.ru](http://qazsedc13.ru/)

---

## 📚 Дополнительные ресурсы

- [Google Fonts](https://fonts.google.com/)
- [Font Awesome 4.7 Icons](https://fontawesome.com/v4.7.0/icons/)
- [HTML5 Boilerplate](https://html5boilerplate.com/)
- [W3C HTML Validator](https://validator.w3.org/)
