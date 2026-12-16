---
title: Проверить готовность обработчика Base::isInstalled
description: Метод Base::isInstalled проверяет, готов ли обработчик геолокации к работе, например заданы ли путь к файлу базы или ключи сервиса. Базовый класс возвращает true.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Base::isInstalled` проверяет, готов ли обработчик к работе, например есть ли файл базы, заданы ли ключи сервиса или доступно ли расширение PHP.

Сигнатура метода в классе `Bitrix\Main\Service\GeoIp\Base`:

```php
public function isInstalled()
```

## Возвращаемое значение

Метод возвращает `true`, если обработчик готов к работе, иначе `false`. Базовый класс возвращает `true`.

| Обработчик | Возвращает `true`, если |
| --- | --- |
| `GeoIP2` | Ключ `FILE` в настройках не пустой и файл по этому пути существует |
| `MaxMind` | Ключи `USER_ID` и `LICENSE_KEY` в настройках не пустые |
| `Extension` | Есть функция `geoip_db_avail` расширения PHP `geoip` |
| `SypexGeo` | Всегда, метод не переопределен |

## Особенности

Метод [Manager::getDataResult](../manager/get-data-result.md) пропускает обработчик, если `isInstalled` или [isActive](is-active.md) возвращает `false`. Список обработчиков в административном разделе показывает результат метода в отдельной колонке.

## Примеры

**Пример.** Код выводит признак готовности каждого обработчика:

```php
<?php
use Bitrix\Main\Service\GeoIp\Manager;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

foreach (Manager::getHandlers() as $handler)
{
    echo $handler->getTitle() . ': ' . ($handler->isInstalled() ? 'Y' : 'N') . "\n";
}
```

На сайте без файла базы GeoIP2, без ключей MaxMind, без расширения `geoip` и с русским языком интерфейса код выведет:

```text
GeoIP2: N
Расширение GeoIP: N
Sypex Geo: Y
MaxMind: N
```

## Смотрите также

- [Base::isActive](is-active.md)
- [Готовые обработчики](index.md#implementations)
