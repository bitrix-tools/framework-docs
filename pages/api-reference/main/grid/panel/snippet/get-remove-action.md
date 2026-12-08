---
title: Получить пункт удаления для списка Snippet::getRemoveAction
description: Метод Snippet::getRemoveAction возвращает пункт «Удалить» для выпадающего списка действий на панели грида.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Snippet::getRemoveAction` возвращает пункт «Удалить» для выпадающего списка действий на панели грида. Пункт показывает окно подтверждения и вызывает `Grid.removeSelected()`. Пункт передают в массив `ITEMS` элемента панели типа `DROPDOWN`.

Сигнатура метода в классе `Bitrix\Main\Grid\Panel\Snippet`:

```php
public function getRemoveAction()
```

## Возвращаемое значение

Метод возвращает массив пункта:

#|
|| Ключ | Описание ||
|| NAME<br>`string` | Содержит название пункта на текущем языке, на русском — «Удалить» ||
|| VALUE<br>`string` | Содержит значение пункта `remove` ||
|| ONCHANGE<br>`array` | Содержит одно действие `CALLBACK` с ключами:
- `CONFIRM` — `true`, окно подтверждения перед вызовом,
- `CONFIRM_APPLY_BUTTON` — текст кнопки подтверждения, на русском — «Удалить»,
- `DATA` — вызов `Grid.removeSelected()` ||
|#

Метод строит массив при каждом вызове и не запоминает его.

## Особенности

В отличие от [getRemoveButton](get-remove-button.md), в действии пункта нет ключей `CONFIRM_MESSAGE` и `CONFIRM_CANCEL_BUTTON`. Грид берет тексты окна подтверждения для них из своих параметров.

## Примеры

**Пример.** Код выводит значение пункта и ключи его действия:

```php
<?php
use Bitrix\Main\Grid\Panel\Snippet;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$item = (new Snippet())->getRemoveAction();

echo $item['VALUE'] . ' ' . $item['NAME'] . "\n";
echo implode(', ', array_keys($item['ONCHANGE'][0]));
```

На сайте с русским языком код выведет:

```text
remove Удалить
ACTION, CONFIRM, CONFIRM_APPLY_BUTTON, DATA
```

## Смотрите также

- [Snippet::getRemoveButton](get-remove-button.md)
- [Snippet::getEditAction](get-edit-action.md)
