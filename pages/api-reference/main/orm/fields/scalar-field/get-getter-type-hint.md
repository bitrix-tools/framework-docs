---
title: Получить тип значения геттера ScalarField::getGetterTypeHint
description: Метод ScalarField::getGetterTypeHint возвращает тип значения геттера поля у объекта ORM. Тип нужен для аннотаций классов ORM.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ScalarField::getGetterTypeHint` возвращает тип значения геттера поля у объекта ORM, например `getName` для поля `NAME`. Метод возвращает тип строкой для PHPDoc. Генератор [аннотаций ORM](../../../../../orm/annotations.md) подставляет этот тип в описание геттеров `@method`.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\ScalarField`:

```php
public function getGetterTypeHint()
```

## Возвращаемое значение

Метод возвращает строку `\string`. Если поле допускает `NULL` после вызова [configureNullable](configure-nullable.md), метод возвращает `null|\string`.

## Особенности

Наследники с другим типом значения переопределяют метод — `IntegerField`, `FloatField`, `BooleanField`, `DateField`, `DatetimeField`, `ArrayField`, [`ObjectField`](../object-field/index.md). Например, `IntegerField` возвращает `\int`.

## Примеры

**Пример.** Код выводит тип геттера у строкового поля, строкового поля с `NULL` и целочисленного поля:

```php
<?php
use Bitrix\Main\ORM\Fields\IntegerField;
use Bitrix\Main\ORM\Fields\StringField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo (new StringField('CODE'))->getGetterTypeHint() . "\n";
echo (new StringField('NAME'))->configureNullable()->getGetterTypeHint() . "\n";
echo (new IntegerField('SORT'))->getGetterTypeHint();
```

Код выведет:

```text
\string
null|\string
\int
```

## Смотрите также

- [ScalarField::getSetterTypeHint](get-setter-type-hint.md)
- [ScalarField::configureNullable](configure-nullable.md)
