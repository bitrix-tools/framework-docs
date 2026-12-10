---
title: Получить адрес целиком Uri::getUri
description: Метод Uri::getUri собирает адрес из частей вместе с фрагментом.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

**Доступно с версии:** 15.5.10

{% endnote %}

Метод `Uri::getUri` собирает адрес из частей вместе с фрагментом после `#`. Приведение объекта к строке и [jsonSerialize](json-serialize.md) возвращают то же значение.

Сигнатура метода в классе `Bitrix\Main\Web\Uri`:

```php
public function getUri()
```

## Возвращаемое значение

Метод возвращает строку.

## Особенности

Метод не выводит стандартный порт схемы — 80 для `http`, 443 для `https` и 21 для `ftp`. Любой другой заданный порт метод выводит для любой схемы. Например, `ftp://example.com:2121/` останется `ftp://example.com:2121/`, а `ftp://example.com:21/` станет `ftp://example.com/`.

До версии 26.1200.0 метод выводил порт только для схем `http` и `https`. Для других схем порт в строку не попадал, и `ftp://example.com:2121/` становился `ftp://example.com/`.

## Примеры

**Пример.** Код меняет параметр и собирает адрес:

```php
<?php
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$uri = new Uri('https://example.com:443/units/?page=2#top');
$uri->addParams(['page' => 3]);

echo $uri->getUri();
```

Код выведет `https://example.com/units/?page=3#top`.

## Смотрите также

- [Uri::getLocator](get-locator.md)
- [Uri::getPathQuery](get-path-query.md)
