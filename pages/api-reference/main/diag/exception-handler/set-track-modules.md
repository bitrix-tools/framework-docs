---
title: Задать отслеживаемые модули ExceptionHandler::setTrackModules
description: Метод ExceptionHandler::setTrackModules ограничивает обработку ошибок PHP файлами выбранных модулей. Ошибки в других файлах обработчик пропускает без записи в журнал.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ExceptionHandler::setTrackModules` задает список модулей, ошибки в файлах которых обрабатывает [handleError](handle-error.md). Ядро вызывает метод со значением параметра `track_modules` секции `exception_handling` файла `.settings.php`, если это непустой массив.

Сигнатура метода в классе `Bitrix\Main\Diag\ExceptionHandler`:

```php
public function setTrackModules(array $trackModules): void
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| trackModules\* | `array` | Задает коды модулей, например `['main', 'vendor.units']`. Пустой массив снимает ограничение |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Ошибка относится к модулю, если путь к файлу ошибки содержит `/modules/<код модуля>/`. Разделитель в пути — константа `DIRECTORY_SEPARATOR`. Под условие подходят и `/bitrix/modules/`, и `/local/modules/`.

Метод [handleError](handle-error.md) проверяет файл до выбора между исключением и записью в журнал. Для файла вне списка метод возвращает `true` и ничего не делает. PHP считает такую ошибку обработанной и тоже ее не показывает. При непустом списке обработчик пропускает и ошибки в компонентах, шаблонах и файлах из `/local/php_interface/`.

Список влияет только на метод [handleError](handle-error.md). Обработчик обрабатывает исключения, фатальные ошибки и проверки `assert` во всех файлах.

## Примеры

**Пример.** Код ограничивает отдельный обработчик модулем `vendor.units` и передает ему две ошибки `E_USER_ERROR` из разных модулей:

```php
<?php
use Bitrix\Main\Diag\ExceptionHandler;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$handler = new ExceptionHandler();
$handler->setTrackModules(['vendor.units']);

$files = [
    '/local/modules/vendor.units/lib/import.php',
    '/bitrix/modules/iblock/lib/iblocktable.php',
];

foreach ($files as $file)
{
    try
    {
        $handler->handleError(E_USER_ERROR, 'Unit kg not found', $file, 20);
        echo $file . ' — skipped' . "\n";
    }
    catch (\ErrorException $exception)
    {
        echo $file . ' — exception' . "\n";
    }
}
```

Код выведет:

```text
/local/modules/vendor.units/lib/import.php — exception
/bitrix/modules/iblock/lib/iblocktable.php — skipped
```

## Смотрите также

- [ExceptionHandler::getTrackModules](get-track-modules.md)
- [ExceptionHandler::handleError](handle-error.md)
