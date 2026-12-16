---
title: Проверить адрес запроса Application::checkScope
description: Метод Application::checkScope проверяет, что текущий запрос открывает адрес из списка разрешенных адресов приложения.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Application::checkScope` проверяет, что текущий запрос открывает адрес, разрешенный приложению. Ядро вызывает метод через [ApplicationManager::checkScope](../application-manager/check-scope.md), если пользователь вошел по паролю приложения.

Сигнатура метода в классе `Bitrix\Main\Authentication\Application`:

```php
public function checkScope()
```

## Возвращаемое значение

Метод возвращает `true`, если путь к исполняемому файлу запроса начинается с одного из адресов в свойстве `$validUrls`. Иначе метод возвращает `false`.

Путь к файлу метод берет из [HttpRequest::getScriptFile](../../http-request/get-script-file.md). Если наследник переопределил защищенный метод `isCheckRequestUri` и тот вернул `true`, метод сравнивает адреса и с адресом запроса из [HttpRequest::getRequestUri](../../http-request/get-request-uri.md).

У базового класса список адресов пуст, поэтому метод всегда возвращает `false`.

## Особенности

Метод сравнивает только начало строки, с учетом регистра. Адрес `/local/tools` разрешает и `/local/tools/report.php`, и `/local/tools-old/index.php`. Чтобы разрешить только папку, заканчивайте адрес символом `/`.

Наследник может переопределить метод и добавить свои условия к проверке адреса. Тогда он вызывает `parent::checkScope()` и объединяет результат со своей проверкой.

## Примеры

**Пример.** Приложение разрешает адреса из папки `/local/tools/auth-app/`. Файл `/local/tools/auth-app/index.php` проверяет свой адрес:

```php
<?php
use Bitrix\Main\Authentication\Application;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoReportApplication extends Application
{
    protected $validUrls = [
        '/local/tools/auth-app/',
    ];
}

var_dump((new DemoReportApplication())->checkScope());
```

Код выведет:

```text
bool(true)
```

## Смотрите также

- [ApplicationManager::checkScope](../application-manager/check-scope.md)
- [ApplicationManager::getApplications](../application-manager/get-applications.md)
