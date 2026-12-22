---
title: Задать тело ответа Response::setContent
description: Метод Response::setContent заменяет тело ответа строкой, числом, null или объектом с методом __toString и возвращает тот же объект.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Response::setContent` заменяет тело ответа и возвращает тот же объект. Перед сохранением метод приводит значение к строке.

Сигнатура метода в классе `Bitrix\Main\Response`:

```php
public function setContent($content)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| content\* | `string`, `int`, `float`, `null` или объект с методом `__toString` | Задает тело ответа. Значение `null` задает пустую строку |

Типы в таблице описывают назначение аргумента. Сигнатура PHP не объявляет его тип.

## Возвращаемое значение

Метод возвращает текущий объект, поэтому вызовы можно объединять в цепочку.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentTypeException` | Код передал значение другого типа, например массив или `true`. Текст исключения — `The value of an argument 'content' must be of type string` |

## Особенности

- Метод заменяет прежнее тело целиком. Чтобы дописать текст, вызывайте [appendContent](append-content.md).
- Метод не отправляет ответ. Метод [send](send.md) отправляет тело, а в обычном запросе это делает метод [Application::end](../application/end.md).
- Наследник может расширить список допустимых типов — метод проверяет значение защищенным методом `checkContent`. Подробнее — в разделе [Свой класс ответа](index.md#extend).
- Передать массив в тело ответа нельзя. Чтобы вернуть данные массивом, используйте ответ [Json](../engine/response/json/index.md).

## Примеры

**Пример.** Код задает тело ответа, а затем пробует передать массив:

```php
<?php
use Bitrix\Main\ArgumentTypeException;
use Bitrix\Main\HttpResponse;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$response = new HttpResponse();

echo $response->setContent('Unit: kg')->getContent() . PHP_EOL;

try
{
    $response->setContent(['unit' => 'kg']);
}
catch (ArgumentTypeException $exception)
{
    echo $exception->getMessage();
}
```

Код выведет:

```text
Unit: kg
The value of an argument 'content' must be of type string
```

## Смотрите также

- [Response::appendContent](append-content.md)
- [Response::getContent](get-content.md)
- [Запрос и ответ](../../../framework/request-response.md#response-content)
