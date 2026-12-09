---
title: Получить URI запроса Request::getUri
description: Метод Request::getUri возвращает объект URI запроса.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Request::getUri` возвращает URI запроса.

Сигнатура метода в классе `Bitrix\Main\Web\Http\Request`:

```php
public function getUri(): UriInterface
```

## Возвращаемое значение

Метод возвращает объект `Psr\Http\Message\UriInterface`, переданный в конструктор или в [withUri](with-uri.md). Обычно это [Uri](../../uri/index.md).

## Особенности

- Метод возвращает сам объект URI запроса, а не копию. Объект `Uri` можно изменить методами `set*`, например `setPath`. Изменения отразятся и в запросе, но заголовок `Host` не обновится. Чтобы сменить адрес, используйте методы `with*` объекта [Uri](../../uri/index.md) и [withUri](with-uri.md).

## Примеры

**Пример.** Код читает хост и путь запроса:

```php
<?php
use Bitrix\Main\Web\Http\Request;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$request = new Request('GET', new Uri('https://example.com/catalog/'));
$uri = $request->getUri();

echo $uri->getHost() . ' ' . $uri->getPath();
```

Код выведет `example.com /catalog/`.

## Смотрите также

- [Request::withUri](with-uri.md)
- [Uri](../../uri/index.md)
