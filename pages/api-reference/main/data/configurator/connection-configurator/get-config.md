---
title: Получить настройки подключения ConnectionConfigurator::getConfig
description: Метод ConnectionConfigurator::getConfig возвращает массив настроек, который передали в конструктор конфигуратора, вместе с паролями.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ConnectionConfigurator::getConfig` возвращает массив настроек, который передали в конструктор конфигуратора. Наследники читают из этого массива параметры подключения, например `persistent` и `serializer`.

Сигнатура метода в классе `Bitrix\Main\Data\Configurator\ConnectionConfigurator`:

```php
public function getConfig(): array
```

## Возвращаемое значение

Метод возвращает массив настроек без изменений. В массиве нет значений по умолчанию, которые подставил метод `addServers` наследника. Эти значения хранит защищенное свойство `$servers`.

## Особенности

В настройках может быть пароль. Не выводите массив пользователю и не пишите его в журнал целиком.

## Примеры

**Пример.** Код создает конфигуратор `MemcacheCommonConfigurator`. Этот класс только собирает список серверов, поэтому расширение PHP и сервер не нужны. Код выводит настройку `connectionTimeout` и проверяет, что в настройках сервера не появился вес по умолчанию:

```php
<?php
use Bitrix\Main\Data\Configurator\MemcacheCommonConfigurator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$configurator = new MemcacheCommonConfigurator([
    'servers' => [
        ['host' => '127.0.0.1', 'port' => 11211],
    ],
    'connectionTimeout' => 2,
]);

$config = $configurator->getConfig();

echo $config['connectionTimeout'] . "\n";
var_dump(isset($config['servers'][0]['weight']));
```

Код выведет `2` и `bool(false)`.

## Смотрите также

- [Как реализации собирают список серверов](index.md#servers)
- [Connection::getConfiguration](../../connection/get-configuration.md)
