---
title: Задать строку User-Agent Browser::setUserAgent
description: Метод Browser::setUserAgent задает строку User-Agent объекту браузера и возвращает текущий объект.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Browser::setUserAgent` задает строку User-Agent объекту браузера.

Сигнатура метода в классе `Bitrix\Main\Web\UserAgent\Browser`:

```php
public function setUserAgent(?string $userAgent)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userAgent\* | `string` или `null` | Задает строку User-Agent |

## Возвращаемое значение

Метод возвращает текущий объект `Bitrix\Main\Web\UserAgent\Browser`, поэтому вызовы можно объединять в цепочку. Тип возврата в сигнатуре не объявлен.

## Особенности

- Метод только сохраняет строку. Название, платформу и тип устройства он не определяет. Для этого вызовите [detect](detect.md).

## Примеры

**Пример.** Код задает строку User-Agent объекту из конструктора:

```php
<?php
use Bitrix\Main\Web\UserAgent\Browser;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$userAgent = 'MyCrawler/1.0';
$browser = (new Browser('MyCrawler'))->setUserAgent($userAgent);

echo $browser->getUserAgent();
```

Код выведет `MyCrawler/1.0`.

## Смотрите также

- [Browser::getUserAgent](get-user-agent.md)
