---
title: Установить параметры значка Field::setIconParams
description: Метод Field::setIconParams задает параметры значка поля. Непустой массив попадает в массив поля ключом icon, пустой массив убирает ключ.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод задает параметры значка поля.

Сигнатура метода в классе `Bitrix\Main\Filter\Field`:

```php
public function setIconParams(array $iconParams): void
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| iconParams\* | `array` | Параметры значка. Пустой массив означает, что значка у поля нет |

## Возвращаемое значение

Метод не возвращает значение.

## Особенности

Метод заменяет массив целиком: параметры, которых нет в новом массиве, теряются.

Чтобы убрать значок, передают пустой массив — тогда ключ `icon` в массив поля не попадает.

## Примеры

**Пример.** Значок задан, затем снят пустым массивом:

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

$field->setIconParams(['url' => '/images/user.svg', 'title' => 'User']);
echo json_encode($field->getIconParams(), JSON_UNESCAPED_UNICODE) . PHP_EOL;

$field->setIconParams([]);
var_dump($field->getIconParams());
```

Код выведет:

```text
{"url":"\/images\/user.svg","title":"User"}
array(0) {
}
```

## Смотрите также

- [Field](index.md)
- [getIconParams](get-icon-params.md)
- [setSectionId](set-section-id.md)
- [toArray](to-array.md)
