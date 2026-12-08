---
title: Получить адрес точки входа UrlManager::getEndPoint
description: Метод UrlManager::getEndPoint возвращает адрес /bitrix/services/main/ajax.php, относительный или со схемой и хостом.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UrlManager::getEndPoint` возвращает адрес точки входа для AJAX-запросов `/bitrix/services/main/ajax.php` без параметров. Метод [create](create.md) добавляет к этому адресу имя действия и параметры.

Сигнатура метода в классе `Bitrix\Main\Engine\UrlManager`:

```php
public function getEndPoint($absolute = false)
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| absolute | `bool` | Значение `true` добавляет схему и хост из [getHostUrl](get-host-url.md). По умолчанию — `false` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает новый объект [Uri](../../web/uri/index.md) при каждом вызове.

## Особенности

Метод сравнивает `absolute` с константой `ABSOLUTE_URL` строго. Значения `1` или `'Y'` дают относительный адрес.

## Примеры

**Пример.** Код выводит относительный и абсолютный адрес точки входа:

```php
<?php
use Bitrix\Main\Engine\UrlManager;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$urlManager = UrlManager::getInstance();

echo $urlManager->getEndPoint()->getUri() . PHP_EOL;
echo $urlManager->getEndPoint(UrlManager::ABSOLUTE_URL)->getUri();
```

Код выведет `/bitrix/services/main/ajax.php`, а второй строкой — тот же путь со схемой и хостом сайта. Как метод выбирает хост, описано на странице [getHostUrl](get-host-url.md).

## Смотрите также

- [UrlManager::getHostUrl](get-host-url.md)
- [UrlManager::create](create.md)
