---
title: Проверить платформу Linux Platform::isLinux
description: Метод Platform::isLinux проверяет, относится ли платформа к Linux. Значения Linux — Linux RPM и Linux DEB.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Platform::isLinux` проверяет, относится ли платформа к Linux.

Сигнатура метода в классе `Bitrix\Main\Web\UserAgent\Platform`:

```php
public function isLinux(): bool
```

## Возвращаемое значение

Метод возвращает `true` для значений `Platform::LinuxRpm` и `Platform::LinuxDeb` и `false` для остальных значений перечисления.

## Особенности

- Значения различаются форматом пакета: `LinuxRpm` — для дистрибутивов с RPM, `LinuxDeb` — для дистрибутивов с DEB. Метод [fromUserAgent](from-user-agent.md) выбирает значение по строке User-Agent.
- Оба значения Linux одновременно настольные: для них вернет `true` метод [isDesktop](is-desktop.md).
- Строка `Linux`, которую возвращает [Browser::getPlatform](../browser/get-platform.md), не совпадает ни с одним значением перечисления. Привести ее методом `Platform::tryFrom` не получится: метод вернет `null`.

## Примеры

**Пример.** Код проверяет оба значения Linux и платформу Windows:

```php
<?php
use Bitrix\Main\Web\UserAgent\Platform;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

var_dump(Platform::LinuxRpm->isLinux());
var_dump(Platform::LinuxDeb->isLinux());
var_dump(Platform::Windows->isLinux());
```

Код выведет:

```text
bool(true)
bool(true)
bool(false)
```

## Смотрите также

- [Platform::isDesktop](is-desktop.md)
- [Platform::fromUserAgent](from-user-agent.md)
- [Browser::getPlatform](../browser/get-platform.md)
