---
title: ConnectionConfigurator — основа конфигуратора подключения
description: 'Абстрактный класс Bitrix\Main\Data\Configurator\ConnectionConfigurator хранит настройки NoSQL-соединения и готовит по ним список серверов. Наследник создает подключение.'
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Data\Configurator`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `ConnectionConfigurator` — общая основа конфигураторов. Конфигуратор получает настройки соединения, собирает из них список серверов и создает объект расширения PHP, например `Redis` или `Memcached`.

Код приложения не создает конфигуратор напрямую — это делают классы NoSQL-соединений в своих конструкторах. Чтобы получить готовое подключение, вызовите у соединения метод [getResource](../../connection/get-resource.md).

Наследуйте класс, если пишете свой класс [NosqlConnection](../../nosql-connection/index.md) и хотите отделить разбор настроек от работы с данными.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [getConfig](get-config.md) | Возвращает настройки, которые передали в конструктор | |

## Реализации {#implementations}

| Класс | Какое соединение использует | Что создает |
| --- | --- | --- |
| `Bitrix\Main\Data\Configurator\RedisConnectionConfigurator` | `RedisConnection` | Объект `Redis` для одного сервера или `RedisCluster` для нескольких |
| `Bitrix\Main\Data\Configurator\MemcacheConnectionConfigurator` | `MemcacheConnection` | Объект `Memcache` |
| `Bitrix\Main\Data\Configurator\MemcachedConnectionConfigurator` | `MemcachedConnection` | Объект `Memcached` |

Конфигураторы Memcache и Memcached наследуют общий класс `Bitrix\Main\Data\Configurator\MemcacheCommonConfigurator`. Он собирает список серверов, но не создает подключение.

Конструкторы трех реализаций выбрасывают исключение `Bitrix\Main\NotSupportedException`, если нужное расширение PHP не загружено.

### Как реализации собирают список серверов {#servers}

Конфигураторы берут серверы из ключа `servers` и из пары ключей `host` и `port` верхнего уровня. Правила зависят от класса:

| Правило | Redis | Memcache и Memcached |
| --- | --- | --- |
| Пара `host` и `port` верхнего уровня | Действует, только если ключ `servers` пуст | Добавляет сервер в начало списка `servers` |
| Адрес сервера без ключа `host` | `localhost` | `localhost` |
| Порт сервера без ключа `port` | `6379` | `11211` |
| Дополнительный ключ сервера | `password` — пароль. Конфигуратор передает его, только если сервер один | `weight` — вес сервера, по умолчанию `1` |

Если на верхнем уровне настроек есть только `host` или только `port`, конфигуратор не добавляет сервер. При пустом списке метод `createConnection` выбрасывает исключение `Bitrix\Main\NotSupportedException`.

Остальные ключи настроек описаны в статье [Конфигурация](../../../../../database/configuration.md#key-value).

## Как написать наследника {#extend}

Наследник обязан реализовать один метод:

| Метод | Что должен сделать |
| --- | --- |
| `addServers(array $config): void` | Прочитать серверы из настроек, подставить значения по умолчанию и записать список в свойство `$servers` |

Метод защищенный. Конструктор базового класса сохраняет настройки в свойство `$config` и сразу вызывает `addServers`. Если наследник объявляет свой конструктор, этот конструктор должен вызвать `parent::__construct($config)`.

Базовый класс не объявляет метод, который создает подключение. В реализациях ядра это метод `createConnection`. Он возвращает объект расширения или `null`, если подключиться не удалось. Если недоступен сервер Redis, метод не возвращает `null`, потому что расширение выбрасывает исключение `RedisException` или `RedisClusterException`.

Защищенный метод `log` записывает последнее предупреждение PHP в журнал исключений через [ExceptionHandler::writeToLog](../../../diag/exception-handler/write-to-log.md). Вызывайте его после неудачного подключения. Если последняя ошибка PHP — не `E_WARNING`, метод ничего не делает.

**Пример.** Класс `DemoStreamConfigurator` подключается к потоку PHP. Метод `addServers` подставляет адрес `php://memory`, если в настройках сервера нет ключа `address`. Код создает конфигуратор, открывает поток, записывает в него строку и читает ее:

```php
<?php
use Bitrix\Main\Data\Configurator\ConnectionConfigurator;
use Bitrix\Main\NotSupportedException;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoStreamConfigurator extends ConnectionConfigurator
{
    protected function addServers(array $config): void
    {
        foreach ($config['servers'] ?? [] as $server)
        {
            $this->servers[] = ['address' => $server['address'] ?? 'php://memory'];
        }
    }

    public function createConnection()
    {
        if (!$this->servers)
        {
            throw new NotSupportedException('Empty server list.');
        }

        $stream = @fopen($this->servers[0]['address'], $this->getConfig()['mode'] ?? 'w+');

        if ($stream === false)
        {
            $this->log();

            return null;
        }

        return $stream;
    }
}

$configurator = new DemoStreamConfigurator(['servers' => [[]]]);
$stream = $configurator->createConnection();

fwrite($stream, 'kg');
rewind($stream);

echo stream_get_contents($stream) . "\n";
fclose($stream);

try
{
    (new DemoStreamConfigurator([]))->createConnection();
}
catch (NotSupportedException $exception)
{
    echo $exception->getMessage();
}
```

Код выведет:

```text
kg
Empty server list.
```

## Смотрите также

- [NosqlConnection](../../nosql-connection/index.md)
- [Connection::getResource](../../connection/get-resource.md)
- [NoSQL](../../../../../database/nosql.md)
