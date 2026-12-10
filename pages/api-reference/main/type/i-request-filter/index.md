---
title: IRequestFilter — фильтр входящих данных запроса
description: Интерфейс Bitrix\Main\Type\IRequestFilter описывает фильтр, который получает параметры запроса или сервера массивом и возвращает измененные значения. Фильтр передают в Request::addFilter.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Type`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Интерфейс `IRequestFilter` реализуют, чтобы изменить входящие данные запроса до того, как их прочитает код. Например, фильтр может убрать пробелы по краям значений или превратить строки `true` и `false` в логические значения.

Объект фильтра передают в метод [Request::addFilter](../../request/add-filter.md) или `Server::addFilter`. Метод вызывает [filter](filter.md) и заменяет значения результатом. Значения до первого фильтра возвращает [ParameterDictionary::getRaw](../parameter-dictionary/get-raw.md).

Фильтр для [HttpRequest](../../http-request/index.md) получает данные дважды. Сначала — общий массив параметров, затем — массив с разделами `get`, `post`, `files`, `cookie` и `json`. Подробнее — на странице [filter](filter.md).

## Методы интерфейса

| Метод | Описание | С версии |
| --- | --- | --- |
| [filter](filter.md) | Получает массив значений и возвращает измененные значения или `null` | |

## Реализации

Интерфейс реализуют, например, классы:

| Класс | Описание |
| --- | --- |
| `Bitrix\Security\Filter\Request` | Фильтр запроса модуля `security`. Проверяет разделы `get`, `post`, `cookie` и `json`, возвращает только измененные разделы |
| `Bitrix\Security\Filter\Server` | Фильтр данных сервера модуля `security`. Проверяет заголовки `HTTP_*` и адрес запроса. Возвращает весь массив, если что-то изменил, иначе `null` |
| `Bitrix\Tasks\Action\Filter\BooleanPostFilter` | Превращает строки `true`, `false` и `null` в параметрах POST в значения PHP |

## Примеры

**Пример.** Фильтр превращает строки `true` и `false` в параметрах POST в логические значения. Фильтр обрабатывает только второй вызов, где есть раздел `post`:

```php
<?php
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Server;
use Bitrix\Main\Type\IRequestFilter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$booleanFilter = new class implements IRequestFilter
{
    public function filter(array $values)
    {
        if (!isset($values['post']) || !is_array($values['post']))
        {
            return null;
        }

        array_walk_recursive($values['post'], function (&$value)
        {
            if ($value === 'true')
            {
                $value = true;
            }
            elseif ($value === 'false')
            {
                $value = false;
            }
        });

        return ['post' => $values['post']];
    }
};

$request = new HttpRequest(new Server($_SERVER), [], ['active' => 'true'], [], []);
$request->addFilter($booleanFilter);

var_dump($request->getPost('active'), $request->getPostList()->getRaw('active'));
```

Код выведет `bool(true)` и `string(4) "true"` — значение после фильтра и до него.

## Смотрите также

- [Request::addFilter](../../request/add-filter.md)
- [ParameterDictionary](../parameter-dictionary/index.md)
- [HttpRequest](../../http-request/index.md)
