---
title: Получить кнопку отправки выбранных строк Snippet::getSendSelectedButton
description: Метод Snippet::getSendSelectedButton возвращает описание кнопки «Применить», которая вызывает Grid.sendSelected() и при необходимости показывает окно подтверждения.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Snippet::getSendSelectedButton` возвращает описание кнопки «Применить», которая вызывает `Grid.sendSelected()`. Если передать текст подтверждения, кнопка сначала показывает окно с этим текстом.

Сигнатура метода в классе `Bitrix\Main\Grid\Panel\Snippet`:

```php
public function getSendSelectedButton(?string $confirmMessage = null): array
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| confirmMessage | `string`, `null` | Задает текст окна подтверждения. Пустое значение — `null`, `''` или `'0'` — отключает подтверждение. По умолчанию — `null` |

## Возвращаемое значение

Метод возвращает массив кнопки:

#|
|| Ключ | Описание ||
|| TYPE<br>`string` | Содержит тип элемента `BUTTON` ||
|| ID<br>`string` | Содержит идентификатор `apply_button` ||
|| NAME<br>`string` | Содержит пустую строку ||
|| CLASS<br>`string` | Содержит CSS-класс `ui-btn-primary` ||
|| TEXT<br>`string` | Содержит текст кнопки на текущем языке, на русском — «Применить» ||
|| TITLE<br>`string` | Содержит пустую строку ||
|| ONCHANGE<br>`array` | Содержит одно действие `CALLBACK` с вызовом `Grid.sendSelected()`. С текстом подтверждения действие получает ключи:
- `CONFIRM` — `true`,
- `CONFIRM_MESSAGE` — переданный текст,
- `CONFIRM_APPLY_BUTTON` — текст кнопки подтверждения, на русском — «Подтвердить»,
- `CONFIRM_CANCEL_BUTTON` — текст кнопки отмены, на русском — «Отменить» ||
|#

Метод строит массив при каждом вызове и не запоминает его.

## Особенности

Кнопка [getApplyButton](get-apply-button.md) получает тот же идентификатор `apply_button`, поэтому не размещайте обе кнопки на одной панели.

Подробнее о полях запроса, которые отправляет `Grid.sendSelected()`, — в разделе «Параметры запроса» статьи [Грид main.ui.grid](../../../../../ui/main-ui-grid.md#server-actions).

## Примеры

**Пример.** Код создает кнопку с текстом подтверждения и выводит ее действие:

```php
<?php
use Bitrix\Main\Grid\Panel\Snippet;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$button = (new Snippet())->getSendSelectedButton('Archive selected units?');

var_export($button['ONCHANGE'][0]);
```

На сайте с русским языком код выведет:

```text
array (
  'ACTION' => 'CALLBACK',
  'DATA' => 
  array (
    0 => 
    array (
      'JS' => 'Grid.sendSelected()',
    ),
  ),
  'CONFIRM' => true,
  'CONFIRM_MESSAGE' => 'Archive selected units?',
  'CONFIRM_APPLY_BUTTON' => 'Подтвердить',
  'CONFIRM_CANCEL_BUTTON' => 'Отменить',
)
```

## Смотрите также

- [Snippet::getApplyButton](get-apply-button.md)
- [Snippet::getForAllCheckbox](get-for-all-checkbox.md)
