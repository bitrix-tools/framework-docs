---
title: Проверить настольную платформу Platform::isDesktop
description: Метод Platform::isDesktop проверяет, относится ли платформа к настольным. Настольные платформы — Windows, macOS и два вида Linux.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Platform::isDesktop` проверяет, относится ли платформа к настольным.

Сигнатура метода в классе `Bitrix\Main\Web\UserAgent\Platform`:

```php
public function isDesktop(): bool
```

## Возвращаемое значение

Метод возвращает `true` для значений `Platform::Windows`, `Platform::Macos`, `Platform::LinuxRpm` и `Platform::LinuxDeb` и `false` для остальных значений перечисления.

## Особенности

- Оба значения Linux — `LinuxRpm` и `LinuxDeb` — считаются настольными. Для них же вернет `true` метод [isLinux](is-linux.md).
- `Platform::Unknown` не настольная платформа: метод вернет `false`, и [isMobile](is-mobile.md) тоже вернет `false`.

## Примеры

**Пример.** Код проверяет настольные платформы и мобильную платформу:

```php
<?php
use Bitrix\Main\Web\UserAgent\Platform;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

var_dump(Platform::Windows->isDesktop());
var_dump(Platform::LinuxDeb->isDesktop());
var_dump(Platform::Ios->isDesktop());
var_dump(Platform::Unknown->isDesktop());
```

Код выведет:

```text
bool(true)
bool(true)
bool(false)
bool(false)
```

## Смотрите также

- [Platform::isMobile](is-mobile.md)
- [Platform::isLinux](is-linux.md)
- [Platform::fromUserAgent](from-user-agent.md)
