ИНСТРУКЦИЯ ПО СБОРКЕ SHADOW: НАСЛЕДИЕ ЛУНЫ

1. Распакуйте этот архив в любую папку на ПК (например, C:\ShadowMoonLegacy).
2. Все ваши иллюстрации уже добавлены в папку app/src/main/res/drawable/ и привязаны к главам.

ВАРИАНТ А: Сборка в облаке через GitHub (без установки программ)
1. Зайдите на github.com и создайте новый репозиторий (New -> Create repository).
2. Нажмите "uploading an existing file" и перетащите внутрь все файлы и папки из распакованного архива (включая скрытую папку .github).
3. Нажмите "Commit changes".
4. Откройте вкладку "Actions" -> подождите 2 минуты до зелёной галочки -> скачайте готовый APK из раздела "Artifacts".

ВАРИАНТ Б: Сборка через командную строку PowerShell (если установлен Android SDK)
1. Откройте PowerShell в папке с распакованным проектом.
2. Выполните:
   gradle wrapper --gradle-version 8.7
   .\gradlew.bat assembleDebug
3. Готовый файл появится в app\build\outputs\apk\debug\app-debug.apk
