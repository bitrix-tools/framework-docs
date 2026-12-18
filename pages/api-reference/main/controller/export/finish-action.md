---
title: Завершить выгрузку Export::finishAction
description: Действие Export::finishAction завершает выгрузку и возвращает ответ со статусом COMPLETED, ссылкой на файл и подписями кнопок.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Действие `Export::finishAction` завершает выгрузку и возвращает ссылку на готовый файл. Действие [dispatcherAction](dispatcher-action.md) вызывает его, когда выгрузка закончена без облачного хранилища. Действие [purgeAction](purge-action.md) вызывает его после очистки хранилища.

Сигнатура метода в классе `Bitrix\Main\Controller\Export`:

```php
public function finishAction()
```

## Возвращаемое значение

Действие возвращает массив ответа со статусом `COMPLETED`. Ключи ответа описаны в разделе [Ответ действий](index.md#response).

Если выгрузка закончена, ответ содержит ключи `DOWNLOAD_LINK`, `FILE_NAME`, `DOWNLOAD_LINK_NAME` и `CLEAR_LINK_NAME`. Ссылка зависит от места хранения файла:

- файл во временном каталоге — ссылка на действие [downloadAction](download-action.md) с параметрами `PROCESS_TOKEN`, `EXPORT_TYPE` и `COMPONENT_NAME`,
- файл в облачном хранилище — ссылка на файл в хранилище. Ее действие возвращает, только если файл загружен в хранилище целиком.

По ключу `DOWNLOAD_LINK` расширение `ui.stepprocessing` показывает кнопки скачивания и удаления файла.

## Смотрите также

- [Export::downloadAction](download-action.md)
- [Export::clearAction](clear-action.md)
