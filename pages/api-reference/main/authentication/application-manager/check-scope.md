---
title: Проверить адрес для приложения ApplicationManager::checkScope
description: Метод ApplicationManager::checkScope находит приложение по идентификатору и проверяет, что оно может открыть адрес текущего запроса.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ApplicationManager::checkScope` находит приложение по идентификатору, создает объект его класса и вызывает метод [Application::checkScope](../application/check-scope.md). Так метод проверяет, что приложение может открыть адрес текущего запроса.

Сигнатура метода в классе `Bitrix\Main\Authentication\ApplicationManager`:

```php
public function checkScope($applicationId)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| applicationId\* | `string` | Идентификатор приложения — ключ `ID` из описания приложения |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает результат [Application::checkScope](../application/check-scope.md) объекта приложения. Метод возвращает `false`, если приложения с таким идентификатором нет в списке [getApplications](get-applications.md) или у его класса нет метода `checkScope`.

## Особенности

Если [Context::getApplicationId](../context/get-application-id.md) текущего пользователя не `null`, ядро вызывает метод на каждом хите с этим идентификатором. Если метод вернул не `true`, ядро отправляет событие `onApplicationScopeError` с параметром `APPLICATION_ID`, отвечает статусом `403 Forbidden` и завершает хит.
## Примеры

**Пример.** Код проверяет, может ли приложение `demo_reports` открыть адрес текущего запроса. Приложение зарегистрировано, как в примере на странице [Application](../application/index.md#extend), и разрешает адреса из папки `/local/tools/auth-app/`:

```php
<?php
use Bitrix\Main\Authentication\ApplicationManager;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$manager = ApplicationManager::getInstance();
$applicationId = 'demo_reports';

if ($manager->checkScope($applicationId))
{
    echo 'Address is allowed for ' . $applicationId;
}
else
{
    echo 'Address is not allowed for ' . $applicationId;
}
```

Для файла `/local/tools/auth-app/index.php` код выведет:

```text
Address is allowed for demo_reports
```

Для файла в другой папке код выведет `Address is not allowed for demo_reports`.

## Смотрите также

- [Application::checkScope](../application/check-scope.md)
- [ApplicationManager::getApplications](get-applications.md)
