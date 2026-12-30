# Network Freedom

Публичный канал обновлений Android-приложения **Network Freedom**.

## Скачать

- [Releases](https://github.com/Eugeneofficial/NetworkFreedom/releases/latest) — актуальный APK.
- Имя ассета релиза: `NetworkFreedom-X.Y.Z.apk`.

Текущий релиз: [v1.3.0](https://github.com/Eugeneofficial/NetworkFreedom/releases/tag/v1.3.0) с `NetworkFreedom-1.3.0.apk`.

## Встроенные обновления

Начиная с версии 1.3.0 приложение проверяет этот репозиторий (`Eugeneofficial/NetworkFreedom`) через GitHub Releases API. Поле «GitHub-репозиторий» в «Ещё → Обновления» уже заполнено этим значением; его можно изменить вручную.

Приложение:

1. запрашивает последний опубликованный релиз (`/releases/latest`);
2. предпочитает ассет `NetworkFreedom-X.Y.Z.apk`, затем любой `NetworkFreedom-*.apk`, иначе первый `.apk`;
3. загружает APK с прогрессом и отменой;
4. проверяет SHA-256 загрузки, если GitHub вернул `digest`;
5. проверяет packageName, versionCode (должен быть строго больше установленного) и SHA-256 сертификата подписи;
6. передаёт проверенный файл системному установщику Android.

Токен GitHub не встраивается. Репозиторий должен быть публичным; GitHub API без авторизации ограничивает 60 запросов в час на IP.

## Требования к новому релизу

- тег `vX.Y.Z`;
- ассет `NetworkFreedom-X.Y.Z.apk` (если его нет — любой `NetworkFreedom-*.apk`, иначе первый `.apk`);
- versionCode APK строго больше установленного;
- APK подписан тем же ключом, что и установленное приложение. SHA-256 сертификата подписи: `7a8421ccf248c5b47b4992eab7602f857477bbfd164494923bc2c415e4c8c854`;
- релиз опубликован (не draft и не pre-release): приложение использует `/releases/latest`, который возвращает последний стабильный релиз.

## Как выпустить обновление

Пример для следующей версии (замените версию и файл):

```powershell
gh release create v1.3.1 dist\NetworkFreedom-1.3.1.apk `
  --repo Eugeneofficial/NetworkFreedom `
  --title "Network Freedom 1.3.1" `
  --notes-file docs\RELEASE_NOTES_1.3.1.md
```

После публикации приложение 1.3.0 увидит новый релиз и предложит обновление.

## Подпись и исходники

В этом репозитории публикуются релизные APK и документация канала обновлений. Исходный код приложения и ключ подписи в репозиторий не загружались.
