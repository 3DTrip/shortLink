<div align="center">

# ⚡ ShortLink_

**Сервис сокращения ссылок в стиле тёмного кибер-брутализма.**
Короткие читаемые адреса, QR-коды, личный кабинет и аналитика переходов.

![Python](https://img.shields.io/badge/Python-3.9+-c6ff00?style=for-the-badge&logo=python&logoColor=black&labelColor=0b0b10)
![Flask](https://img.shields.io/badge/Flask-3.x-00f0ff?style=for-the-badge&logo=flask&logoColor=black&labelColor=0b0b10)
![SQLite](https://img.shields.io/badge/SQLite-database-ff2bd6?style=for-the-badge&logo=sqlite&logoColor=black&labelColor=0b0b10)
![Tailwind](https://img.shields.io/badge/Tailwind-CSS-ffe600?style=for-the-badge&logo=tailwindcss&logoColor=black&labelColor=0b0b10)
![License](https://img.shields.io/badge/license-MIT-f4f4f0?style=for-the-badge&labelColor=0b0b10)

<img src="docs/index.png" alt="Главная страница ShortLink" width="780">

</div>

---

## ✨ Возможности

| | |
|---|---|
| 🔗 **Красивые адреса** | Читаемые коды вида `sidare` или `mokuba` - их легко продиктовать и запомнить |
| 🎯 **Свой адрес** | Собственное окончание: `/my-portfolio`, `/promo-2026` |
| 📱 **QR-коды** | Для каждой ссылки, с возможностью скачать PNG |
| 👤 **Личный кабинет** | Регистрация и вход, все ссылки и статистика хранятся в аккаунте |
| 📊 **Аналитика** | График по дням (14 дней), устройства, источники переходов, последний клик |
| 🤖 **Честные цифры** | Боты и предпросмотр ссылок в мессенджерах в статистику не попадают |
| 🧠 **Умный ввод** | Ссылку можно вставить без `https://`, поддерживаются кириллические домены |
| 🎨 **Neo-brutalism UI** | Тёмная тема, неон, жёсткие тени, анимированные счётчики и бегущая строка |

## 📸 Скриншоты

<table>
  <tr>
    <td width="50%"><b>Личный кабинет</b><br><img src="docs/dashboard.png" alt="Личный кабинет"></td>
    <td width="50%"><b>Статистика ссылки</b><br><img src="docs/stats.png" alt="Статистика ссылки"></td>
  </tr>
</table>

## 🚀 Быстрый старт

```bash
# 1. Клонируйте репозиторий
git clone https://github.com/<ваш-логин>/shortlink.git
cd shortlink

# 2. (рекомендуется) создайте виртуальное окружение
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 3. Установите зависимости и запустите
pip install -r requirements.txt
python app.py
```

Откройте **http://localhost:5000** - база данных и секретный ключ создадутся автоматически.

> **Обновляетесь со старой версии?** Просто положите свой `shortener.db` рядом с `app.py`.
> Миграция выполнится сама: старые ссылки и счётчики сохранятся (у них не будет владельца).

## 🗂 Структура проекта

```
shortlink/
├── app.py              # Flask-приложение: маршруты, API, работа с БД
├── requirements.txt    # Зависимости
├── templates/
│   ├── base.html       # Общий каркас: шапка, стили, QR-окно, JS-утилиты
│   ├── index.html      # Главная: форма, счётчики, FAQ
│   ├── login.html      # Вход
│   ├── register.html   # Регистрация
│   ├── dashboard.html  # Личный кабинет
│   ├── stats.html      # Статистика одной ссылки
│   └── error.html      # Страница ошибки
└── docs/               # Скриншоты для README
```

## 🔌 API

Все запросы с изменением данных требуют заголовок `X-CSRF-Token` (токен выдаётся на каждой странице в переменной `CSRF`).

### `POST /api/shorten`

```json
{ "url": "example.com/very/long/path", "alias": "my-link" }
```

`alias` - необязательное поле (3–32 символа: латиница, цифры, `-`, `_`).

**Ответ `200`:**

```json
{
  "short_url": "http://localhost:5000/my-link",
  "short_code": "my-link",
  "original_url": "https://example.com/very/long/path",
  "stats_url": "/stats/my-link",
  "saved": true
}
```

`saved` показывает, привязана ли ссылка к аккаунту (`false` - ссылку создал гость).

### `DELETE /api/links/<code>`

Удаляет ссылку и всю её статистику. Доступно только владельцу.

### Остальные маршруты

| Маршрут | Описание |
|---|---|
| `GET /` | Главная |
| `GET /<code>` | Переход по короткой ссылке (`302`) и запись клика |
| `GET /stats/<code>` | Публичная страница статистики ссылки |
| `GET /dashboard` | Личный кабинет (нужен вход) |
| `GET, POST /register` · `/login` | Регистрация и вход |
| `POST /logout` | Выход |

## ⚙️ Настройка

| Переменная окружения | Описание |
|---|---|
| `SECRET_KEY` | Ключ для подписи сессий. Если не задан, генерируется и сохраняется в файл `.secret_key` |

## 🔐 Безопасность

- Пароли хранятся в виде хешей (`werkzeug.security`)
- CSRF-защита для всех изменяющих запросов
- Cookie сессии с флагами `HttpOnly` и `SameSite=Lax`
- Короткие ссылки разрешены только на `http://` и `https://` (схемы вроде `javascript:` отклоняются)
- Нельзя сократить ссылку на сам сервис, чтобы не создавать петли
- Зарезервированные адреса (`login`, `api`, `stats` и т. д.) занять нельзя
- Ссылки удаляются только их владельцем

## 🌐 Развёртывание

Для продакшена не используйте `debug=True` и встроенный сервер Flask:

```bash
pip install gunicorn
SECRET_KEY="длинная-случайная-строка" gunicorn -w 4 -b 0.0.0.0:8000 app:app
```

Поставьте перед приложением nginx или Caddy с HTTPS. Не забудьте делать резервные копии `shortener.db`.

> Для интерфейса используются Tailwind CSS (CDN), Google Fonts и библиотека
> [qrcodejs](https://github.com/davidshimjs/qrcodejs) с cdnjs - для их загрузки нужен доступ в интернет.

## 🛣 Планы

- [ ] Срок жизни ссылки
- [ ] Пароль на ссылку
- [ ] Редактирование ссылки
- [ ] Вход через Google / GitHub
- [ ] Экспорт статистики в CSV
- [ ] Ограничение частоты запросов (rate limit)

## 🤝 Участие в разработке

Pull request'ы и идеи приветствуются: форкните репозиторий, создайте ветку (`git checkout -b feature/idea`), сделайте коммит и откройте PR.

## 📄 Лицензия

Распространяется по лицензии [MIT](LICENSE).

---

<div align="center">
<sub>Сделано с ⚡ и неоном</sub>
</div>
