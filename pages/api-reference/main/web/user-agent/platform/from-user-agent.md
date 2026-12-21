---
title: Определить платформу по User-Agent Platform::fromUserAgent
description: Метод Platform::fromUserAgent определяет платформу устройства по строке User-Agent. Проверки идут по порядку, первое совпадение выигрывает, Linux делится на RPM и DEB.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Platform::fromUserAgent` определяет платформу устройства по строке User-Agent. Строку посетителя возвращает `HttpRequest::getUserAgent` — страница [HttpRequest::getUserAgent](../../../http-request/get-user-agent.md).

Сигнатура метода в классе `Bitrix\Main\Web\UserAgent\Platform`:

```php
public static function fromUserAgent(string $userAgent): self
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userAgent\* | `string` | Строка User-Agent. Регистр не учитывается |

## Возвращаемое значение

Метод возвращает значение перечисления `Platform`. Если ни одно правило не совпало, метод возвращает `Platform::Unknown`.

## Особенности

Метод приводит строку к нижнему регистру и проверяет подстроки по порядку. Первое совпадение выигрывает, поэтому порядок правил и есть приоритет:

| Порядок | Что ищет метод | Результат |
| --- | --- | --- |
| 1 | `bitrixmobile` или `bitrix24/` — приложение Битрикс24 | `Ios`, если есть `iphone`, `ipad` или `darwin`. Иначе `Android` |
| 2 | `windows`, `win32` или `win64` | `Windows` |
| 3 | `mac os` без `like mac os x`, либо `macintosh` | `Macos` |
| 4 | `linux` без `android` | `LinuxRpm`, если есть `rpm`, `fedora`, `centos` или `rhel`. Иначе `LinuxDeb` |
| 5 | `iphone`, `ipad`, `ipod` или `ios` без `windows` | `Ios` |
| 6 | `android` или `carddavbitrix24` | `Android` |
| 7 | Ничего не совпало | `Unknown` |

- Проверка macOS исключает строки с `like mac os x`: так помечают себя браузеры на iPhone и iPad, и до правила iOS они не доходят как macOS.
- Проверка Linux исключает строки с `android`: браузер на Android содержит `linux`, но платформой считается `Android`.
- Пустая строка не совпадает ни с одним правилом, поэтому метод возвращает `Platform::Unknown`.
- Для приложения Битрикс24 метод смотрит только на `iphone`, `ipad` и `darwin`, а не на все признаки iOS.

## Примеры

**Пример.** Код определяет платформу по строкам браузеров и по пустой строке:

```php
<?php
use Bitrix\Main\Web\UserAgent\Platform;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$agents = [
    'Chrome в Windows' => 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Safari/537.36',
    'Safari на iPhone' => 'Mozilla/5.0 (iPhone; CPU iPhone OS 17_5 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/17.5 Mobile/15E148 Safari/604.1',
    'Firefox в Fedora' => 'Mozilla/5.0 (X11; Fedora; Linux x86_64; rv:132.0) Gecko/20100101 Firefox/132.0',
    'Chrome на Android' => 'Mozilla/5.0 (Linux; Android 14; Pixel 8) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Mobile Safari/537.36',
];

foreach ($agents as $label => $agent)
{
    echo $label . ': ' . Platform::fromUserAgent($agent)->value . PHP_EOL;
}

echo 'Пустая строка: ' . Platform::fromUserAgent('')->value;
```

Код выведет:

```text
Chrome в Windows: Windows
Safari на iPhone: iOS
Firefox в Fedora: Linux RPM
Chrome на Android: Android
Пустая строка: Unknown
```

**Пример.** Код определяет платформу посетителя и выбирает формат файла для скачивания:

```php
<?php
use Bitrix\Main\Context;
use Bitrix\Main\Web\UserAgent\Platform;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$userAgent = Context::getCurrent()->getRequest()->getUserAgent();
$platform = Platform::fromUserAgent($userAgent ?? '');

if ($platform === Platform::LinuxRpm)
{
    echo 'Пакет RPM';
}
elseif ($platform === Platform::LinuxDeb)
{
    echo 'Пакет DEB';
}
else
{
    echo 'Универсальный архив';
}
```

## Смотрите также

- [Platform::isMobile](is-mobile.md)
- [Platform::isDesktop](is-desktop.md)
- [Platform::isLinux](is-linux.md)
- [Browser::getPlatform](../browser/get-platform.md)
