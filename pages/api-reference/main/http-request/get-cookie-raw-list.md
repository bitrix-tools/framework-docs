---
title: Получить все cookie запроса HttpRequest::getCookieRawList
description: Метод HttpRequest::getCookieRawList возвращает словарь ParameterDictionary со всеми cookie запроса под полными именами, без расшифровки.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HttpRequest::getCookieRawList` возвращает все cookie запроса в виде словаря. Ключи словаря — полные имена cookie, значения не расшифрованы.

Аналог в классическом API — массив `$_COOKIE`.

Сигнатура метода в классе `Bitrix\Main\HttpRequest`:

```php
public function getCookieRawList()
```

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\Type\ParameterDictionary`. Это тот же объект, из которого читает метод [getCookieRaw](get-cookie-raw.md), а не копия.

Основные методы словаря:

- `get($name)` — возвращает значение cookie по полному имени или `null`,
- `toArray()` — возвращает cookie массивом,
- `isEmpty()` — проверяет, что cookie нет.

Если записать значение через `[]` или `unset` либо вызвать `set($name, $value)` или `setValues`, словарь выбросит исключение `Bitrix\Main\NotSupportedException`. Методы `set` с массивом и `clear` словарь наследует от `Dictionary`, они меняют данные без исключения — не используйте их для данных запроса.

## Примеры

**Пример.** Код создает запрос с cookie и выводит их полные имена:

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
    ['BITRIX_SM_UNIT' => 'kg', 'theme' => 'dark']
);

echo implode(', ', array_keys($request->getCookieRawList()->toArray()));
```

Код выведет `BITRIX_SM_UNIT, theme`.

## Смотрите также

- [HttpRequest::getCookieRaw](get-cookie-raw.md)
- [HttpRequest::getCookieList](get-cookie-list.md)
