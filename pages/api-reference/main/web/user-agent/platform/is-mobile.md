---
title: Проверить мобильную платформу Platform::isMobile
description: Метод Platform::isMobile проверяет, относится ли платформа к мобильным. Мобильные платформы — Android и iOS.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Platform::isMobile` проверяет, относится ли платформа к мобильным.

Сигнатура метода в классе `Bitrix\Main\Web\UserAgent\Platform`:

```php
public function isMobile(): bool
```

## Возвращаемое значение

Метод возвращает `true` для значений `Platform::Android` и `Platform::Ios` и `false` для остальных значений перечисления.

## Особенности

- Метод проверяет случай перечисления, а не строку. Значение, полученное из строки методом `Platform::tryFrom`, работает так же.
- `Platform::Unknown` не мобильная и не настольная платформа: метод вернет `false`, и [isDesktop](is-desktop.md) тоже вернет `false`.

## Примеры

**Пример.** Код проверяет мобильные платформы и платформу, которая не определена:

```php
<?php
use Bitrix\Main\Web\UserAgent\Platform;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

var_dump(Platform::Android->isMobile());
var_dump(Platform::Ios->isMobile());
var_dump(Platform::Windows->isMobile());
var_dump(Platform::Unknown->isMobile());
```

Код выведет:

```text
bool(true)
bool(true)
bool(false)
bool(false)
```

## Смотрите также

- [Platform::isDesktop](is-desktop.md)
- [Platform::fromUserAgent](from-user-agent.md)
