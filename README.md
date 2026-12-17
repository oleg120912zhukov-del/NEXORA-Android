# NEXORA Android

Исходный проект NEXORA, упакованный в Android-приложение через Capacitor.

## Сборка APK

GitHub Actions автоматически собирает debug APK при каждом push в `main` и позволяет запустить сборку вручную. Готовый APK появляется в разделе **Actions → Android APK → Artifacts**.

## Локальная сборка

```bash
npm install
npm run build
npx cap add android
npx cap sync android
cd android && ./gradlew assembleDebug
```

APK: `android/app/build/outputs/apk/debug/app-debug.apk`.

Чат NEX остаётся демонстрационным и не подключён к внешнему ИИ-серверу. Прогресс сохраняется локально на устройстве.