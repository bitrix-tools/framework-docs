---
title: Part — одна MIME-часть письма
description: Класс Bitrix\Main\Mail\Part хранит заголовки и тело одной MIME-части письма, собирает из них строку, а объединяет части класс Multipart.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Mail`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Part` описывает одну MIME-часть письма, то есть набор заголовков и тело. Экземпляр собирают цепочкой вызовов [addHeader](add-header.md), [setBody](set-body.md) и [setEol](set-eol.md), а строку части возвращает [toString](to-string.md).

Из частей складывается MIME-структура письма. Метод [setBody](../mail/set-body.md) класса `Mail` создает части для текстовой и HTML-версии письма, метод [setAttachment](../mail/set-attachment.md) создает части вложений, а класс [Multipart](../multipart/index.md) объединяет части в `multipart/mixed`, `multipart/alternative` и `multipart/related`.

К классу приходят редко. Часть сама письмо не отправляет, отправкой занимается [Mail](../mail/index.md). Класс нужен, когда собирают MIME-структуру вручную или разбирают готовую часть.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает часть с переводом строки из `Mail::getMailEol` | |
| [getEol](get-eol.md) | Возвращает перевод строки части | |
| [setEol](set-eol.md) | Задает перевод строки части | |
| [addHeader](add-header.md) | Добавляет заголовок или заменяет заголовок с тем же именем | |
| [setHeaders](set-headers.md) | Заменяет все заголовки части | |
| [getHeaders](get-headers.md) | Возвращает все заголовки массивом | |
| [getHeader](get-header.md) | Возвращает значение заголовка по имени | |
| [setBody](set-body.md) | Задает тело части | |
| [getBody](get-body.md) | Возвращает тело части | |
| [toStringBody](to-string-body.md) | Кодирует тело и добавляет переводы строки в конце | |
| [toStringHeaders](to-string-headers.md) | Собирает заголовки строкой | |
| [toString](to-string.md) | Собирает заголовки и тело в строку части | |
| [__toString](to-string-magic.md) | Возвращает строку части при преобразовании объекта к строке | |

## Особенности

Заголовки часть хранит в массиве, где ключ — имя заголовка. Имена сравниваются с учетом регистра, поэтому [getHeader](get-header.md) с другим регистром возвращает `null`, а [addHeader](add-header.md) с другим регистром добавляет второй заголовок.

Перевод строки часть получает при создании из `Mail::getMailEol`. На PHP 8 и выше это `\r\n`, а метод [setEol](set-eol.md) заменяет его своим значением.

Тело часть хранит как передали, без кодирования. Кодирование по заголовку `Content-Transfer-Encoding` выполняет [toStringBody](to-string-body.md) при сборке строки.

## Примеры

**Пример.** Код создает часть и читает ее заголовок и тело по отдельности:

```php
<?php
use Bitrix\Main\Mail\Part;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$part = (new Part())
    ->addHeader('Content-Type', 'text/plain; charset=UTF-8')
    ->setBody('Заказ №42 принят');

var_dump($part->getHeader('Content-Type'));
var_dump($part->getBody());
```

Код выведет:

```text
string(25) "text/plain; charset=UTF-8"
string(29) "Заказ №42 принят"
```

## Смотрите также

- [Mail](../mail/index.md)
- [Multipart](../multipart/index.md)
- [Mail::setBody](../mail/set-body.md)
- [Mail::setAttachment](../mail/set-attachment.md)
