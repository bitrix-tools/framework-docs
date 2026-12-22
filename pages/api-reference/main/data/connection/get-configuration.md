---
title: Получить настройки соединения Connection::getConfiguration
description: Метод Connection::getConfiguration возвращает массив настроек, который соединение получило в конструкторе, вместе с паролем.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Connection::getConfiguration` возвращает массив настроек соединения. Это массив, который соединение получило в конструкторе.

Сигнатура метода в классе `Bitrix\Main\Data\Connection`:

```php
public function getConfiguration()
```

## Возвращаемое значение

Метод возвращает массив настроек из раздела `connections` файла `.settings.php`. Пул соединений добавляет к нему ключ `name` с именем соединения. Для соединения с базой данных по умолчанию пул добавляет ключ `include_after_connected`, если такого ключа нет в настройках. Значение — путь к файлу `php_interface/after_connect_d7.php` в каталоге `local` или `bitrix` либо `false`, если файла нет.

Состав ключей зависит от класса соединения. У соединения с базой данных это, например:

| Ключ | Описание |
| --- | --- |
| `className` | Класс соединения, например `Bitrix\Main\DB\MysqliConnection` |
| `host` | Адрес сервера |
| `database` | Имя базы данных |
| `login` | Имя пользователя |
| `password` | Пароль |
| `options` | Флаги постоянного и отложенного подключения |
| `name` | Имя соединения в пуле, например `default` |

## Особенности

Массив содержит пароль и другие данные доступа. Не выводите массив пользователю и не пишите его в журнал целиком. Методы [DB\Connection::getHost](../../db/connection/get-host.md), [DB\Connection::getDatabase](../../db/connection/get-database.md) и [DB\Connection::getLogin](../../db/connection/get-login.md) возвращают отдельные настройки соединения с базой данных.

## Примеры

**Пример.** Код получает настройки соединения с базой данных по умолчанию и выводит имя соединения. Код не выводит пароль, а только проверяет, что ключ есть:

```php
<?php
use Bitrix\Main\Application;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$configuration = Application::getConnection()->getConfiguration();

echo $configuration['name'] . PHP_EOL;
var_dump(array_key_exists('password', $configuration));
```

Код выведет `default` и `bool(true)`.

## Смотрите также

- [Application::getConnection](../../application/get-connection.md)
- [DB\Connection::getHost](../../db/connection/get-host.md)
- [Application::getConnectionPool](../../application/get-connection-pool.md)
