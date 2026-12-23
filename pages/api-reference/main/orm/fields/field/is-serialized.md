---
title: Проверить сериализацию значения Field::isSerialized
description: Метод Field::isSerialized проверяет, включена ли сериализация значения поля. Для хранения массивов в колонке используют поле ArrayField.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Field::isSerialized` проверяет, включена ли у поля сериализация значения. Сериализацию включает метод [setSerialized](set-serialized.md).

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\Field`:

```php
public function isSerialized()
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

Метод не принимает параметров.

## Возвращаемое значение

Метод возвращает `true`, если сериализация включена, и `false` в остальных случаях.

## Особенности

- Свойство, которое читает метод, помечено в докблоке устаревшим со ссылкой на `ArrayField`. Методы `isSerialized` и `setSerialized` устаревшими не помечены.
- Для хранения массива строкой в колонке используют поле [ArrayField](../array-field/index.md). Оно задает формат хранения и функции преобразования явно.

## Примеры

**Пример.** Код читает состояние сериализации до и после включения:

```php
<?php
use Bitrix\Main\ORM\Fields\StringField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field = new StringField('DEMO_CODE');
var_dump($field->isSerialized());

$field->setSerialized();
var_dump($field->isSerialized());
```

Код выведет:

```text
bool(false)
bool(true)
```

## Смотрите также

- [Field::setSerialized](set-serialized.md)
- [ArrayField](../array-field/index.md)
