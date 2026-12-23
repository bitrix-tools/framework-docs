---
title: Получить соединение по имени ConnectionPool::getConnection
description: Метод ConnectionPool::getConnection возвращает соединение по имени. При первом обращении к имени метод создает соединение по настройкам.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ConnectionPool::getConnection` возвращает соединение по имени. При первом обращении к имени метод создает соединение по настройкам, а затем возвращает тот же объект.

Для пула приложения используйте короткую запись — метод [Application::getConnection](../../application/get-connection.md).

Сигнатура метода в классе `Bitrix\Main\Data\ConnectionPool`:

```php
public function getConnection($name = "")
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| name | `string` | Задает имя соединения. По умолчанию — пустая строка. Для нее метод возвращает соединение `default` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает объект класса из ключа `className` настроек:

- наследника [DB\Connection](../../db/connection/index.md) для базы данных,
- наследника [NosqlConnection](../nosql-connection/index.md) для NoSQL-хранилища.

Если настроек с таким именем нет или они пустые, метод возвращает `null`.

## Исключения

Исключения возможны, только когда метод создает соединение.

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\Config\ConfigurationException` | Класс из ключа `className` не найден |
| `Bitrix\Main\LoaderException` | В ключе `module` пустая строка или недопустимое имя модуля |

Конструктор класса соединения тоже может выбросить исключение. Например, `RedisConnection` выбрасывает `Bitrix\Main\NotSupportedException`, если расширение `redis` не загружено.

## Особенности

- Метод не подключается к серверу. Ошибка в адресе или пароле проявится при первом запросе через соединение.
- Если класс соединения находится в модуле, укажите этот модуль в ключе `module` настроек. Пул подключит модуль перед созданием объекта. Если подключить модуль не удалось, пул не сообщает об этом и продолжает искать класс.

## Примеры

**Пример.** Код получает соединение по умолчанию двумя способами и проверяет, что это один объект. Затем код запрашивает имя, которого нет в настройках:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\Data\ConnectionPool;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$pool = Application::getInstance()->getConnectionPool();

var_dump($pool->getConnection() === $pool->getConnection(ConnectionPool::DEFAULT_CONNECTION_NAME));
var_dump($pool->getConnection('demo_api_missing'));
```

Код выведет `bool(true)` и `NULL`.

## Смотрите также

- [Application::getConnection](../../application/get-connection.md)
- [ConnectionPool::setConnectionParameters](set-connection-parameters.md)
- [Конфигурация](../../../../database/configuration.md)
