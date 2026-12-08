---
title: Получить все параметры GET HttpRequest::getQueryList
description: Метод HttpRequest::getQueryList возвращает словарь ParameterDictionary со всеми параметрами строки запроса.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HttpRequest::getQueryList` возвращает все параметры из строки запроса, то есть из GET, в виде словаря.

Аналог в классическом API — массив `$_GET`.

Сигнатура метода в классе `Bitrix\Main\HttpRequest`:

```php
public function getQueryList()
```

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\Type\ParameterDictionary`. Это тот же объект, из которого читает метод [getQuery](get-query.md), а не копия.

Основные методы словаря:

- `get($name)` — возвращает значение параметра или `null`,
- `toArray()` — возвращает параметры массивом,
- `isEmpty()` — проверяет, что параметров нет,
- `getRaw($name)` — возвращает значение параметра до фильтра [addFilter](../request/add-filter.md),
- `toArrayRaw()` — возвращает массив до фильтра или `null`, если фильтр данные не менял.

Словарь можно перебрать в цикле `foreach`. Если записать значение через `[]` или `unset` либо вызвать `set($name, $value)` или `setValues`, словарь выбросит исключение `Bitrix\Main\NotSupportedException`. Методы `set` с массивом и `clear` словарь наследует от `Dictionary`, они меняют данные без исключения — не используйте их для данных запроса.

## Примеры

**Пример.** Код выводит все параметры GET текущего запроса:

```php
<?php
use Bitrix\Main\Context;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$query = Context::getCurrent()->getRequest()->getQueryList();

if ($query->isEmpty())
{
    echo 'No parameters';
}

foreach ($query as $name => $value)
{
    echo $name . '=' . (is_array($value) ? implode(',', $value) : $value) . ' ';
}
```

Для адреса `?unit=kg&sort=10` код выведет `unit=kg sort=10`. При запуске из консоли код выведет `No parameters`.

**Пример.** Код создает запрос и получает параметры GET массивом:

```php
<?php
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$request = new HttpRequest(
    new Server([]),
    ['unit' => 'kg', 'status' => ['new', 'done']],
    [],
    [],
    []
);

echo json_encode($request->getQueryList()->toArray());
```

Код выведет `{"unit":"kg","status":["new","done"]}`.

## Смотрите также

- [HttpRequest::getQuery](get-query.md)
- [HttpRequest::getPostList](get-post-list.md)
- [HttpRequest::modifyByQueryString](modify-by-query-string.md)
