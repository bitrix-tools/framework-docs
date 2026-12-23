---
title: Включить сериализацию значения Field::setSerialized
description: Метод Field::setSerialized включает сериализацию значения и добавляет модификаторы serialize и unserialize. Метод ничего не возвращает и срабатывает один раз.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Field::setSerialized` включает сериализацию значения поля. Метод добавляет функцию [serialize](serialize.md) в модификаторы сохранения и функцию [unserialize](unserialize.md) в модификаторы выборки.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\Field`:

```php
public function setSerialized()
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

Метод не принимает параметров.

## Возвращаемое значение

Метод ничего не возвращает, поэтому в цепочку вызовов он не встает.

## Особенности

- Метод срабатывает один раз. Повторный вызов не добавляет модификаторы второй раз.
- Для хранения массива строкой в колонке используют поле [ArrayField](../array-field/index.md). Оно задает формат и функции преобразования явно.
- Конструктор вызывает метод, если в массиве параметров передан непустой ключ `serialized`.

## Примеры

**Пример.** Код включает сериализацию и выводит состояние и число модификаторов:

```php
<?php
use Bitrix\Main\ORM\Fields\StringField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field = new StringField('DEMO_CODE');
$field->setSerialized();

var_dump($field->isSerialized());
var_dump(count($field->getSaveDataModifiers()));
var_dump(count($field->getFetchDataModifiers()));
```

Код выведет:

```text
bool(true)
int(1)
int(1)
```

## Смотрите также

- [Field::isSerialized](is-serialized.md)
- [Field::serialize](serialize.md)
- [Field::unserialize](unserialize.md)
- [ArrayField](../array-field/index.md)
