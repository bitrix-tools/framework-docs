---
title: Разобрать данные HTTP-аутентификации Server::parseAuthRequest
description: Метод Server::parseAuthRequest возвращает логин и пароль Basic или параметры Digest из данных сервера, а без данных аутентификации — false.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Server::parseAuthRequest` разбирает данные HTTP-аутентификации из данных сервера и возвращает логин и пароль схемы Basic или параметры схемы Digest. Метод не проверяет пользователя.

Аналог в классическом API — устаревший метод `CHTTP::ParseAuthRequest`. Он вызывает `Server::parseAuthRequest`.

Сигнатура метода в классе `Bitrix\Main\Server`:

```php
public function parseAuthRequest()
```

## Возвращаемое значение

Метод возвращает массив с одним ключом или `false`.

| Ключ | Когда метод возвращает ключ | Содержимое |
| --- | --- | --- |
| `basic` | Аутентификация по схеме Basic | Массив с ключами `username` и `password`. Если пароля нет, `password` содержит `null`. Если в строке `Basic` из третьего источника нет двоеточия, PHP еще выдает предупреждение `Undefined array key 1` |
| `digest` | Аутентификация по схеме Digest | Массив с ключами `username`, `nonce`, `uri` и `response`. Если хотя бы одного из четырех параметров нет, метод возвращает `false` |

Если данных аутентификации нет, метод возвращает `false`.

## Особенности

Метод ищет данные в таком порядке:

1. `PHP_AUTH_USER` и `PHP_AUTH_PW` — логин и пароль Basic, которые заполняет PHP.
2. `PHP_AUTH_DIGEST` — строка Digest, которую заполняет PHP.
3. `REDIRECT_REMOTE_USER`, а если такого ключа нет — `REMOTE_USER`. Метод разбирает в значении заголовок вида `Basic <base64>` или `Digest <параметры>`. Правило веб-сервера передает данные в таком виде, когда PHP работает через FastCGI или CGI. Если ключ `REDIRECT_REMOTE_USER` есть, но значение пустое, метод не читает `REMOTE_USER` и возвращает `false`.

Для Basic из третьего источника метод убирает из логина префикс домена вида `example.ru\`, если домен совпадает с `HTTP_HOST` или `SERVER_NAME`.

Метод ищет имена параметров Digest без учета границ слов. Если параметр `cnonce` идет в строке после `nonce`, в ключ `nonce` попадает значение `cnonce`.

Метод `CUser::LoginByHttpAuth` вызывает этот метод, чтобы авторизовать пользователя по HTTP-аутентификации. Перед авторизацией ядро передает результат обработчикам события `onBeforeUserLoginByHttpAuth`.

Не выводите и не записывайте в журнал пароль из результата.

## Примеры

**Пример.** Код разбирает данные Basic из подставного заголовка в `REMOTE_USER` и выводит логин. Второй объект сервера не содержит данных аутентификации:

```php
<?php
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$server = new Server([
    'HTTP_HOST' => 'example.ru',
    'REMOTE_USER' => 'Basic ' . base64_encode('example.ru\manager:secret'),
]);
$auth = $server->parseAuthRequest();

echo $auth['basic']['username'] . PHP_EOL;

$emptyServer = new Server([]);

var_dump($emptyServer->parseAuthRequest());
```

Код выведет:

```text
manager
bool(false)
```

Метод убрал из логина префикс домена `example.ru\`.

## Смотрите также

- [Server::getHttpHost](get-http-host.md)
- [Context::getServer](../context/get-server.md)
