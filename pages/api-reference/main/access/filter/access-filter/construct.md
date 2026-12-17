---
title: Создать фильтр для контроллера AccessFilter::__construct
description: Интерфейс AccessFilter объявляет конструктор с одним параметром — объектом контроллера доступа. Фабрика фильтров создает реализацию и передает в конструктор этот объект.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Интерфейс `AccessFilter` объявляет конструктор, поэтому все реализации создаются одинаково — с объектом контроллера доступа. На эту сигнатуру опирается [фабрика фильтров](../filter-factory/index.md). Она создает объект класса фильтра рефлексией и передает в конструктор контроллер, для которого строит фильтр.

Сигнатура метода в интерфейсе `Bitrix\Main\Access\Filter\AccessFilter`:

```php
public function __construct(AccessibleController $controller);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| controller\* | `Bitrix\Main\Access\AccessibleController` | Задает объект контроллера доступа, который создает фильтр. Через контроллер реализация получает модель пользователя и проверяет другие действия |

## Особенности

- Фабрика фильтров по умолчанию создает объект через рефлексию классом `ReflectionClass` и передает один аргумент — контроллер. Другие аргументы фабрика не передает, поэтому конструктор реализации получает контроллер при создании через фабрику.
- Контроллер создает фильтр в методе [getEntityFilter](../../base-access-controller/get-entity-filter.md) и передает ему самого себя.
- Наследник [AbstractAccessFilter](../abstract-access-filter/index.md) вызывает конструктор базового класса и сохраняет контроллер в свойстве `$controller`, а модель пользователя — в свойстве `$user`. Модель класс получает методом контроллера [getUser](../../accessible-controller/get-user.md).
- Если реализация объявляет свой конструктор, вызовите в нем `parent::__construct($controller)`. Без этого вызова конструктор базового класса не выполнится, а свойства `$controller` и `$user` объявлены типизированными и заполняются только в нем. Обращение к `$this->user` в методе `getFilter` завершится ошибкой `Error`.

## Примеры

**Пример.** Код объявляет фильтр наследником [AbstractAccessFilter](../abstract-access-filter/index.md) и создает его с контроллером пользовательских полей модуля `main`. В методе `getFilter` фильтр берет идентификатор пользователя из сохраненной модели:

```php
<?php
namespace
{
    require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';
}

namespace Demo\Access
{
    use Bitrix\Main\Access\Filter\AbstractAccessFilter;

    final class DemoFilter extends AbstractAccessFilter
    {
        public function getFilter(string $entity, array $params = []): array
        {
            return ['=ID' => $this->user->getUserId()];
        }
    }
}

namespace
{
    use Bitrix\Main\UserField\Access\UserFieldAccessController;
    use Demo\Access\DemoFilter;

    $controller = new UserFieldAccessController(1);
    $filter = new DemoFilter($controller);

    echo json_encode($filter->getFilter('document'));
}
```

Код выведет `{"=ID":1}`.

## Смотрите также

- [AccessFilter::getFilter](get-filter.md)
- [FilterFactory](../filter-factory/index.md)
- [BaseAccessController::getEntityFilter](../../base-access-controller/get-entity-filter.md)
