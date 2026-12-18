---
title: Выполнить следующий шаг выгрузки Export::dispatcherAction
description: Действие Export::dispatcherAction выбирает следующий шаг выгрузки — выгрузку страниц, загрузку в облачное хранилище или завершение — и возвращает ответ этого шага.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Действие `Export::dispatcherAction` выбирает следующий шаг выгрузки и выполняет его. Расширение `ui.stepprocessing` вызывает действие из очереди шагов, пока ответ содержит статус `PROGRESS`. В очереди процесса достаточно одного шага `dispatcher`.

Сигнатура метода в классе `Bitrix\Main\Controller\Export`:

```php
public function dispatcherAction()
```

## Возвращаемое значение

Действие по состоянию выгрузки вызывает [exportAction](export-action.md), [uploadAction](upload-action.md), [purgeAction](purge-action.md) или [finishAction](finish-action.md) и возвращает ответ этого шага. Ключи ответа описаны в разделе [Ответ действий](index.md#response).

Каждый запуск процесса в расширении `ui.stepprocessing` начинает новую выгрузку.

## Особенности

Действие проверяет имя компонента и подпись его параметров. Если подпись не подходит, действие отвечает ошибкой `Component name is not allowed.`. Как подписать параметры, описано в разделе [Подписать параметры компонента](index.md#sign).

## Смотрите также

- [Export — как объявить свой контроллер](index.md#extend)
- [Export::exportAction](export-action.md)
- [Пошаговое выполнение ui.stepprocessing](../../../../ui/ui-stepprocessing.md)
