---
title: Задать первичный ключ UpdateResult::setPrimary
description: Метод UpdateResult::setPrimary сохраняет в результат первичный ключ измененной записи массивом имя поля => значение.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UpdateResult::setPrimary` сохраняет первичный ключ записи в результат. Класс `DataManager` вызывает его в методе `update` после записи в базу данных. Вызовите метод сами, если собираете результат изменения своим кодом, например в своей операции, которая возвращает `UpdateResult`.

Сигнатура метода в классе `Bitrix\Main\ORM\Data\UpdateResult`:

```php
public function setPrimary($primary)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| primary\* | `array` | Задает первичный ключ массивом `имя поля => значение`. Метод не проверяет тип и заменяет ранее сохраненный ключ |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Передавайте ключ массивом, даже если в ключе одно поле. Метод [getId](get-id.md) считает элементы ключа функцией `count` и для значения другого типа выбрасывает `TypeError`.

## Примеры

**Пример.** Код сохраняет составной ключ и ключ из одного поля и выводит результат [getId](get-id.md):

```php
<?php
use Bitrix\Main\ORM\Data\UpdateResult;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = new UpdateResult();

$result->setPrimary(['UNIT' => 'kg', 'LANG' => 'en']);
var_dump($result->getId());

$result->setPrimary(['ID' => 7]);
var_dump($result->getId());
```

Код выведет:

```text
array(2) {
  ["UNIT"]=>
  string(2) "kg"
  ["LANG"]=>
  string(2) "en"
}
int(7)
```

## Смотрите также

- [UpdateResult::getPrimary](get-primary.md)
- [UpdateResult::getId](get-id.md)
