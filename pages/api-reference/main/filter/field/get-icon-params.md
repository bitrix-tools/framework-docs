---
title: Получить параметры значка Field::getIconParams
description: Метод Field::getIconParams возвращает массив параметров значка поля. Значок задают методом setIconParams, по умолчанию массив пуст.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает параметры значка поля.

Сигнатура метода в классе `Bitrix\Main\Filter\Field`:

```php
public function getIconParams(): array
```

## Возвращаемое значение

Метод возвращает массив параметров значка. По умолчанию массив пуст.

## Особенности

Класс не проверяет ключи массива: он хранит то, что передали в [setIconParams](set-icon-params.md). Ключи задает код, который рисует значок.

В массив поля параметры попадают ключом `icon`, и только когда массив не пуст.

## Примеры

**Пример.** Сначала массив пуст, затем заданы адрес и подсказка значка:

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

var_dump($field->getIconParams());

$field->setIconParams(['url' => '/images/user.svg', 'title' => 'User']);
echo json_encode($field->getIconParams(), JSON_UNESCAPED_UNICODE) . PHP_EOL;
```

Код выведет:

```text
array(0) {
}
{"url":"\/images\/user.svg","title":"User"}
```

## Смотрите также

- [Field](index.md)
- [setIconParams](set-icon-params.md)
- [getSectionId](get-section-id.md)
- [toArray](to-array.md)
