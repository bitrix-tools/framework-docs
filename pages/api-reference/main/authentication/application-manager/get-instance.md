---
title: Получить объект менеджера приложений ApplicationManager::getInstance
description: Метод ApplicationManager::getInstance возвращает единственный объект класса и при первом вызове собирает список приложений из обработчиков события OnApplicationsBuildList.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ApplicationManager::getInstance` возвращает объект класса `ApplicationManager`. Объект один на хит, повторные вызовы возвращают тот же объект.

Сигнатура метода в классе `Bitrix\Main\Authentication\ApplicationManager`:

```php
public static function getInstance()
```

## Возвращаемое значение

Метод возвращает объект `ApplicationManager`.

## Особенности

При первом вызове метод создает объект. Конструктор отправляет событие `OnApplicationsBuildList` модуля `main` и собирает приложения из ответов обработчиков. Обработчик возвращает массив с описанием одного приложения или массив таких массивов. Ключи описания перечислены на странице [getApplications](get-applications.md).

Метод собирает список один раз за хит. Обработчик, который добавили после первого вызова `getInstance`, в список не попадет.

## Примеры

**Пример.** Код дважды получает объект и сравнивает результаты:

```php
<?php
use Bitrix\Main\Authentication\ApplicationManager;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

var_dump(ApplicationManager::getInstance() === ApplicationManager::getInstance());
```

Код выведет:

```text
bool(true)
```

## Смотрите также

- [ApplicationManager::getApplications](get-applications.md)
- [ApplicationManager::checkScope](check-scope.md)
