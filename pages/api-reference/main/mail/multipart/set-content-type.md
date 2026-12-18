---
title: Задать тип содержимого Multipart::setContentType
description: Метод Multipart::setContentType записывает заголовок Content-Type с типом и параметром boundary. Префикс разделителя зависит от типа.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Multipart::setContentType` записывает заголовок `Content-Type`. В значении заголовка стоит тип и параметр `boundary` с разделителем. Разделитель метод собирает по переданному типу.

Сигнатура метода в классе `Bitrix\Main\Mail\Multipart`:

```php
public function setContentType($type)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| type\* | `string` | Тип содержимого, например `multipart/mixed`, `multipart/alternative` или `multipart/related`. Константы класса — `MIXED`, `ALTERNATIVE`, `RELATED` |

## Возвращаемое значение

Метод возвращает объект `Multipart`, поэтому вызов можно продолжить другим методом.

## Особенности

Метод заменяет заголовок `Content-Type`, если он уже записан. Конструктор записывает тип `multipart/mixed`, поэтому вызов с другим типом меняет значение заголовка.

Для типа `MIXED` разделитель получает префикс `mix`, для `ALTERNATIVE` — `alt`. Любой другой тип дает разделитель без префикса. Уникальная часть разделителя при смене типа не меняется, ее задает конструктор.

## Примеры

**Пример.** Код задает тип `multipart/alternative` и выводит заголовок и начало разделителя. В выводе разделитель заменен меткой `[boundary]`.

```php
<?php
use Bitrix\Main\Mail\Multipart;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$multipart = new Multipart();
$multipart->setContentType('multipart/alternative');

preg_match('/boundary="([^"]+)"/', $multipart->getHeader('Content-Type'), $match);

echo str_replace($match[1], '[boundary]', $multipart->getHeader('Content-Type')), PHP_EOL;
echo 'Префикс разделителя: ', substr($match[1], 0, 10);
```

Код выведет:

```text
multipart/alternative; boundary="[boundary]"
Префикс разделителя: -------alt
```

## Смотрите также

- [Multipart::__construct](construct.md)
- [Multipart::toStringHeaders](to-string-headers.md)
- [Part::getHeader](../part/get-header.md)
