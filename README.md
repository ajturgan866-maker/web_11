# Видеособеседование 1 на 1 (WebRTC)

Простое веб-приложение для видеозвонков 1 на 1 на базе WebRTC и WebSocket signaling-сервера `wss://inai-col3.fishrungames.com/signaling/`.

## Ссылки

- Веб-версия (GitHub Pages): https://ajturgan866-maker.github.io/web_11/
- Скачать установщик для Windows: https://github.com/ajturgan866-maker/web_11/releases/latest/download/Belekova.A.Video.Interview-1.0.1-Setup.exe
- Все версии: https://github.com/ajturgan866-maker/web_11/releases

## Запуск

```bash
cd band-hw11-website
npm install
npm run dev
```

Проверка сборки и линтера:

```bash
npm run build
npm run lint
```

## Electron для Windows

Установка зависимостей и запуск веб-версии:

```bash
cd band-hw11-website
npm install
npm run dev
```

Сборка установщика Windows (NSIS, x64):

```bash
cd band-hw11-website
npm run build:electron
```

Установщик `Belekova A Video Interview-1.0.1-Setup.exe` появится в `dist-electron/`.
Автор приложения: Belekova Aiturgan.
