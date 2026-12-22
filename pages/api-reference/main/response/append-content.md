---
title: Добавить текст в тело ответа Response::appendContent
description: Метод Response::appendContent приводит значение к строке, добавляет его в конец тела ответа и возвращает тот же объект.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Response::appendContent` добавляет текст в конец тела ответа и возвращает тот же объект. Перед добавлением метод приводит значение к строке.

Сигнатура метода в классе `Bitrix\Main\Response`:

```php
public function appendContent($content)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| content\* | `string`, `int`, `float`, `null` или объект с методом `__toString` | Задает текст, который метод добавит в конец тела. Значение `null` ничего не добавляет |

Типы в таблице описывают назначение аргумента. Сигнатура PHP не объявляет его тип.

## Возвращаемое значение

Метод возвращает текущий объект, поэтому вызовы можно объединять в цепочку.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentTypeException` | Код передал значение другого типа, например массив или `true`. Текст исключения — `The value of an argument 'content' must be of type string` |

## Особенности

- Если тело еще не задано, метод создает его из переданного текста.
- Метод не добавляет разделитель между частями.
- Метод [Application::end](../application/end.md) без аргумента `response` собирает содержимое буферов вывода и добавляет его в ответ этим методом.

## Примеры

**Пример.** Код собирает тело ответа из трех частей — строки, числа и объекта с методом `__toString`:

```php
<?php
use Bitrix\Main\HttpResponse;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$unit = new class
{
    public function __toString(): string
    {
        return ' kg';
    }
};

$response = new HttpResponse();
$response
    ->appendContent('Weight: ')
    ->appendContent(2.5)
    ->appendContent($unit)
;

echo $response->getContent();
```

Код выведет `Weight: 2.5 kg`.

## Смотрите также

- [Response::setContent](set-content.md)
- [Response::getContent](get-content.md)
