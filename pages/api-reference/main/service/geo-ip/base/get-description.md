---
title: Получить описание обработчика Base::getDescription
description: Абстрактный метод Base::getDescription возвращает описание обработчика геолокации. Форма настроек в административном разделе выводит описание как HTML.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Base::getDescription` возвращает описание обработчика геолокации. Метод абстрактный, каждый обработчик реализует его сам.

Сигнатура метода в классе `Bitrix\Main\Service\GeoIp\Base`:

```php
abstract public function getDescription();
```

## Возвращаемое значение

Метод возвращает описание обработчика — строку. Описание готовых обработчиков зависит от языка интерфейса. В описаниях есть HTML-разметка, например описание `GeoIP2` содержит теги `<br>` и `<a>`.

## Особенности

Список обработчиков и форма настроек обработчика в административном разделе выводят описание без экранирования, поэтому разметка в описании работает. Если описание собирается из внешних данных, экранируйте их в своем обработчике.

## Примеры

**Пример.** Код выводит первую строку описания обработчика `SypexGeo` без HTML-тегов:

```php
<?php
use Bitrix\Main\Service\GeoIp\Manager;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$handler = Manager::getHandlerByClassName('\Bitrix\Main\Service\GeoIp\SypexGeo');

if ($handler)
{
    $lines = explode("\n", strip_tags($handler->getDescription()));
    echo trim($lines[0]);
}
```

На сайте с русским языком интерфейса код выведет:

```text
Продукт для определения местоположения по IP-адресу. Sypex Geo выдает информацию о местоположении посетителя – страну, регион, город, географические координаты.
```

## Смотрите также

- [Base::getTitle](get-title.md)
- [Manager::getHandlerByClassName](../manager/get-handler-by-class-name.md)
