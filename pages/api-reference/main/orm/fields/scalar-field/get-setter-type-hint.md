---
title: Получить тип значения сеттера ScalarField::getSetterTypeHint
description: Метод ScalarField::getSetterTypeHint возвращает тип значения, который принимает сеттер поля у объекта ORM. Тип нужен для аннотаций классов ORM.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ScalarField::getSetterTypeHint` возвращает тип значения, который принимает сеттер поля у объекта ORM, например `setName` для поля `NAME`. Метод возвращает тип строкой для PHPDoc. Генератор [аннотаций ORM](../../../../../orm/annotations.md) подставляет этот тип в описание сеттеров `@method`.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\ScalarField`:

```php
public function getSetterTypeHint()
```

## Возвращаемое значение

Метод возвращает строку `\string`. Если поле допускает `NULL` после вызова [configureNullable](configure-nullable.md), метод возвращает `null|\string`.

## Особенности

Наследники с другим типом значения переопределяют метод — `IntegerField`, `FloatField`, `BooleanField`, `DateField`, `DatetimeField`, `ArrayField`, [`ObjectField`](../object-field/index.md).

## Примеры

**Пример.** Код выводит тип сеттера у строкового поля до и после вызова `configureNullable`:

```php
<?php
use Bitrix\Main\ORM\Fields\StringField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field = new StringField('NAME');
echo $field->getSetterTypeHint() . "\n";

$field->configureNullable();
echo $field->getSetterTypeHint();
```

Код выведет:

```text
\string
null|\string
```

## Смотрите также

- [ScalarField::getGetterTypeHint](get-getter-type-hint.md)
- [ScalarField::configureNullable](configure-nullable.md)
