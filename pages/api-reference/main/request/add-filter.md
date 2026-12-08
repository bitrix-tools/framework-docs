---
title: Применить фильтр к параметрам Request::addFilter
description: Метод Request::addFilter передает параметры запроса фильтру IRequestFilter и заменяет их результатом, исходные значения остаются доступны через getRaw.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Request::addFilter` передает параметры запроса фильтру и заменяет их массивом, который вернул фильтр. Исходные значения остаются доступны через методы `getRaw` и `toArrayRaw`.

Сигнатура метода в классе `Bitrix\Main\Request`:

```php
public function addFilter(Type\IRequestFilter $filter)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| filter\* | `Bitrix\Main\Type\IRequestFilter` | Задает фильтр. Метод фильтра `filter(array $values)` получает массив параметров и возвращает новый массив |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Если фильтр вернул пустой массив или `null`, параметры запроса не меняются.
- Метод запоминает исходные значения при первом фильтре. После второго фильтра `getRaw` по-прежнему возвращает значения до первого.
- Класс [HttpRequest](../http-request/index.md) переопределяет метод. После фильтрации параметров он вызывает фильтр второй раз с массивом из ключей `get`, `post`, `files`, `cookie` и `json`. Фильтр для `HttpRequest` должен обрабатывать оба вида массива.

## Примеры

**Пример.** Фильтр убирает пробелы по краям строковых значений. Функция `array_walk_recursive` обходит вложенные массивы, поэтому фильтр работает и при втором вызове из `HttpRequest`:

```php
<?php
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Server;
use Bitrix\Main\Type\IRequestFilter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$trimFilter = new class implements IRequestFilter
{
    public function filter(array $values)
    {
        array_walk_recursive($values, function (&$value)
        {
            if (is_string($value))
            {
                $value = trim($value);
            }
        });

        return $values;
    }
};

$request = new HttpRequest(new Server($_SERVER), ['unit' => ' kg '], [], [], []);
$request->addFilter($trimFilter);

var_dump($request->get('unit'), $request->getRaw('unit'), $request->getQuery('unit'));
```

Код выведет `string(2) "kg"`, `string(4) " kg "` и `string(2) "kg"`.

## Смотрите также

- [HttpRequest](../http-request/index.md)
- [Context::getRequest](../context/get-request.md)
