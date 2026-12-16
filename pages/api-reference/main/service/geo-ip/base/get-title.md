---
title: Получить название обработчика Base::getTitle
description: Абстрактный метод Base::getTitle возвращает название обработчика геолокации. Административный раздел показывает название в списке обработчиков и в форме настроек.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Base::getTitle` возвращает название обработчика геолокации. Метод абстрактный, каждый обработчик реализует его сам.

Сигнатура метода в классе `Bitrix\Main\Service\GeoIp\Base`:

```php
abstract public function getTitle();
```

## Возвращаемое значение

Метод возвращает название обработчика — строку.

| Обработчик | Название |
| --- | --- |
| `GeoIP2` | `GeoIP2` |
| `MaxMind` | `MaxMind` |
| `Extension` | Зависит от языка интерфейса, на русском — «Расширение GeoIP» |
| `SypexGeo` | Зависит от языка интерфейса, на русском — «Sypex Geo» |

## Особенности

Административный раздел выводит название в колонке списка обработчиков и в форме настроек. Обработчик без записи настроек попадает в меню добавления под этим названием.

## Примеры

**Пример.** Код выводит название и имя класса каждого обработчика:

```php
<?php
use Bitrix\Main\Service\GeoIp\Manager;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

foreach (Manager::getHandlers() as $className => $handler)
{
    echo $handler->getTitle() . ' (' . $className . ")\n";
}
```

На сайте с настройками геолокации после установки и русским языком интерфейса код выведет:

```text
GeoIP2 (\Bitrix\Main\Service\GeoIp\GeoIP2)
Расширение GeoIP (\Bitrix\Main\Service\GeoIp\Extension)
Sypex Geo (\Bitrix\Main\Service\GeoIp\SypexGeo)
MaxMind (\Bitrix\Main\Service\GeoIp\MaxMind)
```

## Смотрите также

- [Base::getDescription](get-description.md)
- [Геолокация: добавить свой обработчик](../../../../../advanced/geolocation.md#custom-handler)
