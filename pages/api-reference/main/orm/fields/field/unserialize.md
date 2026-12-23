---
title: Восстановить значение из строки Field::unserialize
description: Метод Field::unserialize восстанавливает значение поля из строки. Значение null остается null, объекты не восстанавливаются и приходят как __PHP_Incomplete_Class.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Field::unserialize` восстанавливает значение поля из строки. Метод вызывает функцию `unserialize` PHP с запретом на восстановление объектов.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\Field`:

```php
public function unserialize($value)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `mixed` | Строка с сериализованным значением |

Сигнатура PHP не объявляет тип `value`.

## Возвращаемое значение

Метод возвращает восстановленное значение. Для `null` метод возвращает `null`.

## Особенности

- Значение `null` метод возвращает сразу, не передавая его в `unserialize` PHP.
- Объекты метод не восстанавливает. Вместо класса объекта возвращается `__PHP_Incomplete_Class`, потому что `unserialize` вызывается с параметром `['allowed_classes' => false]`.
- Значение перед разбором приводится к строке.
- Метод [setSerialized](set-serialized.md) добавляет его в модификаторы выборки, поэтому при чтении записи ORM вызывает его сам.

## Примеры

**Пример.** Код восстанавливает массив из строки и проверяет, что объект не восстанавливается:

```php
<?php
use Bitrix\Main\ORM\Fields\StringField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field = new StringField('DEMO_CODE');

var_dump($field->unserialize(null));
var_dump($field->unserialize('a:1:{s:4:"code";s:4:"demo";}'));

$object = $field->unserialize('O:8:"stdClass":1:{s:4:"name";s:4:"demo";}');
echo get_class($object);
```

Код выведет:

```text
NULL
array(1) {
  ["code"]=>
  string(4) "demo"
}
__PHP_Incomplete_Class
```

## Смотрите также

- [Field::serialize](serialize.md)
- [Field::setSerialized](set-serialized.md)
