---
title: Получить значение атрибута ItemAttributes::getAttribute
description: Метод ItemAttributes::getAttribute возвращает значение атрибута по полному имени или null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ItemAttributes::getAttribute` возвращает значение одного атрибута по полному имени. Метод нужен для атрибутов без отдельного метода чтения, например для адреса файла `data-src` или заголовка `data-title`.

Сигнатура метода в классе `Bitrix\Main\UI\Viewer\ItemAttributes`:

```php
public function getAttribute($name)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Задает полное имя атрибута вместе с приставкой `data-` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает значение в том виде, в котором его сохранил объект, или `null`, если атрибута нет. Если адрес файла передали объектом `Uri`, для `data-src` метод вернет этот же объект, а не строку.

## Особенности

- Для атрибута со значением `null` метод тоже вернет `null`. Чтобы отличить такой атрибут от отсутствующего, проверьте массив из метода [getAttributes](get-attributes.md).
- Метод возвращает заголовок, группу и имя JS-класса экранированными, потому что сеттеры экранируют эти значения.
- Источники и действия читайте методами [getSources](get-sources.md) и [getActions](get-actions.md).

## Примеры

**Пример.** Код читает адрес файла и атрибут, который не задавали:

```php
<?php
use Bitrix\Main\UI\Viewer\ItemAttributes;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$attributes = ItemAttributes::buildAsUnknownType(new Uri('/files/15/?mode=view'));

$source = $attributes->getAttribute('data-src');
echo get_class($source) . ' ' . $source . PHP_EOL;

var_dump($attributes->getAttribute('data-title'));
```

Код выведет `Bitrix\Main\Web\Uri /files/15/?mode=view` и `NULL`.

## Смотрите также

- [ItemAttributes::getAttributes](get-attributes.md)
- [ItemAttributes::issetAttribute](isset-attribute.md)
- [ItemAttributes::setAttribute](set-attribute.md)
- [Uri](../../../web/uri/index.md)
