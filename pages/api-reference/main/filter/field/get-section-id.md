---
title: Получить идентификатор секции Field::getSectionId
description: Метод Field::getSectionId возвращает идентификатор секции, к которой относится поле. Если секцию не задавали, метод возвращает пустую строку.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает идентификатор секции поля.

Сигнатура метода в классе `Bitrix\Main\Filter\Field`:

```php
public function getSectionId(): string
```

## Возвращаемое значение

Метод возвращает строку — идентификатор секции. Если секцию не задавали, значение равно пустой строке.

## Особенности

Секция группирует поля в интерфейсе фильтра. Идентификатор задают только методом [setSectionId](set-section-id.md): ключа `sectionId` в конструкторе нет.

В массив поля идентификатор секции попадает ключом `sectionId`, и только когда он не пустой.

## Примеры

**Пример.** У нового поля секция не задана:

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

var_dump($field->getSectionId());
```

Код выведет:

```text
string(0) ""
```

## Смотрите также

- [Field](index.md)
- [setSectionId](set-section-id.md)
- [getIconParams](get-icon-params.md)
- [toArray](to-array.md)
