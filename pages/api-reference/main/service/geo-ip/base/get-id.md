---
title: Получить идентификатор записи настроек Base::getId
description: Метод Base::getId возвращает идентификатор записи настроек обработчика геолокации в HandlerTable. Если записи нет, метод возвращает 0.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Base::getId` возвращает идентификатор записи настроек обработчика в [HandlerTable](../handler-table/index.md) — значение поля `ID`.

Сигнатура метода в классе `Bitrix\Main\Service\GeoIp\Base`:

```php
public function getId()
```

## Возвращаемое значение

Метод возвращает идентификатор записи — целое число. Если записи настроек у обработчика нет, метод возвращает `0`.

## Особенности

Список обработчиков в административном разделе показывает в таблице обработчики с идентификатором больше нуля. Обработчики без записи попадают в меню добавления.

## Примеры

**Пример.** Код выводит идентификаторы записей настроек всех обработчиков:

```php
<?php
use Bitrix\Main\Service\GeoIp\Manager;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

foreach (Manager::getHandlers() as $className => $handler)
{
    echo $className . ': ' . $handler->getId() . "\n";
}
```

На сайте с настройками геолокации после установки код выведет:

```text
\Bitrix\Main\Service\GeoIp\GeoIP2: 1
\Bitrix\Main\Service\GeoIp\Extension: 0
\Bitrix\Main\Service\GeoIp\SypexGeo: 0
\Bitrix\Main\Service\GeoIp\MaxMind: 2
```

Записи есть только у обработчиков `GeoIP2` и `MaxMind`. Конкретные идентификаторы зависят от сайта.

## Смотрите также

- [Base::isActive](is-active.md)
- [HandlerTable](../handler-table/index.md)
- [Manager::getHandlers](../manager/get-handlers.md)
