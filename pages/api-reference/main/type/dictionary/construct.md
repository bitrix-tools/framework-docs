---
title: Создать словарь Dictionary::__construct
description: Конструктор Dictionary создает словарь из массива. Без аргумента конструктор создает пустой словарь.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `Dictionary::__construct` создает словарь и сохраняет в нем переданный массив. Ключи массива становятся ключами словаря.

Сигнатура метода в классе `Bitrix\Main\Type\Dictionary`:

```php
public function __construct(?array $values = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| values | `array`, `null` | Задает начальные значения словаря. По умолчанию — `null`, конструктор создает пустой словарь |

## Особенности

Конструктор сохраняет массив без проверки значений. Наследники переопределяют конструктор. Например, [ErrorCollection](../../error-collection/index.md) проверяет, что каждый элемент — объект `Bitrix\Main\Error`.

## Примеры

**Пример.** Код создает словарь единиц измерения и пустой словарь, затем выводит число значений в каждом:

```php
<?php
use Bitrix\Main\Type\Dictionary;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$units = new Dictionary(['kg' => 'Kilogram', 'm' => 'Meter']);
$empty = new Dictionary();

echo count($units) . ' ' . count($empty);
```

Код выведет `2 0`.

## Смотрите также

- [Dictionary::set](set.md)
- [Dictionary::setValues](set-values.md)
