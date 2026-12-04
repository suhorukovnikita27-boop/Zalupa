СБОРКА APK БЕСПЛАТНО ЧЕРЕЗ GITHUB ACTIONS

1. Создай бесплатный аккаунт на github.com и новый репозиторий.
2. Для полностью бесплатных стандартных GitHub-hosted runners сделай репозиторий Public. ВНИМАНИЕ: исходники тогда будут видны всем. Не загружай секреты, пароли и личные данные.
3. Распакуй WarOfLegendsAndroid.zip. Загрузи СОДЕРЖИМОЕ папки WarOfLegendsAndroid в корень репозитория (включая скрытую папку .github).
4. Убедись, что в корне видны build.gradle, settings.gradle, app/ и .github/workflows/build-apk.yml.
5. Открой вкладку Actions. Если GitHub попросит разрешить workflows, подтверди.
6. Выбери слева Build War of Legends APK → Run workflow → Run workflow.
7. Дождись зелёной галочки завершения. Открой запуск сборки и внизу раздел Artifacts.
8. Скачай WarOfLegends-debug-APK.zip, распакуй его и установи APK на Android. При запросе Android разреши установку из этого источника.

Сборка использует Gradle 8.9 и Java 17. Это DEBUG APK для тестирования, не публикационный релиз.
Если workflow не запускается после загрузки файлов, открой Actions и запусти Build War of Legends APK вручную.
