---
title: Сериализовать значение Field::serialize
description: Метод Field::serialize сериализует значение поля в строку. Метод добавляется в модификаторы сохранения при включении сериализации.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Field::serialize` сериализует значение поля в строку. Метод вызывает функцию `serialize` PHP. Результат сохраняется в колонку.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\Field`:

```php
public function serialize($value)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `mixed` | Значение поля |

Сигнатура PHP не объявляет тип `value`.

## Возвращаемое значение

Метод возвращает строку с сериализованным значением.

## Особенности

Метод [setSerialized](set-serialized.md) добавляет его в модификаторы сохранения, поэтому при сохранении записи ORM вызывает его сам.

## Примеры

**Пример.** Код сериализует массив:

```php
<?php
use Bitrix\Main\ORM\Fields\StringField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field = new StringField('DEMO_CODE');

echo $field->serialize(['code' => 'demo']);
```

Код выведет:

```text
a:1:{s:4:"code";s:4:"demo";}
```

## Смотрите также

- [Field::unserialize](unserialize.md)
- [Field::setSerialized](set-serialized.md)
