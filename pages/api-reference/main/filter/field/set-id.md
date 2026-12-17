---
title: Установить идентификатор поля Field::setID
description: Метод Field::setID меняет идентификатор поля. Новое значение возвращает getId и записывает в массив поля ключ id.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод устанавливает идентификатор поля.

Сигнатура метода в классе `Bitrix\Main\Filter\Field`:

```php
public function setID($id)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| id\* | `string` | Новый идентификатор поля |

## Возвращаемое значение

Метод не возвращает значение.

## Особенности

Метод меняет только свойство объекта и ничего не переименовывает в провайдере. Ключ поля в массиве [DataProvider::prepareFields](../data-provider/prepare-fields.md) останется прежним.

Если поменять идентификатор у частичного поля, провайдер получит в `prepareFieldData` уже новое значение — при следующем вызове [assemble](assemble.md).

## Примеры

**Пример.** Поле создано с идентификатором `NAME`, затем идентификатор заменен:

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

$field->setID('LOGIN');
echo $field->getId() . PHP_EOL;
```

Код выведет:

```text
LOGIN
```

## Смотрите также

- [Field](index.md)
- [getId](get-id.md)
- [setName](set-name.md)
- [DataProvider::prepareFields](../data-provider/prepare-fields.md)
