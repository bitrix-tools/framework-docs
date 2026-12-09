---
title: Получить массив до фильтра ParameterDictionary::toArrayRaw
description: Метод ParameterDictionary::toArrayRaw возвращает массив параметров до первого фильтра запроса или null, если фильтр не применяли.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ParameterDictionary::toArrayRaw` возвращает массив параметров до первого фильтра [Request::addFilter](../../request/add-filter.md) или `Server::addFilter`.

Сигнатура метода в классе `Bitrix\Main\Type\ParameterDictionary`:

```php
public function toArrayRaw()
```

## Возвращаемое значение

Метод возвращает массив параметров до первого фильтра. Если фильтр еще не заменял значения этого словаря, метод возвращает `null`, а не текущие значения. Например, `Request::addFilter` не заменяет значения, если фильтр вернул пустой массив. Текущие значения возвращает [Dictionary::toArray](../dictionary/to-array.md).

## Особенности

Чтобы получить массив в обоих случаях, проверьте результат на `null`:

```php
$values = $queryList->toArrayRaw() ?? $queryList->toArray();
```

Если фильтр запроса вернул cookie, [HttpRequest](../../http-request/index.md) создает словарь [getCookieList](../../http-request/get-cookie-list.md) заново, и его `toArrayRaw` возвращает `null`. Исходные cookie возвращает словарь [getCookieRawList](../../http-request/get-cookie-raw-list.md): в нем полные имена и нерасшифрованные значения.

## Примеры

**Пример.** Код читает массив параметров строки запроса до фильтра и после:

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
$queryList = $request->getQueryList();

var_dump($queryList->toArrayRaw());

$request->addFilter($trimFilter);

var_dump($queryList->toArrayRaw());
```

Код выведет:

```text
NULL
array(1) {
  ["unit"]=>
  string(4) " kg "
}
```

До фильтра метод вернул `null`. После фильтра — массив с исходным значением.

## Смотрите также

- [ParameterDictionary::getRaw](get-raw.md)
- [Dictionary::toArray](../dictionary/to-array.md)
- [Request::addFilter](../../request/add-filter.md)
