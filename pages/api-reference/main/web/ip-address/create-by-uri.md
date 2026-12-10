---
title: Создать объект по хосту из URI IpAddress::createByUri
description: Статический метод IpAddress::createByUri берет хост из объекта URI, находит его адрес IPv4 и создает объект IpAddress.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `IpAddress::createByUri` берет хост из URI и передает его в [createByName](create-by-name.md). Так [HttpClient](../http-client/index.md) определяет адрес сервера перед запросом, если запросы к частным адресам запрещены.

Сигнатура метода в классе `Bitrix\Main\Web\IpAddress`:

```php
public static function createByUri(UriInterface $uri)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| uri\* | `Psr\Http\Message\UriInterface` | Задает URI. Подходит объект [Uri](../uri/index.md) |

## Возвращаемое значение

Метод возвращает объект `IpAddress`. Если метод вызван у наследника, он вернет объект наследника.

## Особенности

- Метод учитывает только хост, порт и путь не важны.
- Особенности поиска адреса те же, что у [createByName](create-by-name.md). Если хост не найден в DNS, объект хранит имя хоста.
- Если в URI нет хоста, например `/catalog/`, объект хранит пустую строку, а [isPrivate](is-private.md) возвращает `true`.

## Примеры

**Пример.** Код находит адрес хоста из URI:

```php
<?php
use Bitrix\Main\Web\IpAddress;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$uri = new Uri('http://localhost:8080/catalog/');
$ip = IpAddress::createByUri($uri);

echo $ip->get() . ' ' . var_export($ip->isPrivate(), true);
```

Код выведет `127.0.0.1 true`.

## Смотрите также

- [IpAddress::createByName](create-by-name.md)
- [Uri](../uri/index.md)
- [HttpClient::setPrivateIp](../http-client/set-private-ip.md)
