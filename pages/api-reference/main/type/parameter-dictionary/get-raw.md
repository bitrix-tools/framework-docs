---
title: Получить значение до фильтра ParameterDictionary::getRaw
description: Метод ParameterDictionary::getRaw возвращает значение параметра до первого фильтра запроса. Если фильтр не применяли, метод возвращает текущее значение.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ParameterDictionary::getRaw` возвращает значение параметра до первого фильтра [Request::addFilter](../../request/add-filter.md) или `Server::addFilter`. Если фильтр еще не заменял значения этого словаря, метод возвращает текущее значение, как [Dictionary::get](../dictionary/get.md).

Сигнатура метода в классе `Bitrix\Main\Type\ParameterDictionary`:

```php
public function getRaw($name)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Задает имя параметра |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает значение параметра — строку, массив или другое значение, которое хранил словарь до первого фильтра. Если параметра нет, метод возвращает `null`. По результату `null` нельзя отличить отсутствующий параметр от параметра со значением `null`.

## Особенности

Словарь запоминает значения при первом фильтре. После второго фильтра `getRaw` по-прежнему возвращает значения до первого.

Если фильтр запроса вернул cookie, [HttpRequest](../../http-request/index.md) создает словарь [getCookieList](../../http-request/get-cookie-list.md) заново из отфильтрованных cookie. Метод `getRaw` такого словаря возвращает отфильтрованное значение. Исходные cookie возвращает словарь [getCookieRawList](../../http-request/get-cookie-raw-list.md): в нем полные имена и нерасшифрованные значения.

## Примеры

**Пример.** Фильтр убирает пробелы по краям значений. Код читает параметр строки запроса после фильтра и до него:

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

$queryList = $request->getQueryList();

var_dump($queryList->get('unit'), $queryList->getRaw('unit'));
```

Метод `get` вернет `string(2) "kg"`, метод `getRaw` — `string(4) " kg "`.

## Смотрите также

- [ParameterDictionary::toArrayRaw](to-array-raw.md)
- [Request::addFilter](../../request/add-filter.md)
- [HttpRequest::getQuery](../../http-request/get-query.md)
