# AutoStep для Android

Проект упаковывает существующую веб-версию AutoStep в Android-приложение с помощью Capacitor.

## Как получить APK через GitHub

1. Открой вкладку **Actions** в репозитории.
2. Выбери workflow **Build AutoStep Android APK**.
3. Нажми **Run workflow**.
4. Дождись успешного завершения сборки.
5. Открой завершённый запуск и скачай artifact **AutoStep-Android-APK**.
6. Внутри архива будет файл `app-debug.apk`.

## Локальная сборка

Нужны Node.js 24+, Android Studio и Android SDK.

```bash
npm install
npx cap add android
npx cap sync android
npx cap open android
```

В Android Studio выбери сборку APK через **Build → Build Bundle(s) / APK(s) → Build APK(s)**.

## Обновление веб-версии

Главный исходник находится в корне репозитория: `index.html`.
После изменения скопируй его в `www/index.html`, затем запусти:

```bash
npx cap sync android
```

Workflow GitHub Actions автоматически использует `www/index.html` для APK.
