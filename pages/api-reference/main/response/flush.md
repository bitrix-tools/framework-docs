---
title: Вывести переданный текст Response::flush
description: Метод Response::flush выводит переданный текст через защищенный метод writeBody. Метод не читает тело ответа.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Response::flush` выводит переданный текст клиенту. Для этого `flush` вызывает защищенный метод `writeBody`, который в базовом классе выводит текст через `echo`.

Сигнатура метода в классе `Bitrix\Main\Response`:

```php
public function flush($text = '')
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| text | `string` | Задает текст для вывода. По умолчанию — пустая строка |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод выводит только переданный текст и не читает тело ответа. Чтобы отправить тело, вызывайте метод [send](send.md) — он передает тело в `flush`.
- Класс [HttpResponse](../http-response/index.md) переопределяет метод. Перед выводом текста метод `HttpResponse::flush` очищает все буферы вывода и отправляет статус, заголовки и cookie. Если в PHP есть функция `fastcgi_finish_request`, метод вызывает ее, и клиент не получает дальнейший вывод скрипта. Подробнее — на странице [HttpResponse](../http-response/index.md).
- Чтобы изменить способ вывода, наследник переопределяет `writeBody`. Подробнее — в разделе [Свой класс ответа](index.md#extend).

## Примеры

**Пример.** Класс `ConsoleResponse` наследует `Response` и выводит текст в квадратных скобках. Код задает тело ответа, но передает в `flush` другой текст:

```php
<?php
use Bitrix\Main\Response;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class ConsoleResponse extends Response
{
    protected function writeBody($text)
    {
        echo '[' . $text . ']';
    }
}

$response = new ConsoleResponse();
$response->setContent('Unit: kg');
$response->flush('Loading');
```

Код выведет `[Loading]`.

Метод вывел переданный текст, а не тело ответа.

## Смотрите также

- [Response::send](send.md)
- [HttpResponse](../http-response/index.md)
