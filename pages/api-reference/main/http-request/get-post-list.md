---
title: Получить все параметры POST HttpRequest::getPostList
description: Метод HttpRequest::getPostList возвращает словарь ParameterDictionary со всеми параметрами POST.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HttpRequest::getPostList` возвращает все параметры POST в виде словаря.

Аналог в классическом API — массив `$_POST`.

Сигнатура метода в классе `Bitrix\Main\HttpRequest`:

```php
public function getPostList()
```

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\Type\ParameterDictionary`. Это тот же объект, из которого читает метод [getPost](get-post.md), а не копия.

Основные методы словаря:

- `get($name)` — возвращает значение параметра или `null`,
- `toArray()` — возвращает параметры массивом,
- `isEmpty()` — проверяет, что параметров нет,
- `getRaw($name)` — возвращает значение параметра до фильтра [addFilter](../request/add-filter.md),
- `toArrayRaw()` — возвращает массив до фильтра или `null`, если фильтр данные не менял.

Если записать значение через `[]` или `unset` либо вызвать `set($name, $value)` или `setValues`, словарь выбросит исключение `Bitrix\Main\NotSupportedException`. Методы `set` с массивом и `clear` словарь наследует от `Dictionary`, они меняют данные без исключения — не используйте их для данных запроса.

## Особенности

Данные тела в формате JSON в словарь не попадают. Их возвращает метод [getJsonList](get-json-list.md).

## Примеры

**Пример.** Код выводит имена полей формы текущего запроса:

```php
<?php
use Bitrix\Main\Context;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$post = Context::getCurrent()->getRequest()->getPostList();

echo $post->isEmpty() ? 'No fields' : implode(', ', array_keys($post->toArray()));
```

Если форму с полями `unit` и `sort` отправили методом POST, код выведет `unit, sort`. При запуске из консоли код выведет `No fields`.

**Пример.** Код создает запрос и пытается изменить поле формы:

```php
<?php
use Bitrix\Main\HttpRequest;
use Bitrix\Main\NotSupportedException;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$request = new HttpRequest(
    new Server(['REQUEST_METHOD' => 'POST']),
    [],
    ['unit' => 'kg'],
    [],
    []
);

try
{
    $request->getPostList()->set('unit', 'g');
}
catch (NotSupportedException $exception)
{
    echo $exception->getMessage() . ' ' . $request->getPost('unit');
}
```

Код выведет `Can not set readonly values. kg`.

## Смотрите также

- [HttpRequest::getPost](get-post.md)
- [HttpRequest::getQueryList](get-query-list.md)
- [HttpRequest::getJsonList](get-json-list.md)
