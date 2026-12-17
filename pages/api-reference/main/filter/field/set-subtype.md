---
title: Установить подтип поля Field::setSubtype
description: Метод Field::setSubtype задает подтип поля или сбрасывает его значением null. Пустой подтип в массив поля не попадает.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод устанавливает подтип поля.

Сигнатура метода в классе `Bitrix\Main\Filter\Field`:

```php
public function setSubtype(?string $subtype): void
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| subtype | `string` | Новый подтип поля. `null` сбрасывает подтип |

Параметр необязательный: `null` — допустимое значение и означает, что подтипа у поля нет.

## Возвращаемое значение

Метод не возвращает значение.

## Особенности

Аргумент типизирован как `?string`, поэтому передать можно строку или `null`, но не число. Пустая строка сохраняется как значение, однако в массив поля не попадает: [toArray](to-array.md) проверяет подтип на непустоту.

## Примеры

**Пример.** Подтип задан, затем сброшен:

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
$field = new Field($provider, 'EMAIL');

$field->setSubtype('email');
echo $field->getSubtype() . PHP_EOL;

$field->setSubtype(null);
var_dump($field->getSubtype());
```

Код выведет:

```text
email
NULL
```

## Смотрите также

- [Field](index.md)
- [getSubtype](get-subtype.md)
- [setType](set-type.md)
- [toArray](to-array.md)
