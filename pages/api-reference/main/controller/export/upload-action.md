---
title: Загрузить часть файла в облачное хранилище Export::uploadAction
description: Действие Export::uploadAction загружает временный файл выгрузки или его часть в облачное хранилище модуля clouds.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Действие `Export::uploadAction` загружает временный файл выгрузки в облачное хранилище модуля `clouds`. Действие [dispatcherAction](dispatcher-action.md) вызывает его, когда файл нужно хранить в облачном хранилище.

Сигнатура метода в классе `Bitrix\Main\Controller\Export`:

```php
public function uploadAction()
```

## Возвращаемое значение

Действие возвращает массив ответа со статусом `PROGRESS`. Ключи `UPLOADED_PART` и `UPLOADED_SIZE` показывают, сколько частей и байтов уже в хранилище. Остальные ключи описаны в разделе [Ответ действий](index.md#response).

Если хранилище недоступно или временного файла нет, действие возвращает ответ с ошибкой.

## Особенности

Если в хранилище уже есть файл с тем же именем и его не удалось заменить, действие возвращает ошибку `File exists in a cloud.`.

## Смотрите также

- [Export::dispatcherAction](dispatcher-action.md)
- [Export::purgeAction](purge-action.md)
