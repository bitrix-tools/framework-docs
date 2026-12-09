---
title: Задать платформу Browser::setPlatform
description: Метод Browser::setPlatform задает платформу браузера и возвращает текущий объект.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Browser::setPlatform` задает платформу браузера.

Сигнатура метода в классе `Bitrix\Main\Web\UserAgent\Browser`:

```php
public function setPlatform(?string $platform): Browser
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| platform\* | `string` или `null` | Задает платформу, например `Windows`. `null` сбрасывает платформу |

## Возвращаемое значение

Метод возвращает текущий объект `Bitrix\Main\Web\UserAgent\Browser`, поэтому вызовы можно объединять в цепочку.

## Примеры

**Пример.** Код задает платформу объекту без платформы:

```php
<?php
use Bitrix\Main\Web\UserAgent\Browser;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$browser = new Browser('MyCrawler');
$browser->setPlatform('Linux');

echo $browser->getPlatform();
```

Код выведет `Linux`.

## Смотрите также

- [Browser::getPlatform](get-platform.md)
