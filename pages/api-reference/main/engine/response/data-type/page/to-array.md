---
title: Получить записи под ключом-идентификатором Page::toArray
description: Метод Page::toArray возвращает массив из одного элемента — записей страницы под ключом-идентификатором списка.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Page::toArray` возвращает массив из одного элемента. Ключ элемента — идентификатор списка, значение — записи страницы. Метод входит в интерфейс `Bitrix\Main\Type\Contract\Arrayable`.

Сигнатура метода в классе `Bitrix\Main\Engine\Response\DataType\Page`:

```php
public function toArray()
```

## Возвращаемое значение

Метод возвращает массив вида `['units' => [...]]`. Общего числа записей в массиве нет.

## Примеры

**Пример.** Код выводит массив страницы:

```php
<?php
use Bitrix\Main\Engine\Response\DataType\Page;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$page = new Page('units', ['kg', 'g'], 5);

var_dump($page->toArray());
```

Код выведет:

```text
array(1) {
  ["units"]=>
  array(2) {
    [0]=>
    string(2) "kg"
    [1]=>
    string(1) "g"
  }
}
```

## Смотрите также

- [Page::jsonSerialize](json-serialize.md)
- [Page::getId](get-id.md)
