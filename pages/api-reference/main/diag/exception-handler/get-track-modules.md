---
title: Получить отслеживаемые модули ExceptionHandler::getTrackModules
description: Метод ExceptionHandler::getTrackModules возвращает список модулей, в файлах которых обработчик отслеживает ошибки. Пустой массив означает, что обработчик отслеживает ошибки во всех файлах.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ExceptionHandler::getTrackModules` возвращает список модулей, ошибки в файлах которых обрабатывает [handleError](handle-error.md). Метод [setTrackModules](set-track-modules.md) задает этот список. У обработчика приложения список задает параметр `track_modules` секции `exception_handling` файла `.settings.php`.

Сигнатура метода в классе `Bitrix\Main\Diag\ExceptionHandler`:

```php
public function getTrackModules(): array
```

## Возвращаемое значение

Метод возвращает массив кодов модулей в том виде, в каком их передали в [setTrackModules](set-track-modules.md). Если список не задан, метод возвращает пустой массив. Тогда обработчик отслеживает ошибки во всех файлах.

## Примеры

**Пример.** Код читает список у обработчика приложения и у отдельного обработчика:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\Diag\ExceptionHandler;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$modules = Application::getInstance()->getExceptionHandler()->getTrackModules();
echo $modules ? implode(', ', $modules) : 'All files';
echo "\n";

$handler = new ExceptionHandler();
$handler->setTrackModules(['main', 'vendor.units']);
echo implode(', ', $handler->getTrackModules());
```

Код выведет:

```text
All files
main, vendor.units
```

Первая строка зависит от настроек сайта. Если параметр `track_modules` задан, код выведет список модулей из него.

## Смотрите также

- [ExceptionHandler::setTrackModules](set-track-modules.md)
- [Application::getExceptionHandler](../../application/get-exception-handler.md)
