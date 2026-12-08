---
title: Получить все cookie сайта HttpRequest::getCookieList
description: Метод HttpRequest::getCookieList возвращает словарь ParameterDictionary с cookie сайта — имена без префикса BITRIX_SM_, значения расшифрованы.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HttpRequest::getCookieList` возвращает все cookie сайта в виде словаря. В словарь попадают только cookie с префиксом сайта, например `BITRIX_SM_`. Ключи словаря — имена без префикса, значения зашифрованных cookie расшифрованы.

Сигнатура метода в классе `Bitrix\Main\HttpRequest`:

```php
public function getCookieList()
```

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\Type\ParameterDictionary`. Это тот же объект, из которого читает метод [getCookie](get-cookie.md), а не копия.

Основные методы словаря:

- `get($name)` — возвращает значение cookie по имени без префикса или `null`,
- `toArray()` — возвращает cookie массивом,
- `isEmpty()` — проверяет, что cookie сайта нет.

Если записать значение через `[]` или `unset` либо вызвать `set($name, $value)` или `setValues`, словарь выбросит исключение `Bitrix\Main\NotSupportedException`. Методы `set` с массивом и `clear` словарь наследует от `Dictionary`, они меняют данные без исключения — не используйте их для данных запроса.

Все cookie запроса с полными именами возвращает метод [getCookieRawList](get-cookie-raw-list.md).

## Примеры

**Пример.** Код создает запрос с cookie и выводит cookie сайта:

```php
<?php
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$request = new HttpRequest(
    new Server([]),
    [],
    [],
    [],
    ['BITRIX_SM_UNIT' => 'kg', 'BITRIX_SM_SORT' => '10', 'theme' => 'dark']
);

echo json_encode($request->getCookieList()->toArray());
```

Если параметр `cookie_name` модуля `main` не меняли, код выведет `{"UNIT":"kg","SORT":"10"}`.

## Смотрите также

- [HttpRequest::getCookie](get-cookie.md)
- [HttpRequest::getCookieRawList](get-cookie-raw-list.md)
- [Cookie](../../../framework/cookies.md)
