---
title: Преобразовать адрес в URI HtmlBuilder::encodeUrl
description: "Метод HtmlBuilder::encodeUrl добавляет схему http:// к адресу без схемы, кроме callto:, mailto: и путей от корня, и возвращает URI через Bitrix\Main\Web\Uri::getUri."
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HtmlBuilder::encodeUrl` дополняет адрес схемой, если ее нет, и возвращает URI через `Bitrix\Main\Web\Uri::getUri`.

Адрес со схемой `http://` метод не меняет. Путь от корня сайта, адреса `callto:` и `mailto:` метод тоже оставляет без схемы.

Сигнатура метода в классе `Bitrix\Main\UserField\HtmlBuilder`:

```php
public function encodeUrl(?string $url): string
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| url\* | `?string` | Задает адрес. Метод проверяет его регулярным выражением и при необходимости добавляет `http://` |

## Возвращаемое значение

Возвращает строку URI. Схему `http://` метод добавляет, если адрес не начинается с `callto:`, `mailto:`, `/` или схемы вида `xxx://`.

## Особенности

- Метод не кодирует путь и параметры: `Bitrix\Main\Web\Uri` возвращает разобранный путь как есть. Пробелы и кириллица остаются в URI без процентного кодирования.
- Адрес без пути получает косую черту в конце: у `example.ru` в URI появляется `/`.

## Примеры

**Пример.** Код преобразует адреса из разных случаев:

```php
<?php
use Bitrix\Main\UserField\HtmlBuilder;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$htmlBuilder = new HtmlBuilder('string');

$urls = [
    'example.ru',
    'mailto:a@b.c',
    '/path',
    'пример.рф/страница тест',
];

foreach ($urls as $url)
{
    echo $htmlBuilder->encodeUrl($url) . PHP_EOL;
}
```

Код выведет:

```text
http://example.ru/
mailto:a@b.c
/path
http://пример.рф/страница тест
```

## Смотрите также

- [Обзор класса](index.md)
