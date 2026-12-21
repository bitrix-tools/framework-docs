---
title: Platform — платформа устройства посетителя
description: Перечисление Bitrix\Main\Web\UserAgent\Platform содержит платформы устройств посетителя — Android, iOS, Windows, macOS, Linux RPM, Linux DEB и Unknown. Методы перечисления делят платформы на мобильные, настольные и Linux.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Web\UserAgent`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Перечисление `Platform` содержит платформы устройств посетителя. По платформе код выбирает оформление, набор возможностей или формат файла для скачивания. Например, для Linux различают пакеты RPM и DEB.

Платформу браузера возвращает строкой [Browser::getPlatform](../browser/get-platform.md). Строки `Windows`, `macOS`, `iOS` и `Android` совпадают со значениями перечисления, поэтому их приводят методом `Platform::tryFrom`. Метод [fromUserAgent](from-user-agent.md) определяет платформу сам по строке User-Agent, без объекта `Browser`, и делит Linux на `LinuxRpm` и `LinuxDeb`.

Перечисление объявлено как строковое `enum Platform: string`. Строковое значение возвращает свойство `value`, имя случая — свойство `name`. Встроенный метод `Platform::tryFrom` возвращает значение по строке или `null`, если строки нет среди значений, а `Platform::cases` возвращает все случаи перечисления.

## Значения {#cases}

| Значение | Строка | Группа |
| --- | --- | --- |
| `Android` | `Android` | Мобильная |
| `Ios` | `iOS` | Мобильная |
| `Windows` | `Windows` | Настольная |
| `Macos` | `macOS` | Настольная |
| `LinuxRpm` | `Linux RPM` | Настольная, Linux |
| `LinuxDeb` | `Linux DEB` | Настольная, Linux |
| `Unknown` | `Unknown` | Ни мобильная, ни настольная |

## Методы {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [isMobile](is-mobile.md) | Проверяет, относится ли платформа к мобильным | |
| [isDesktop](is-desktop.md) | Проверяет, относится ли платформа к настольным | |
| [isLinux](is-linux.md) | Проверяет, относится ли платформа к Linux | |
| [fromUserAgent](from-user-agent.md) | Определяет платформу по строке User-Agent | |

## Примеры

**Пример.** Код выводит все случаи перечисления и группы, к которым они относятся:

```php
<?php
use Bitrix\Main\Web\UserAgent\Platform;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

foreach (Platform::cases() as $platform)
{
    $groups = [];

    if ($platform->isMobile())
    {
        $groups[] = 'мобильная';
    }

    if ($platform->isDesktop())
    {
        $groups[] = 'настольная';
    }

    if ($platform->isLinux())
    {
        $groups[] = 'Linux';
    }

    echo $platform->value . ' — ' . ($groups ? implode(', ', $groups) : 'группы нет') . PHP_EOL;
}
```

Код выведет:

```text
Android — мобильная
iOS — мобильная
Windows — настольная
macOS — настольная
Linux RPM — настольная, Linux
Linux DEB — настольная, Linux
Unknown — группы нет
```

## Смотрите также

- [Platform::isMobile](is-mobile.md)
- [Platform::isDesktop](is-desktop.md)
- [Platform::isLinux](is-linux.md)
- [Platform::fromUserAgent](from-user-agent.md)
- [Browser::getPlatform](../browser/get-platform.md)
