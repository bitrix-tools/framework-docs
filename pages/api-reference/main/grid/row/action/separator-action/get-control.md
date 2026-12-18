---
title: Получить пункт меню разделителя SeparatorAction::getControl
description: Метод Grid\Row\Action\SeparatorAction::getControl возвращает пункт меню ['SEPARATOR' => true], который компонент main.ui.grid выводит как разделитель.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SeparatorAction::getControl` возвращает пункт контекстного меню строки — разделитель.

Метод реализует [Action::getControl](../action/get-control.md).

Сигнатура метода в классе `Bitrix\Main\Grid\Row\Action\SeparatorAction`:

```php
public function getControl(array $rawFields): array
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| rawFields\* | `array` | Задает исходные данные строки. Метод их не использует |

## Возвращаемое значение

Метод возвращает массив `['SEPARATOR' => true]` для любой строки. В отличие от интерфейса [Action](../action/index.md), метод объявляет тип возврата `array` и не возвращает `null`.

## Особенности

- Компонент `main.ui.grid` заменяет ключ `SEPARATOR` ключом `delimiter` и выводит пункт как разделитель меню.
- Разделитель есть в меню каждой строки. Чтобы убрать его у части строк, переопределите метод [prepareControls](../data-provider/prepare-controls.md) провайдера действий.

## Примеры

**Пример.** Код выводит пункт меню разделителя для строки:

```php
<?php
use Bitrix\Main\Grid\Row\Action\SeparatorAction;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

print_r((new SeparatorAction())->getControl(['ID' => 5]));
```

Код выведет:

```text
Array
(
    [SEPARATOR] => 1
)
```

## Смотрите также

- [SeparatorAction::getId](get-id.md)
- [DataProvider::prepareControls](../data-provider/prepare-controls.md)
