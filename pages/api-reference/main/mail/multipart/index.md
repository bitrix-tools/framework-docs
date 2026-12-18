---
title: Multipart — составная часть письма
description: Класс Bitrix\Main\Mail\Multipart собирает MIME-часть письма из нескольких частей Part и разделяет их случайным разделителем. Класс Mail строит из объектов Multipart структуру письма с вложениями, текстовой и HTML-версиями.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Mail`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Multipart` собирает MIME-часть письма из нескольких частей [Part](../part/index.md). Его применяют, когда тело письма состоит из текстовой версии, HTML-версии и вложений. Метод [toStringBody](to-string-body.md) возвращает готовое тело с разделителями между частями.

К классу приходят, когда тело письма собирают вручную или проверяют структуру, которую строит [Mail](../mail/index.md). Отправку письма выполняет [Mail::send](../mail/send.md).

## Как устроено письмо

Письмо из [Mail](../mail/index.md) — вложенная структура из объектов `Multipart` и [Part](../part/index.md). Внешняя часть письма имеет тип `multipart/mixed` и объединяет тело и вложения. Внутри нее лежит часть `multipart/alternative` с текстовой и HTML-версиями, если текстовая версия включена. HTML-версию со встроенными картинками `Mail` помещает во вложенную часть `multipart/related`.

Вложения `Mail` добавляет во внешнюю часть `mixed`, а картинки из HTML-версии — во вложенную часть `related`.

Структуру письма `Mail` собирает в методе [setBody](../mail/set-body.md). Параметры письма описаны на странице [Mail](../mail/index.md).

## Константы

| Константа | Значение | Назначение |
| --- | --- | --- |
| MIXED | `multipart/mixed` | Письмо с вложениями, внешняя часть структуры |
| ALTERNATIVE | `multipart/alternative` | Текстовая и HTML-версии одного письма |
| RELATED | `multipart/related` | HTML-версия со встроенными картинками |

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает часть с типом `multipart/mixed` и уникальным разделителем | |
| [setEol](set-eol.md) | Задает перевод строки части и всем вложенным частям | |
| [setContentType](set-content-type.md) | Записывает заголовок `Content-Type` с разделителем | |
| [addPart](add-part.md) | Добавляет часть в список вложенных частей | |
| [toStringHeaders](to-string-headers.md) | Возвращает заголовки части или единственной вложенной части | |
| [toStringBody](to-string-body.md) | Возвращает тело с разделителями между частями | |

## Унаследованные методы

Остальные методы класс наследует от [Part](../part/index.md). Методы `setEol`, `toStringHeaders` и `toStringBody` класс переопределяет, их страницы есть в таблице выше.

| Метод | Описание |
| --- | --- |
| [getEol](../part/get-eol.md) | Возвращает перевод строки части |
| [addHeader](../part/add-header.md) | Добавляет заголовок |
| [setHeaders](../part/set-headers.md) | Заменяет все заголовки |
| [getHeaders](../part/get-headers.md) | Возвращает все заголовки |
| [getHeader](../part/get-header.md) | Возвращает заголовок по имени |
| [setBody](../part/set-body.md) | Записывает тело части |
| [getBody](../part/get-body.md) | Возвращает тело части |
| [toString](../part/to-string.md) | Собирает заголовки и тело части строкой |

## Формат разделителя

Разделитель собирает защищенный метод `getBoundary`. Он состоит из семи дефисов, префикса типа и уникальной строки объекта. Для типа `MIXED` префикс — `mix`, для `ALTERNATIVE` — `alt`, для остальных типов префикс пустой. Уникальную строку конструктор берет из первых десяти символов результата `uniqid`, которому передано случайное число от 100 до 999. Поэтому у каждого объекта свой разделитель.

В теле каждая вложенная часть начинается строкой `--<разделитель>`, а тело заканчивается строкой `--<разделитель>--`.

## Примеры

**Пример.** Код собирает часть `multipart/alternative` из текстовой и HTML-частей и выводит заголовки и тело. В выводе разделитель заменен меткой `[boundary]`.

```php
<?php
use Bitrix\Main\Mail\Multipart;
use Bitrix\Main\Mail\Part;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$alternative = (new Multipart())
    ->setContentType('multipart/alternative')
    ->setEol("\n");

$alternative->addPart(
    (new Part())
        ->addHeader('Content-Type', 'text/plain; charset=UTF-8')
        ->setBody('Заказ №42 принят')
);
$alternative->addPart(
    (new Part())
        ->addHeader('Content-Type', 'text/html; charset=UTF-8')
        ->setBody('<p>Заказ №42 принят</p>')
);

preg_match('/boundary="([^"]+)"/', $alternative->getHeader('Content-Type'), $match);
$boundary = $match[1];

echo str_replace($boundary, '[boundary]', $alternative->toStringHeaders());
echo str_replace($boundary, '[boundary]', $alternative->toStringBody());
```

Код выведет:

```text
Content-Type: multipart/alternative; boundary="[boundary]"
--[boundary]
Content-Type: text/plain; charset=UTF-8

Заказ №42 принят


--[boundary]
Content-Type: text/html; charset=UTF-8

<p>Заказ №42 принят</p>


--[boundary]--
```

## Смотрите также

- [Mail](../mail/index.md)
- [Part](../part/index.md)
- [Mail::setBody](../mail/set-body.md)
- [Почта](../../../../cms-basics/mail.md)
