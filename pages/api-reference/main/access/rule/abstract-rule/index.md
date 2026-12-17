---
title: AbstractRule — базовый класс правила доступа
description: Абстрактный класс Bitrix\Main\Access\Rule\AbstractRule — основа правила, которое решает, разрешено ли пользователю одно действие с объектом. Контроллер доступа находит класс правила по строке действия и вызывает его метод execute.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Access\Rule`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `AbstractRule` — основа правила доступа. Правило решает, разрешено ли пользователю одно действие с объектом, например изменить документ. Класс реализует интерфейс [RuleInterface](../rule-interface/index.md).

Правило вызывает контроллер доступа, обычно наследник [BaseAccessController](../../base-access-controller/index.md). Прикладной код правило не вызывает: он проверяет право методами контроллера [can](../../accessible-controller/can.md), [check](../../accessible-controller/check.md), [checkByItemId](../../accessible-controller/check-by-item-id.md) или [batchCheck](../../accessible-controller/batch-check.md).

Класс абстрактный. Свое правило пишут наследником, по одному классу на действие контроллера. Так устроены, например, правила модуля `tasks` в пространстве имен `Bitrix\Tasks\Access\Rule`. Фабрика правил требует от класса только интерфейс [RuleInterface](../rule-interface/index.md), но `AbstractRule` уже сохраняет контроллер и модель пользователя в свойствах.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [execute](execute.md) | Решает, разрешено ли пользователю действие с объектом. Абстрактный метод, его реализует наследник | |

## Как написать свое правило

### Имя и пространство имен

Фабрика правил по умолчанию [RuleControllerFactory](../factory/rule-controller-factory/index.md) строит имя класса из строки действия и ищет его в пространстве имен `<пространство имен класса контроллера>\Rule`. Как фабрика строит имя, описано на ее странице. Пространство имен берется у класса объекта контроллера. Если унаследовать контроллер в другом пространстве имен, правила будут искаться там.

Для контроллера `Demo\Access\DocumentAccessController` и действия `document_edit` фабрика ищет класс `Demo\Access\Rule\DocumentEditRule`. Если класса нет или он не реализует интерфейс [RuleInterface](../rule-interface/index.md), фабрика возвращает `null`, и методы проверки контроллера выбрасывают исключение `Bitrix\Main\Access\Exception\UnknownActionException`.

### Что доступно наследнику

Конструктор класса принимает контроллер доступа и заполняет два защищенных свойства:

- `$controller` — контроллер доступа, который создал правило. Контроллер реализует интерфейс [AccessibleController](../../accessible-controller/index.md), обычно это наследник [BaseAccessController](../../base-access-controller/index.md). Через него правило может проверить другое действие методом `check`.
- `$user` — модель пользователя, для которого контроллер проверяет право. Конструктор получает ее методом контроллера [getUser](../../accessible-controller/get-user.md). Модель реализует интерфейс [AccessibleUser](../../user/accessible-user/index.md). Готовая основа для нее — класс [UserModel](../../user/user-model/index.md).

Сигнатуру конструктора задает интерфейс [RuleInterface](../rule-interface/index.md): `__construct(AccessibleController $controller)`. [Фабрика по умолчанию](../factory/rule-controller-factory/create-from-action.md) передает в конструктор только контроллер. Если правило объявляет свой конструктор, вызовите в нем `parent::__construct($controller)`. Без этого вызова свойства `$controller` и `$user` будут равны `null`.

### Что реализовать

Наследник реализует метод [execute](execute.md):

```php
abstract public function execute(?AccessibleItem $item = null, $params = null): bool;
```

Пример правила с контроллером — на странице метода [execute](execute.md).

## Смотрите также

- [AccessibleController](../../accessible-controller/index.md)
- [BaseAccessController](../../base-access-controller/index.md)
- [RuleControllerFactory](../factory/rule-controller-factory/index.md)
- [AccessibleItem](../../accessible-item/index.md)
- [UserModel](../../user/user-model/index.md)
- [Права доступа к задачам](../../../../../modules/tasks/permissions.md)
