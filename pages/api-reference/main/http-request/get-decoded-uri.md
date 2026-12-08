---
title: Получить адрес с декодированным путем HttpRequest::getDecodedUri
description: Метод HttpRequest::getDecodedUri возвращает запрошенный адрес, декодирует путь функцией rawurldecode, а строку запроса оставляет как есть.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

**Доступно с версии:** 14.9.4

{% endnote %}

Метод `HttpRequest::getDecodedUri` возвращает запрошенный адрес с декодированным путем. Для адреса `/catalog/%D0%B0/?unit=kg` метод вернет `/catalog/а/?unit=kg`.

Сигнатура метода в классе `Bitrix\Main\HttpRequest`:

```php
public function getDecodedUri()
```

## Возвращаемое значение

Метод возвращает строку из пути и строки запроса. Метод берет адрес из [getRequestUri](get-request-uri.md), разбирает его классом `Bitrix\Main\Web\Uri` и декодирует путь функцией `rawurldecode`. Строка запроса после `?` остается закодированной. Фрагмент после `#` в результат не попадает.

Если переменной `REQUEST_URI` нет, например при запуске из консоли, метод возвращает пустую строку.

## Примеры

**Пример.** Код создает запрос с закодированным путем и сравнивает адреса:

```php
<?php
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$request = new HttpRequest(
    new Server(['HTTP_HOST' => 'example.org', 'REQUEST_URI' => '/units/%D0%BA%D0%B3/?name=%D0%BA%D0%B3']),
    [],
    [],
    [],
    []
);

echo $request->getRequestUri() . "\n" . $request->getDecodedUri();
```

Код выведет:

```text
/units/%D0%BA%D0%B3/?name=%D0%BA%D0%B3
/units/кг/?name=%D0%BA%D0%B3
```

## Смотрите также

- [HttpRequest::getRequestUri](get-request-uri.md)
- [Request::getRequestedPage](../request/get-requested-page.md)
