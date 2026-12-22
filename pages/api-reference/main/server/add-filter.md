---
title: Применить фильтр к данным сервера Server::addFilter
description: Метод Server::addFilter передает данные сервера фильтру IRequestFilter и заменяет их результатом. Исходные значения остаются доступны через getRaw.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Server::addFilter` передает данные сервера фильтру и заменяет их массивом, который вернул фильтр. Исходные значения остаются доступны через методы [getRaw](../type/parameter-dictionary/get-raw.md) и [toArrayRaw](../type/parameter-dictionary/to-array-raw.md).

Метод работает так же, как [Request::addFilter](../request/add-filter.md) для параметров запроса.

Сигнатура метода в классе `Bitrix\Main\Server`:

```php
public function addFilter(Type\IRequestFilter $filter)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| filter\* | [Bitrix\Main\Type\IRequestFilter](../type/i-request-filter/index.md) | Задает фильтр. Метод фильтра `filter(array $values)` получает массив данных сервера и возвращает новый массив |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Если фильтр вернул пустой массив или `null`, метод не меняет данные сервера.
- Метод запоминает исходные значения при первом фильтре. После второго фильтра `getRaw` по-прежнему возвращает значения до первого.
- Метод меняет только объект. Массив `$_SERVER` остается прежним.

## Примеры

**Пример.** Фильтр убирает пробелы по краям строковых значений:

```php
<?php
use Bitrix\Main\Server;
use Bitrix\Main\Type\IRequestFilter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$trimFilter = new class implements IRequestFilter
{
    public function filter(array $values)
    {
        foreach ($values as $key => $value)
        {
            if (is_string($value))
            {
                $values[$key] = trim($value);
            }
        }

        return $values;
    }
};

$server = new Server(['HTTP_USER_AGENT' => ' ExampleClient/1.0 ']);
$server->addFilter($trimFilter);

var_dump($server->getUserAgent(), $server->getRaw('HTTP_USER_AGENT'));
```

Код выведет:

```text
string(17) "ExampleClient/1.0"
string(19) " ExampleClient/1.0 "
```

## Смотрите также

- [Request::addFilter](../request/add-filter.md)
- [ParameterDictionary::getRaw](../type/parameter-dictionary/get-raw.md)
- [IRequestFilter](../type/i-request-filter/index.md)
