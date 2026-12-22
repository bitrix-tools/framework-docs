---
title: Получить режим SameSite Cookie::getSameSite
description: Метод Cookie::getSameSite возвращает режим SameSite или null, если режим не задан.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Cookie::getSameSite` возвращает режим `SameSite`, который задал [setSameSite](set-same-site.md).

Сигнатура метода в классе `Bitrix\Main\Web\Http\Cookie`:

```php
public function getSameSite(): ?string
```

## Возвращаемое значение

Метод возвращает строку режима: `None`, `Lax` или `Strict`. Если режим не задан, возвращает `null`.

## Особенности

- Метод не проверяет, что строка равна одной из констант класса. Он возвращает то, что записал сеттер.
- Код, который отправляет cookie, добавляет режим в заголовок только при значении, отличном от `null`.

## Примеры

**Пример.** Код выводит режим до и после вызова `setSameSite`:

```php
<?php
use Bitrix\Main\Web\Http\Cookie;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$cookie = new Cookie('demo_city', 'Москва');
var_dump($cookie->getSameSite());

$cookie->setSameSite(Cookie::SAME_SITE_LAX);
echo $cookie->getSameSite();
```

Код выведет:

```text
NULL
Lax
```

## Смотрите также

- [Cookie::setSameSite](set-same-site.md)
