---
title: Скачать файл выгрузки Export::downloadAction
description: Действие Export::downloadAction отдает готовый файл выгрузки из временного каталога ответом Bitrix\Main\Engine\Response\File.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Действие `Export::downloadAction` отдает готовый файл выгрузки из временного каталога. Ссылку на действие возвращает [finishAction](finish-action.md) в ключе `DOWNLOAD_LINK`, если файл не загружен в облачное хранилище.

Сигнатура метода в классе `Bitrix\Main\Controller\Export`:

```php
public function downloadAction()
```

## Возвращаемое значение

Действие возвращает объект `Bitrix\Main\Engine\Response\File` с файлом выгрузки. Имя файла и тип содержимого зависят от параметра `EXPORT_TYPE`:

- `csv` — `application/csv`,
- `excel` — `application/vnd.ms-excel`.

Если файла нет, действие добавляет ошибку `File not found` и ничего не возвращает.

## Особенности

- Метод [configureActions](../../engine/controller/configure-actions.md) снимает с действия фильтр `Csrf`, поэтому ссылка работает без параметра `sessid`. Фильтр `Authentication` остается, поэтому файл получит только авторизованный пользователь.
- Файл действие находит по состоянию выгрузки, которое контроллер хранит между запросами. Ссылка перестает работать после действий [cancelAction](cancel-action.md) и [clearAction](clear-action.md), а также после запуска новой выгрузки контроллером того же модуля.

## Смотрите также

- [Export::finishAction](finish-action.md)
- [Export::clearAction](clear-action.md)
