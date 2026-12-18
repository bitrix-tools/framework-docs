---
title: Сбросить выгрузку Export::clearAction
description: Действие Export::clearAction сбрасывает выгрузку после скачивания файла. Расширение ui.stepprocessing вызывает его кнопкой удаления файла.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Действие `Export::clearAction` сбрасывает выгрузку после скачивания файла. Расширение `ui.stepprocessing` вызывает действие `clear`, когда пользователь нажимает кнопку удаления файла в диалоге.

Сигнатура метода в классе `Bitrix\Main\Controller\Export`:

```php
public function clearAction()
```

## Возвращаемое значение

Действие возвращает массив с ключами `STATUS` и `SUMMARY_HTML`. Статус — `COMPLETED`, текст сообщает, что файл удален.

## Особенности

- Действие сбрасывает состояние выгрузки так же, как [cancelAction](cancel-action.md). После этого ссылка на действие [downloadAction](download-action.md) перестает работать.
- Запрос `clear` из расширения `ui.stepprocessing` файлы выгрузки не удаляет. Временный файл и файл в облачном хранилище остаются на месте.

## Смотрите также

- [Export::cancelAction](cancel-action.md)
- [Export::downloadAction](download-action.md)
