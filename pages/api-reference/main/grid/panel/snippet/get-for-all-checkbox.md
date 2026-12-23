---
title: Получить флажок «Для всех» Snippet::getForAllCheckbox
description: Метод Snippet::getForAllCheckbox возвращает описание флажка «Для всех», которым пользователь применяет действие панели ко всем записям грида.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Snippet::getForAllCheckbox` возвращает описание флажка «Для всех» для панели действий грида. При изменении флажок вызывает `Grid.confirmForAll()`.

Сигнатура метода в классе `Bitrix\Main\Grid\Panel\Snippet`:

```php
public function getForAllCheckbox()
```

## Возвращаемое значение

Метод возвращает массив флажка:

#|
|| Ключ | Описание ||
|| TYPE<br>`string` | Содержит тип элемента `CHECKBOX` ||
|| ID<br>`string` | Содержит идентификатор `actallrows_` ||
|| NAME<br>`string` | Содержит имя `action_all_rows_` ||
|| CLASS<br>`string` | Содержит CSS-класс `main-grid-for-all-checkbox` ||
|| LABEL<br>`string` | Содержит пустую строку ||
|| VALUE<br>`string` | Содержит значение `Y` ||
|| ONCHANGE<br>`array` | Содержит одно действие `CALLBACK` с вызовом `Grid.confirmForAll()` ||
|#

Метод запоминает массив в объекте `Snippet` и при повторном вызове возвращает тот же массив.

Подробнее о том, как сервер узнает, что флажок отмечен, — в разделе «Параметры запроса» статьи [Грид main.ui.grid](../../../../../ui/main-ui-grid.md#server-actions).

## Примеры

**Пример.** Код выводит описание флажка:

```php
<?php
use Bitrix\Main\Grid\Panel\Snippet;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

var_export((new Snippet())->getForAllCheckbox());
```

Код выведет:

```text
array (
  'TYPE' => 'CHECKBOX',
  'ID' => 'actallrows_',
  'NAME' => 'action_all_rows_',
  'CLASS' => 'main-grid-for-all-checkbox',
  'LABEL' => '',
  'VALUE' => 'Y',
  'ONCHANGE' => 
  array (
    0 => 
    array (
      'ACTION' => 'CALLBACK',
      'DATA' => 
      array (
        0 => 
        array (
          'JS' => 'Grid.confirmForAll()',
        ),
      ),
    ),
  ),
)
```

## Смотрите также

- [Snippet::getRemoveButton](get-remove-button.md)
- [Snippet::getSendSelectedButton](get-send-selected-button.md)
- [Grid\Panel\Snippet\Checkbox](checkbox/index.md)
