# DarkTunnel Demo (Android)

Демонстрационное Android-приложение с тёмным интерфейсом. Это НЕ настоящий VPN: оно не создаёт VPN-туннель, не меняет IP и не шифрует интернет-трафик.

## Сборка APK через GitHub Actions

1. Загрузите содержимое архива в корень репозитория (не сам ZIP).
2. Откройте вкладку **Actions** в GitHub.
3. Выберите **Build DarkTunnel APK** и нажмите **Run workflow**.
4. После успешной сборки откройте запуск workflow и скачайте artifact **DarkTunnel-Demo-APK**.
5. Распакуйте скачанный artifact ZIP. Внутри будет `app-debug.apk`.

## Локальная сборка
Нужны JDK 17 и Gradle 8.9:
`gradle assembleDebug`

