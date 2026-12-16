---
title: Получить список обработчиков Manager::getHandlers
description: Статический метод Manager::getHandlers возвращает все обработчики геолокации — встроенные и подключенные через событие — по возрастанию сортировки.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `Manager::getHandlers` возвращает список обработчиков геолокации. В список входят встроенные обработчики и обработчики, подключенные через событие `onMainGeoIpHandlersBuildList`.

Сигнатура метода в классе `Bitrix\Main\Service\GeoIp\Manager`:

```php
public static function getHandlers()
```

## Возвращаемое значение

Метод возвращает массив объектов-наследников [Base](../base/index.md). Ключ элемента — имя класса обработчика. У встроенных обработчиков имя начинается с обратного слеша, например `\Bitrix\Main\Service\GeoIp\GeoIP2`. Обработчики в массиве идут по возрастанию сортировки.

## Особенности

- В список входят все обработчики, в том числе неактивные и неустановленные. Чтобы отобрать рабочие, проверьте методы `isActive` и `isInstalled` объекта обработчика.
- Список собирается при первом обращении за хит, в том числе из методов геоданных, например [getDataResult](get-data-result.md). Следующие вызовы возвращают тот же список.

## Примеры

**Пример.** Код выводит обработчики с названием, сортировкой и состоянием:

```php
<?php
use Bitrix\Main\Service\GeoIp\Manager;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

foreach (Manager::getHandlers() as $className => $handler)
{
    echo $className . ' — ' . $handler->getTitle()
        . ', сортировка ' . $handler->getSort()
        . ', активен: ' . ($handler->isActive() ? 'да' : 'нет')
        . ', установлен: ' . ($handler->isInstalled() ? 'да' : 'нет')
        . "\n";
}
```

На сайте с русским языком интерфейса, где активен только GeoIP2, а путь к файлу базы не задан, код выведет:

```text
\Bitrix\Main\Service\GeoIp\GeoIP2 — GeoIP2, сортировка 100, активен: да, установлен: нет
\Bitrix\Main\Service\GeoIp\Extension — Расширение GeoIP, сортировка 100, активен: нет, установлен: нет
\Bitrix\Main\Service\GeoIp\SypexGeo — Sypex Geo, сортировка 100, активен: нет, установлен: да
\Bitrix\Main\Service\GeoIp\MaxMind — MaxMind, сортировка 110, активен: нет, установлен: нет
```

## Смотрите также

- [Manager::getHandlerByClassName](get-handler-by-class-name.md)
- [Base](../base/index.md)
- [Геолокация: добавить свой обработчик](../../../../../advanced/geolocation.md#custom-handler)
