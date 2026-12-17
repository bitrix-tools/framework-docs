---
title: Получить идентификатор поля Field::getId
description: Метод Field::getId возвращает идентификатор поля — значение, которое передали в конструктор вторым аргументом. Он же становится ключом id в массиве поля.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает идентификатор поля.

Сигнатура метода в классе `Bitrix\Main\Filter\Field`:

```php
public function getId()
```

## Возвращаемое значение

Метод возвращает идентификатор поля — то значение, которое получил конструктор вторым аргументом.

## Особенности

Идентификатор поля — ключ массива, который вернул [DataProvider::prepareFields](../data-provider/prepare-fields.md). По нему фильтр находит поле в методе [Filter::getField](../filter/get-field.md).

Идентификатор можно изменить методом [setID](set-id.md). Остальные методы поля идентификатор не меняют.

## Примеры

**Пример.** Поле создано с идентификатором `NAME`, метод возвращает его же:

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

echo $field->getId() . PHP_EOL;
```

Код выведет:

```text
NAME
```

## Смотрите также

- [Field](index.md)
- [setID](set-id.md)
- [getName](get-name.md)
- [Filter::getField](../filter/get-field.md)
