---
title: Задать адрес ресурса Asset::setUri
description: Метод Asset::setUri записывает адрес ресурса как есть и возвращает текущий объект.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Asset::setUri` задает адрес ресурса. Заданный адрес заменяет тот, что метод [getUri](get-uri.md) собрал бы из пути.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Resource\Asset`:

```php
public function setUri($uri)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| uri\* | `string`<br>`null` | Адрес ресурса |

## Возвращаемое значение

Текущий объект ресурса — для цепочки вызовов.

## Особенности

- Адрес сохраняется как есть: метод не проверяет схему, домен и не кодирует символы.
- Пустое значение снимает заданный адрес: [getUri](get-uri.md) снова собирает адрес из пути, а без пути возвращает `null`.
- Метод не связан с файлом: путь и адрес хранятся отдельно.
- Так задают адрес ресурса, который лежит на другом домене или отдается скриптом.

## Примеры

**Пример.** Код задает адрес, снимает его и проверяет, что ресурс без пути адреса не имеет:

```php
<?php
use Bitrix\Main\Web\WebPacker\Resource\JsAsset;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$asset = (new JsAsset())->setUri('https://example.ru/demo.js');
echo $asset->getUri() . PHP_EOL;

$asset->setUri(null);
var_dump($asset->getUri());
```

Код выведет:

```text
https://example.ru/demo.js
NULL
```

## Смотрите также

- [Asset::getUri](get-uri.md)
- [Asset::setPath](set-path.md)
