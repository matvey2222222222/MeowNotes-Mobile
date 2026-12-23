# MeowNotes Mobile

<div align="center">

![Просмотры](https://hits.sh/github.com/matvey2222222222/MeowNotes-Mobile.svg?style=for-the-badge&label=Просмотры&color=8a2be2)
![Скачивания](https://img.shields.io/github/downloads/matvey2222222222/MeowNotes-Mobile/total?style=for-the-badge&label=Скачивания&color=8a2be2)
![Версия](https://img.shields.io/github/v/release/matvey2222222222/MeowNotes-Mobile?style=for-the-badge&label=Версия&color=8a2be2)
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)

**Заметки для Android с группами, PIN-кодами и напоминаниями.**

</div>

## Возможности

- Создавайте группы и выбирайте цвета заметок.
- Защищайте вход в группы PIN-кодом с подсказкой.
- Настраивайте уведомления на выбранную дату и время.
- Переключайтесь между светлой и тёмной темами.

## Что нового в 1.3.2

Если Android запускает приложение для доставки напоминания без доступа к точным будильникам, MeowNotes также проверяет другие ожидающие напоминания, срок которых уже наступил. Их можно показать за то же пробуждение и отменить оставшиеся системные будильники для этих заметок. Приложение не добавляет для этого фоновой службы или периодических проверок.

## Напоминания и настройки Android

Разрешите уведомления в настройках Android. Если MeowNotes открыт, он может показать уведомление в выбранное время даже без доступа к точным будильникам. Если приложение закрыто или экран выключен, без этого доступа время доставки зависит от Android и режима энергосбережения. Для более точной доставки в фоне включите доступ к точным будильникам. [Как Android планирует будильники](https://developer.android.com/develop/background-work/services/alarms)

### Проверка на Android 18 Beta 2

На эмуляторе два напоминания были назначены на 22:31:00. Процесс MeowNotes завершили, доступ к точным будильникам отключили, а экран оставили выключенным в глубоком Doze. По журналу Android уведомления появились через 27,706 и 27,710 секунды после назначенного времени. Это результат одного прогона, поэтому задержка на других устройствах и в других условиях может отличаться.

## Установка и обновление

Скачайте подписанный APK из раздела [Releases](https://github.com/matvey2222222222/MeowNotes-Mobile/releases). Релиз можно установить поверх предыдущей версии, подписанной тем же ключом.

## О проекте

**MeowNotes Mobile** — часть экосистемы **MeowSoftware Office**. Разработано **matvey2222222222** в **MeowSoftware**.

[Репозиторий MeowNotes Mobile](https://github.com/matvey2222222222/MeowNotes-Mobile)
