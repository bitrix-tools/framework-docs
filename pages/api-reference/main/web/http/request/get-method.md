---
title: Получить метод HTTP Request::getMethod
description: Метод Request::getMethod возвращает метод HTTP-запроса в том виде, в каком его передали.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Request::getMethod` возвращает метод HTTP-запроса, например `GET` или `POST`.

Сигнатура метода в классе `Bitrix\Main\Web\Http\Request`:

```php
public function getMethod(): string
```

## Возвращаемое значение

Метод возвращает строку в том виде, в каком ее передали в конструктор или в [withMethod](with-method.md). Регистр не меняется.

## Особенности

- Клиент [HttpClient](../../http-client/index.md) сравнивает метод с константами класса `Bitrix\Main\Web\Http\Method` с учетом регистра. Например, для `post` в нижнем регистре клиент не добавит заголовок `Content-Type`. Передавайте метод в верхнем регистре или константой, например `Method::POST`.

## Примеры

**Пример.** Код создает запрос с методом из констант и читает его:

```php
<?php
use Bitrix\Main\Web\Http\Method;
use Bitrix\Main\Web\Http\Request;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$request = new Request(Method::POST, new Uri('https://example.com/api/orders/'));

echo $request->getMethod();
```

Код выведет `POST`.

## Смотрите также

- [Request::withMethod](with-method.md)
