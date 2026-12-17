---
title: Установить идентификатор секции Field::setSectionId
description: Метод Field::setSectionId задает секцию поля. Непустой идентификатор попадает в массив поля ключом sectionId, пустая строка убирает ключ.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод задает идентификатор секции поля.

Сигнатура метода в классе `Bitrix\Main\Filter\Field`:

```php
public function setSectionId(string $sectionId): void
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| sectionId\* | `string` | Идентификатор секции. Пустая строка означает, что секции у поля нет |

## Возвращаемое значение

Метод не возвращает значение.

## Особенности

Аргумент типизирован строкой, поэтому `null` передать нельзя. Чтобы убрать секцию, передают пустую строку: тогда ключ `sectionId` в массив поля не попадает.

## Примеры

**Пример.** Секция задана, затем снята пустой строкой:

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
$field = new Field($provider, 'NAME', ['name' => 'Name']);

$field->setSectionId('main');
echo $field->getSectionId() . PHP_EOL;

$field->setSectionId('');
var_dump($field->getSectionId());
```

Код выведет:

```text
main
string(0) ""
```

## Смотрите также

- [Field](index.md)
- [getSectionId](get-section-id.md)
- [setIconParams](set-icon-params.md)
- [toArray](to-array.md)
