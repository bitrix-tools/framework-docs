---
title: Создать контроллер доступа AccessibleController::__construct
description: Интерфейс AccessibleController объявляет конструктор с одним параметром — идентификатором пользователя. Реализации создают контроллер для этого пользователя.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Интерфейс `AccessibleController` объявляет конструктор, поэтому все реализации создают контроллер одинаково — по идентификатору пользователя. Метод [BaseAccessController::getInstance](../base-access-controller/get-instance.md) опирается на это и создает контроллер через `new static($userId)`, то есть объект того класса, у которого вызван метод.

Сигнатура метода в интерфейсе `Bitrix\Main\Access\AccessibleController`:

```php
public function __construct(int $userId);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userId\* | `int` | Задает идентификатор пользователя, для которого создается контроллер |

## Особенности

- Конструктор реализации должен быть совместим с сигнатурой интерфейса. Первым параметром он принимает `int $userId`, дополнительные параметры могут быть только необязательными, потому что `getInstance` передает один аргумент.
- Если наследник [BaseAccessController](../base-access-controller/index.md) объявляет свой конструктор, вызовите в нем `parent::__construct($userId)`. Конструктор базового класса загружает модель пользователя и создает [фабрику правил](../rule/factory/rule-controller-factory/index.md) и фабрику фильтров.
- У наследников `BaseAccessController` контроллер обычно получают методом [getInstance](../base-access-controller/get-instance.md).

## Примеры

**Пример.** Код создает контроллер пользовательских полей модуля `main` для пользователя `1` и выводит идентификатор пользователя из его модели:

```php
<?php
use Bitrix\Main\UserField\Access\UserFieldAccessController;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$controller = new UserFieldAccessController(1);

echo $controller->getUser()->getUserId();
```

Код выведет `1`.

## Смотрите также

- [AccessibleController::getUser](get-user.md)
- [BaseAccessController::getInstance](../base-access-controller/get-instance.md)
