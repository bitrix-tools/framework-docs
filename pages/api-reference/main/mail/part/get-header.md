---
title: Получить заголовок по имени методом Part::getHeader
description: Метод Part::getHeader возвращает значение заголовка по имени с учетом регистра, а для неизвестного имени возвращает null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Part::getHeader` возвращает значение заголовка по имени. Если заголовка с таким именем нет, метод возвращает `null`.

Сигнатура метода в классе `Bitrix\Main\Mail\Part`:

```php
public function getHeader($name)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Задает имя заголовка. Имя сравнивается с ключами массива заголовков |

## Возвращаемое значение

Метод возвращает значение заголовка, а для неизвестного имени — `null`.

## Особенности

Имя метод сравнивает с учетом регистра. Запрос `content-type` не находит заголовок `Content-Type` и возвращает `null`.

Тело части метод не читает. Для тела есть [getBody](get-body.md).

## Примеры

**Пример.** Код запрашивает заголовок в том же регистре, в другом регистре и несуществующий:

```php
<?php
use Bitrix\Main\Mail\Part;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$part = (new Part())->addHeader('Content-Type', 'text/plain; charset=UTF-8');

var_dump($part->getHeader('Content-Type'));
var_dump($part->getHeader('content-type'));
var_dump($part->getHeader('X-Demo'));
```

Код выведет:

```text
string(25) "text/plain; charset=UTF-8"
NULL
NULL
```

## Смотрите также

- [addHeader](add-header.md)
- [getHeaders](get-headers.md)
- [getBody](get-body.md)
