---
title: Создать страницу списка Page::__construct
description: Конструктор Page создает страницу списка с идентификатором, записями и общим числом записей или замыканием, которое его считает.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `Page::__construct` создает страницу списка. Идентификатор задает ключ, под которым записи попадут в ответ контроллера.

Сигнатура метода в классе `Bitrix\Main\Engine\Response\DataType\Page`:

```php
public function __construct($id, $items, $totalCount)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| id\* | `string` | Задает идентификатор списка, например `units` |
| items\* | `array`, `Traversable` | Задает записи текущей страницы. Конструктор сохраняет массив с ключами. Из объекта `Traversable` конструктор берет только значения и нумерует их с нуля |
| totalCount\* | `int`, `Closure` | Задает общее число записей во всем списке или замыкание, которое его возвращает. Метод [getTotalCount](get-total-count.md) вызывает замыкание |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Особенности

Конструктор не проверяет аргументы. Если передать в `items` значение `null` или число, конструктор его сохранит. Методы [offsetExists](offset-exists.md), [offsetGet](offset-get.md) и [getIterator](get-iterator.md) у такого объекта выбросят `TypeError`.

## Примеры

**Пример.** Код создает страницу из итератора с ключами. Конструктор заменяет ключи `kg` и `g` номерами:

```php
<?php
use Bitrix\Main\Engine\Response\DataType\Page;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$items = new ArrayIterator(['kg' => 'Kilogram', 'g' => 'Gram']);
$page = new Page('units', $items, 2);

var_dump($page->getItems());
```

Код выведет:

```text
array(2) {
  [0]=>
  string(8) "Kilogram"
  [1]=>
  string(4) "Gram"
}
```

## Смотрите также

- [Page::getItems](get-items.md)
- [Page::getTotalCount](get-total-count.md)
