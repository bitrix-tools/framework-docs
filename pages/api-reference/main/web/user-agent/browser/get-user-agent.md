---
title: Получить строку User-Agent Browser::getUserAgent
description: Метод Browser::getUserAgent возвращает строку User-Agent, по которой определен браузер.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Browser::getUserAgent` возвращает строку User-Agent, по которой определен браузер.

Сигнатура метода в классе `Bitrix\Main\Web\UserAgent\Browser`:

```php
public function getUserAgent(): ?string
```

## Возвращаемое значение

Метод возвращает строку или `null`. Метод [detect](detect.md) записывает в объект исходную строку User-Agent, даже если браузер не определен. У объекта из конструктора строка равна `null`, пока ее не задаст [setUserAgent](set-user-agent.md).

## Примеры

**Пример.** Код сохраняет строку User-Agent вместе с названием браузера:

```php
<?php
use Bitrix\Main\Web\UserAgent\Browser;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$browser = Browser::detect('Bitrix24.Disk/16.0 (Windows)');

echo $browser->getName() . ': ' . $browser->getUserAgent();
```

Код выведет `Bitrix24.Disk: Bitrix24.Disk/16.0 (Windows)`.

## Смотрите также

- [Browser::setUserAgent](set-user-agent.md)
- [Browser::detect](detect.md)
