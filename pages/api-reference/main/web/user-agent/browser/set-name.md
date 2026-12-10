---
title: Задать название браузера Browser::setName
description: Метод Browser::setName задает название браузера или приложения и возвращает текущий объект.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Browser::setName` задает название браузера или приложения.

Сигнатура метода в классе `Bitrix\Main\Web\UserAgent\Browser`:

```php
public function setName(?string $name): Browser
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` или `null` | Задает название, например `Bitrix24.Desktop`. `null` сбрасывает название |

## Возвращаемое значение

Метод возвращает текущий объект `Bitrix\Main\Web\UserAgent\Browser`, поэтому вызовы можно объединять в цепочку.

## Примеры

**Пример.** Код задает название и платформу цепочкой:

```php
<?php
use Bitrix\Main\Web\UserAgent\Browser;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$browser =
    (new Browser())
        ->setName('MyCrawler')
        ->setPlatform('Linux')
;

echo $browser->getName() . ' ' . $browser->getPlatform();
```

Код выведет `MyCrawler Linux`.

## Смотрите также

- [Browser::getName](get-name.md)
