---
title: Получить сортировку обработчика Base::getSort
description: Метод Base::getSort возвращает значение сортировки обработчика геолокации. Класс Manager опрашивает обработчики по возрастанию этого значения.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Base::getSort` возвращает значение сортировки обработчика — поле `SORT` записи настроек в [HandlerTable](../handler-table/index.md). Класс `Manager` упорядочивает обработчики по возрастанию этого значения и в таком порядке опрашивает их в [Manager::getDataResult](../manager/get-data-result.md).

Сигнатура метода в классе `Bitrix\Main\Service\GeoIp\Base`:

```php
public function getSort()
```

## Возвращаемое значение

Метод возвращает значение сортировки — целое число. Если записи настроек у обработчика нет, метод возвращает `100`.

## Примеры

**Пример.** Код выводит значение сортировки и название каждого обработчика:

```php
<?php
use Bitrix\Main\Service\GeoIp\Manager;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

foreach (Manager::getHandlers() as $handler)
{
    echo $handler->getSort() . ' ' . $handler->getTitle() . "\n";
}
```

На сайте с настройками геолокации после установки и русским языком интерфейса код выведет:

```text
100 GeoIP2
100 Расширение GeoIP
100 Sypex Geo
110 MaxMind
```

Метод [Manager::getHandlers](../manager/get-handlers.md) возвращает обработчики уже упорядоченными по сортировке.

## Смотрите также

- [Base::getId](get-id.md)
- [Base::isActive](is-active.md)
- [HandlerTable](../handler-table/index.md)
