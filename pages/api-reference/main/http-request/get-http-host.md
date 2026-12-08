---
title: Получить имя хоста HttpRequest::getHttpHost
description: Метод HttpRequest::getHttpHost возвращает имя хоста из заголовка Host без номера порта.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HttpRequest::getHttpHost` возвращает имя хоста, к которому обратился клиент, без номера порта. Метод берет значение из переменной сервера `HTTP_HOST`, то есть из заголовка `Host`.

Аналог в классическом API — элемент массива `$_SERVER['HTTP_HOST']`, но он содержит и порт.

Сигнатура метода в классе `Bitrix\Main\HttpRequest`:

```php
public function getHttpHost()
```

## Возвращаемое значение

Метод возвращает строку с именем хоста. Метод разбирает значение классом `Bitrix\Main\Web\Uri`, отбрасывает порт и переводит имя в нижний регистр. По краям метод обрезает пробелы, табуляции, переводы строк, нулевые байты и точки. Для `HTTP_HOST`, равного `example.org:8080`, метод вернет `example.org`.

Если переменной `HTTP_HOST` нет, например при запуске из консоли, метод возвращает пустую строку.

## Особенности

Первый вызов разбирает значение, следующие возвращают сохраненный результат.

Значение заголовка `Host` задает клиент. Перед выводом в HTML экранируйте его.

## Примеры

**Пример.** Код создает запрос с хостом и портом и получает имя хоста:

```php
<?php
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$request = new HttpRequest(
    new Server(['HTTP_HOST' => 'example.org:8080', 'SERVER_PORT' => '8080']),
    [],
    [],
    [],
    []
);

echo $request->getHttpHost() . ' ' . $request->getServerPort();
```

Код выведет `example.org 8080`.

## Смотрите также

- [HttpRequest::getServerPort](get-server-port.md)
- [HttpRequest::isHttps](is-https.md)
- [Uri::getHost](../web/uri/get-host.md)
