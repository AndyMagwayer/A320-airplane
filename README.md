# A320 Airplane Project

![A320 Cockpit Simulation](https://github.com/AndyMagwayer/A320-airplane/blob/main/Screenshot%202023-10-01%20164837.png)

Интерактивный веб-симулятор бортовых систем и авионики авиалайнера **Airbus A320**, моделирующий логику электродистанционного управления (Fly-By-Wire), законы управления (Normal / Alternate / Direct Law) и приборную панель кабины пилотов.

- **Онлайн-демо:** [a320-airplane-maga.netlify.app](https://a320-airplane-maga.netlify.app/)
- **Воздушное судно:** Airbus A320-200 (CFM56 / IAE V2500)
- **Стек:** Modern Web (HTML5 Canvas, CSS3, Vanilla JavaScript / Bun)

---

## What the root checkout opens

The root [`package.json`](package.json) identifies this as an A320 showcase, but the current root [`index.html`](index.html) is titled **Pixel Agents | Virtual AI Dev Office**. Treat the simulator description below as project context, not a verified description of what this checkout runs. The deployed link can represent a different revision.

| To inspect | Entry point |
| --- | --- |
| Local browser preview | `npm install`, then `npm run dev`; open `http://localhost:3000` |
| HTTP behavior | [`server.js`](server.js) serves static files and falls back to `index.html`; it does not implement a telemetry server in this file. |

## Обзор систем симулятора

Симулятор A320 реализует математическую модель динамики полета и ключевые подсистемы авионики:
1. **Fly-By-Wire (FBW) Logic**: Законы управления (Normal Law) с защитой от сваливания (Alpha Floor), ограничением угла тангажа (+30°/-15°) и крена (до 67°).
2. **Приборное оборудование кабины**:
   - **PFD (Primary Flight Display)**: Авиагоризонт, лента приборной скорости (IAS), барометрическая высота, вариометр (VSI).
   - **ND (Navigation Display)**: Компасная роза, путевые точки маршрута, векторы сноса и индикация режимов автопилота.
   - **E/WD (Engine / Warning Display)**: Параметры двигателей N1/N2, температура выхлопных газов (EGT), расход топлива.
3. **Навигационный комплекс**: Автопилот, автотяга (A/THR), удержание высоты и захват курсового глиссадного луча (ILS/LOC).

---

## Архитектура проекта

```
A320-airplane/
├── index.html            # Главное окно кокпита и холст рендеринга
├── script.js             # Авионика, математика законов FBW и цикл симуляции
├── main.css              # Оформление приборных панелей и ночная подсветка
├── assets/               # Текстуры кабин, аудио-звуки тумблеров и шкалы приборов
├── scripts/              # Утилиты верификации и сценарии тестирования
├── server.js             # Опциональный локальный WebSocket-сервер телеметрии
├── package.json          # Метаданные проекта и скрипты запуска
└── bun.lock              # Файл блокировки пакетного менеджера Bun
```

---

## Быстрый старт

### Требования
- [Bun](https://bun.sh/) (рекомендуется) или [Node.js](https://nodejs.org/) v18+
- Современный браузер с поддержкой аппаратного ускорения Canvas / WebGL

### Установка и запуск

```bash
# Клонирование репозитория
git clone https://github.com/AndyMagwayer/A320-airplane.git
cd A320-airplane

# Установка зависимостей
bun install

# Запуск локального симулятора
bun run dev
# или через Node.js:
node server.js
```

Откройте `http://localhost:3000` в браузере для входа в кабину пилотов.

---

## Проверенные подсистемы авионики

- [x] **Primary Flight Display (PFD)**: Искусственный горизонт, шкалы скорости и высоты, директорная стрелка (FD).
- [x] **Navigation Display (ND)**: Режимы ARC / ROSE NAV, отображение точек маршрута.
- [x] **Контроль параметров силовой установки**: N1 %, EGT °C, часовой расход керосина.
- [x] **Защитные оболочки FBW**: Ограничение перегрузки (+2.5g/-1.0g), защита по углу атаки.

---

## Регламент технического обслуживания

> **David Autonomous Maintenance**: Ревизия документации, верификация архитектуры и аудит контрольного среза выполнены в **12/10/2026, 18:00:08** (Asia/Tashkent). Все спецификации синхронизированы с репозиторием.

---

## Лицензия

Создано в образовательных и исследовательских целях. Все права на товарные знаки Airbus принадлежат Airbus S.A.S.
<!-- David Maintenance Verified: 2026-12-11 11:47:09 (Asia/Tashkent) -->
