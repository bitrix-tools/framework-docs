---
title: Получить список действий Onchange::toArray
description: Метод Grid\Panel\Snippet\Onchange::toArray возвращает список действий для ключа ONCHANGE элемента панели грида или null, если действий нет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Onchange::toArray` возвращает список действий. Запишите результат в ключ `ONCHANGE` элемента панели.

Сигнатура метода в классе `Bitrix\Main\Grid\Panel\Snippet\Onchange`:

```php
public function toArray()
```

## Возвращаемое значение

Метод возвращает массив действий — тех, что передали в [конструктор](construct.md), и тех, что добавил метод [addAction](add-action.md). Действия с подтверждением уже содержат тексты окна.

Если объект создали без действий и код не вызвал `addAction`, метод возвращает `null`, а не пустой массив.

## Примеры

**Пример.** Код показывает результат для пустого списка и для списка с одним действием:

```php
<?php
use Bitrix\Main\Grid\Panel\Actions;
use Bitrix\Main\Grid\Panel\Snippet\Onchange;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$onchange = new Onchange();
var_dump($onchange->toArray());

$onchange->addAction([
    'ACTION' => Actions::CALLBACK,
    'DATA' => [
        ['JS' => 'Grid.removeSelected()'],
    ],
]);
var_dump(count($onchange->toArray()));
```

Код выведет:

```text
NULL
int(1)
```

Если элементу панели нужен пустой список действий, приведите результат к массиву — `(array)$onchange->toArray()`.

## Смотрите также

- [Onchange::addAction](add-action.md)
- [Snippet::setButtonActions](../set-button-actions.md)
