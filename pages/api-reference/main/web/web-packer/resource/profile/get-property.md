---
title: Получить свойство модуля Profile::getProperty
description: Метод Profile::getProperty возвращает значение свойства по коду или null, если свойства нет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Profile::getProperty` возвращает значение свойства модуля по коду.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Resource\Profile`:

```php
public function getProperty($code)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| code\* | `string` | Код свойства |

## Возвращаемое значение

Значение свойства в том виде, в каком его записал [setProperty](set-property.md). Если свойства с таким кодом нет — `null`.

## Особенности

- Отличить отсутствующее свойство от свойства со значением `null` нельзя: метод возвращает `null` в обоих случаях, а значение `null` метод [setProperty](set-property.md) и не записывает.
- Код сравнивается строго: регистр важен.
- Метод не читает опции расширения: он смотрит только в профиль.

## Примеры

**Пример.** Код читает заданное свойство и свойство, которого нет:

```php
<?php
use Bitrix\Main\Web\WebPacker\Resource\Profile;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$profile = (new Profile())->setProperty('color', 'red');

var_dump($profile->getProperty('color'));
var_dump($profile->getProperty('nope'));
```

Код выведет:

```text
string(3) "red"
NULL
```

## Смотрите также

- [Profile::setProperty](set-property.md)
- [Profile::getProperties](get-properties.md)
