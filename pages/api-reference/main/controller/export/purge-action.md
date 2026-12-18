---
title: Удалить устаревшие файлы выгрузки Export::purgeAction
description: Действие Export::purgeAction удаляет устаревшие файлы выгрузки из облачного хранилища и завершает выгрузку через finishAction.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Действие `Export::purgeAction` удаляет устаревшие файлы выгрузки из облачного хранилища и завершает выгрузку. Действие [dispatcherAction](dispatcher-action.md) вызывает его, когда файл загружен в хранилище целиком.

Сигнатура метода в классе `Bitrix\Main\Controller\Export`:

```php
public function purgeAction()
```

## Возвращаемое значение

Действие возвращает результат [finishAction](finish-action.md) — ответ со статусом `COMPLETED` и ссылкой на файл в хранилище.

## Особенности

- Действие проверяет только файлы в каталоге выгрузки `/export/` хранилища. Файлы с именем по умолчанию действие не удаляет.
- Если хранилище недоступно, действие ничего не удаляет и сразу вызывает `finishAction`.

## Смотрите также

- [Export::uploadAction](upload-action.md)
- [Export::finishAction](finish-action.md)
