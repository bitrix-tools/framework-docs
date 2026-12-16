---
title: Проверить, включен ли обработчик, Base::isActive
description: Метод Base::isActive проверяет, включен ли обработчик геолокации в настройках. Выключенный обработчик класс Manager не опрашивает.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Base::isActive` проверяет, включен ли обработчик в настройках — равно ли поле `ACTIVE` записи настроек в [HandlerTable](../handler-table/index.md) значению `Y`.

Сигнатура метода в классе `Bitrix\Main\Service\GeoIp\Base`:

```php
public function isActive()
```

## Возвращаемое значение

Метод возвращает `true`, если обработчик включен, и `false`, если выключен. Если записи настроек у обработчика нет, метод возвращает `false`.

## Особенности

Метод [Manager::getDataResult](../manager/get-data-result.md) пропускает обработчик, если `isActive` или [isInstalled](is-installed.md) возвращает `false`.

## Примеры

**Пример.** Код выводит название каждого обработчика и признак, включен ли он:

```php
<?php
use Bitrix\Main\Service\GeoIp\Manager;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

foreach (Manager::getHandlers() as $handler)
{
    echo $handler->getTitle() . ': ' . ($handler->isActive() ? 'Y' : 'N') . "\n";
}
```

На сайте с настройками геолокации после установки и русским языком интерфейса код выведет:

```text
GeoIP2: Y
Расширение GeoIP: N
Sypex Geo: N
MaxMind: N
```

## Смотрите также

- [Base::isInstalled](is-installed.md)
- [Base::getSort](get-sort.md)
- [HandlerTable](../handler-table/index.md)
