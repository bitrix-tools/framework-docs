---
title: Получить подтип поля Field::getSubtype
description: Метод Field::getSubtype возвращает подтип поля или null, если подтип не задавали. Подтип уточняет тип поля и попадает в массив поля ключом subtype.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает подтип поля.

Сигнатура метода в классе `Bitrix\Main\Filter\Field`:

```php
public function getSubtype(): ?string
```

## Возвращаемое значение

Метод возвращает строку — подтип поля — или `null`, если подтип не задавали.

## Особенности

Подтип уточняет тип: например, тип `string` и подтип `email`. Класс значение не проверяет и ни с каким списком не сверяет.

В массив поля подтип попадает ключом `subtype`, и только когда значение не пустое.

## Примеры

**Пример.** У первого поля подтип не задан, у второго задан в конструкторе:

```php
<?php
use Bitrix\Main\Filter\Field;
use Bitrix\Main\Filter\Settings;
use Bitrix\Main\Filter\TabletDataProvider;
use Bitrix\Main\UserTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$provider = new TabletDataProvider(
    new Settings(['ID' => 'field_demo']),
    UserTable::getEntity(),
    ['ID', 'NAME']
);

$plain = new Field($provider, 'NAME');
var_dump($plain->getSubtype());

$typed = new Field($provider, 'EMAIL', ['subtype' => 'email']);
echo $typed->getSubtype() . PHP_EOL;
```

Код выведет:

```text
NULL
email
```

## Смотрите также

- [Field](index.md)
- [setSubtype](set-subtype.md)
- [getType](get-type.md)
- [toArray](to-array.md)
