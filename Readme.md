# ✅ TaskFlow — приложение для управления задачами

<div align="center">
  <p>Современный To-Do List на чистом JavaScript: фильтрация, сортировка, массовые действия и тёмная тема</p>

  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" />
  <img alt="Vite" src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" />
  <img alt="SCSS" src="https://img.shields.io/badge/SCSS-CC6699?style=for-the-badge&logo=sass&logoColor=white" />
  <img alt="Biome" src="https://img.shields.io/badge/Biome-60A5FA?style=for-the-badge&logo=biome&logoColor=white" />

  <p><strong>⚡ Vite · 🎨 SCSS · 🧩 ES-модули · 🌓 Тёмная тема</strong></p>
</div>

> 🚀 Выполнено в рамках курса **«JavaScript»**  
> ✨ Профессия «Веб-разработчик на PHP 3.0» от Skillbox

**TaskFlow** — менеджер задач на Vanilla JS с модульной архитектурой, фильтрацией, сортировкой и адаптивным дизайном.

🔗 **[Открыть демо](https://sanya481.github.io/TaskFlow/)**

---

## 📸 Скриншоты

### Основная работа (светлая тема)

![Список задач](./public/assets/images/screenshot-main-light.webp)

### Фильтрация — выполненные (тёмная тема)

![Выполненные задачи](./public/assets/images/screenshot-completed-light.webp)

### Пустое состояние

![Пусто](./public/assets/images/screenshot-empty-dark.webp)

---

## 💡 О проекте

Приложение позволяет вести список задач, отмечать выполненные, фильтровать по статусу, сортировать по дате и алфавиту, массово менять статус и удалять задачи, а также переключать светлую/тёмную тему.

### 🎯 Ключевые возможности

- 📝 **CRUD задач** — добавление, удаление, отметка выполнения
- 🔍 **Фильтрация** — все / активные / выполненные
- 🔄 **Сортировка** — по дате создания и по алфавиту (в обе стороны)
- 🗑️ **Массовые действия** — отметить все / снять все
- 🌓 **Тёмная и светлая темы** с сохранением выбора
- 📊 **Статистика** — всего задач и выполнено
- ♿ **Доступность** — ARIA-атрибуты, aria-pressed, aria-live, скрытые подписи
- 💾 **LocalStorage** — состояние сохраняется между перезагрузками

---

## 🛠️ Технологии

- **JavaScript ES2022** — ES-модули, делегирование событий, работа с DOM
- **Vite** — dev-сервер с HMR и production-сборка
- **SCSS** — модульная архитектура (`@use` / `@forward`), CSS-переменные для тем, миксины
- **Biome** — линтер и форматтер (вместо ESLint + Prettier)
- **LocalStorage** — персистентность задач и темы
- **Локальные шрифты Inter** (`@font-face`, `.woff2`) — без внешних CDN

---

## 📁 Структура проекта

```text
TaskFlow/
├── public/
│   ├── favicon/                # Фавиконки и webmanifest
│   └── assets/images/          # Скриншоты для README
├── src/
│   ├── assets/fonts/           # Шрифты Inter (.woff2)
│   ├── js/
│   │   ├── modules/
│   │   │   ├── bulk-actions.js # Массовые действия
│   │   │   ├── filters.js      # Фильтрация
│   │   │   ├── render.js       # Отрисовка UI
│   │   │   ├── sort.js         # Сортировка
│   │   │   ├── state.js        # Состояние + localStorage
│   │   │   ├── statistics.js   # Статистика
│   │   │   └── theme-toggle.js # Переключение темы
│   │   ├── utils/
│   │   │   └── utils.js        # Вспомогательные функции
│   │   └── index.js            # Точка входа
│   └── scss/
│       ├── base/               # reset, fonts, global
│       ├── block/              # header, footer
│       ├── components/         # task-item, task-input, filters, sort, bulk-actions, theme-toggle
│       ├── layout/             # app, controls, task-list
│       ├── utils/              # variables, mixins, helpers, animations
│       └── main.scss
├── index.html
├── biome.json
├── jsconfig.json
├── vite.config.js
├── package.json
└── README.md
```

---

## 🚀 Запуск локально

Требуется Node.js 18+ и pnpm (или npm).

```bash
# 1. Клонировать репозиторий
git clone https://github.com/Sanya481/TaskFlow.git
cd TaskFlow

# 2. Установить зависимости
pnpm install

# 3. Запустить dev-сервер
pnpm dev
# Приложение: http://localhost:5173

# 4. Сборка и предпросмотр
pnpm build
pnpm preview
```

### Скрипты

| Команда        | Действие                       |
| :------------- | :----------------------------- |
| `pnpm dev`     | Dev-сервер Vite с HMR          |
| `pnpm build`   | Production-сборка в `dist/`    |
| `pnpm preview` | Локальный просмотр сборки      |
| `pnpm lint`    | Проверка Biome (линтер)        |
| `pnpm format`  | Форматирование Biome           |
| `pnpm check`   | Линт + формат + импорты        |
| `pnpm deploy`  | Деплой `dist/` на GitHub Pages |

---

## 🗺️ Идеи для развития

- [ ] Категории и теги задач
- [ ] Дедлайны и визуализация срочности
- [ ] Поиск по тексту с подсветкой совпадений
- [ ] Drag-and-drop сортировка
- [ ] Экспорт / импорт JSON
- [ ] Unit-тесты (Vitest)
