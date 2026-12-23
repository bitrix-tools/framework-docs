---
title: Задать настройки соединения ConnectionPool::setConnectionParameters
description: Метод ConnectionPool::setConnectionParameters задает настройки именованного соединения в коде. Настройки действуют до конца запроса к сайту.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ConnectionPool::setConnectionParameters` задает настройки именованного соединения. Настройки действуют в этом пуле до конца запроса к сайту. Метод не меняет файл `.settings.php`.

Например, так ядро регистрирует соединения Redis и Memcache для кеша и сессий. Настройки этих соединений лежат в секциях `cache` и `session`, а не в секции `connections`.

Сигнатура метода в классе `Bitrix\Main\Data\ConnectionPool`:

```php
public function setConnectionParameters($name, $parameters)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Задает имя соединения |
| parameters\* | `array` | Задает настройки в том же формате, что и секция `connections` файла `.settings.php`. Ключ `className` — класс соединения, ключ `module` — модуль, в котором объявлен класс. Остальные ключи зависят от класса соединения |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Настройки из метода важнее настроек с тем же именем из файла `.settings.php`. Метод не объединяет их, поэтому передавайте все ключи.
- Если передать пустой массив, пул снова возьмет настройки из файла `.settings.php`.
- Метод не проверяет настройки. Если класса из `className` нет, метод [getConnection](get-connection.md) выбросит исключение.
- Если пул уже создал соединение с таким именем, метод убирает его из пула. Следующий вызов `getConnection` создает новый объект. Метод не закрывает подключение прежнего объекта. Код, который хранит прежний объект, продолжает с ним работать.

{% note warning "" %}

Не меняйте настройки соединения `default`. Код, который уже получил прежний объект, и код, который получит новый, будут работать с разными объектами соединения.

{% endnote %}

## Примеры

**Пример.** Код создает отдельный пул, чтобы не менять пул приложения. Класс `DemoUnitConnection` не подключается к серверу. Код дважды задает настройки соединения `demo_api_unit` и выводит настройку `unit` каждого объекта:

```php
<?php
use Bitrix\Main\Data\Connection;
use Bitrix\Main\Data\ConnectionPool;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoUnitConnection extends Connection
{
    protected function connectInternal()
    {
        $this->isConnected = true;
    }

    protected function disconnectInternal()
    {
        $this->isConnected = false;
    }
}

$pool = new ConnectionPool();

$pool->setConnectionParameters('demo_api_unit', ['className' => DemoUnitConnection::class, 'unit' => 'kg']);
$first = $pool->getConnection('demo_api_unit');

$pool->setConnectionParameters('demo_api_unit', ['className' => DemoUnitConnection::class, 'unit' => 'pcs']);
$second = $pool->getConnection('demo_api_unit');

echo $first->getConfiguration()['unit'] . "\n";
echo $second->getConfiguration()['unit'] . "\n";
```

Код выведет:

```text
kg
pcs
```

После второго вызова `setConnectionParameters` пул создал новый объект, а переменная `$first` хранит прежний.

## Смотрите также

- [ConnectionPool::getConnection](get-connection.md)
- [ConnectionPool::cloneConnection](clone-connection.md)
- [Конфигурация](../../../../database/configuration.md)
