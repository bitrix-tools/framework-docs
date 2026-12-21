---
title: Получить порядок типов ресурсов Package::getOrderedTypeList
description: Метод Package::getOrderedTypeList возвращает типы ресурсов WebPacker в порядке, в котором их размещают в пакете.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Package::getOrderedTypeList` возвращает типы ресурсов в порядке, принятом в пакете: сначала стили, затем языковые фразы, верстка и скрипты.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Resource\Package`:

```php
public static function getOrderedTypeList()
```

## Возвращаемое значение

Массив строк — значений констант класса `Bitrix\Main\Web\WebPacker\Resource\Asset`:

| Значение | Константа в [Asset](../asset/index.md) | Что означает |
| --- | --- | --- |
| `css` | `CSS` | Стили |
| `lang` | `LANG` | Языковые фразы |
| `layout` | `LAYOUT` | Верстка |
| `js` | `JS` | Скрипты |

Порядок в массиве совпадает с порядком, в котором ресурсы размещают в пакете: сначала стили, потом языковые фразы, верстка и скрипты.

## Особенности

Метод отдает фиксированный список и не зависит от содержимого пакета. Сам `Package` порядок не применяет: [getAssets](get-assets.md) и [toArray](to-array.md) перебирают ресурсы в порядке добавления.

## Примеры

**Пример.** Код выводит типы ресурсов в порядке пакета:

```php
<?php
use Bitrix\Main\Web\WebPacker\Resource\Package;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$types = Package::getOrderedTypeList();

echo implode(', ', $types) . PHP_EOL;

if (!in_array('js', $types, true))
{
    echo 'Тип js в списке отсутствует.' . PHP_EOL;
}
```

Код выведет:

```text
css, lang, layout, js
```

## Смотрите также

- [Package::getAssets](get-assets.md)
- [Package::toArray](to-array.md)
