---
title: Получить значение по умолчанию ScalarField::getDefaultValue
description: Метод ScalarField::getDefaultValue возвращает значение поля по умолчанию. Если значение задано функцией, метод вызывает ее и возвращает результат.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ScalarField::getDefaultValue` возвращает значение поля по умолчанию, которое задал [configureDefaultValue](configure-default-value.md). Если задана функция, метод вызывает ее при каждом обращении и возвращает результат.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\ScalarField`:

```php
public function getDefaultValue($row = null)
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| row | `mixed` | Задает данные записи, которые метод передает функции значения по умолчанию. ORM передает объект записи `Bitrix\Main\ORM\Objectify\EntityObject`. По умолчанию — `null` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает:

- результат функции, если значением по умолчанию задана функция,
- заданное значение, если это не функция,
- `null`, если значение по умолчанию не задано.

## Особенности

Метод не вызывает строку, даже если это имя существующей функции PHP. Строку `'time'` метод вернет как есть.

## Примеры

**Пример.** Код задает функцию, которая строит значение по коду из переданных данных, и вызывает метод с массивом:

```php
<?php
use Bitrix\Main\ORM\Fields\StringField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field = (new StringField('TITLE'))->configureDefaultValue(static function ($row)
{
    return 'Unit ' . ($row['CODE'] ?? 'new');
});

echo $field->getDefaultValue(['CODE' => 'kg']) . "\n";
echo $field->getDefaultValue();
```

Код выведет:

```text
Unit kg
Unit new
```

## Смотрите также

- [ScalarField::configureDefaultValue](configure-default-value.md)
- [DataManager::createObject](../../data/data-manager/create-object.md)
