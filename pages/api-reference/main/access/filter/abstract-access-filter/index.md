---
title: AbstractAccessFilter — основа фильтра доступа
description: Абстрактный класс Bitrix\Main\Access\Filter\AbstractAccessFilter реализует интерфейс AccessFilter и хранит контроллер доступа и модель пользователя. Наследник реализует метод getFilter.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Access\Filter`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `AbstractAccessFilter` — готовая основа для своего фильтра выборки по правам. Наследник реализует один метод [getFilter](../access-filter/get-filter.md), а контроллер и модель пользователя класс получает сам. Фильтр создает [фабрика фильтров](../filter-factory/index.md): она передает в конструктор контроллер, для которого строит фильтр, поэтому реализовывать конструктор не нужно.

## Что класс делает за наследника

Класс реализует интерфейс [AccessFilter](../access-filter/index.md). Наследнику он дает три вещи:

- защищенные типизированные свойства `$controller` и `$user`. В `$controller` лежит контроллер доступа, в `$user` — модель пользователя, для которого создан контроллер;
- конструктор. Он принимает объект `Bitrix\Main\Access\AccessibleController` и заполняет оба свойства, модель пользователя получает методом контроллера [getUser](../../accessible-controller/get-user.md);
- объявление абстрактного метода `getFilter`. Тело метода пишет наследник.

Свойства типизированы, поэтому обращение к ним до конструктора завершится ошибкой `Error`. Если наследник объявляет свой конструктор, вызовите в нем `parent::__construct($controller)`, подробности — на странице [конструктора интерфейса](../access-filter/construct.md).

## Что реализовать наследнику

Наследник реализует метод [getFilter](../access-filter/get-filter.md). Метод получает имя объекта выборки и дополнительные параметры, а возвращает массив условий фильтра ORM. В наследнике доступны `$this->controller` и `$this->user`, например так строят условие по идентификатору пользователя.

## Примеры

**Пример.** Код объявляет фильтр для действия `demo_read` наследником `AbstractAccessFilter` и контроллер, который создает фильтр фабрикой по умолчанию. Фильтр строит условие по модели пользователя из базового класса. Затем код запрашивает фильтр у контроллера и проверяет, что фильтр есть:

```php
<?php
namespace
{
    require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';
}

namespace Demo\Access
{
    use Bitrix\Main\Access\AccessibleItem;
    use Bitrix\Main\Access\BaseAccessController;
    use Bitrix\Main\Access\User\AccessibleUser;
    use Bitrix\Main\Access\User\UserModel;

    final class DemoUserModel extends UserModel
    {
        public function __construct(int $userId)
        {
            $this->setUserId($userId);
        }

        public function getRoles(): array
        {
            return [];
        }

        public function getPermission(string $permissionId): ?int
        {
            return null;
        }
    }

    final class DemoAccessController extends BaseAccessController
    {
        protected function loadItem(?int $itemId = null): ?AccessibleItem
        {
            return null;
        }

        protected function loadUser(int $userId): AccessibleUser
        {
            return new DemoUserModel($userId);
        }
    }
}

namespace Demo\Access\Filter
{
    use Bitrix\Main\Access\Filter\AbstractAccessFilter;

    final class DemoReadFilter extends AbstractAccessFilter
    {
        public function getFilter(string $entity, array $params = []): array
        {
            return ['=CREATED_BY' => $this->user->getUserId()];
        }
    }
}

namespace
{
    use Demo\Access\DemoAccessController;

    $controller = new DemoAccessController(1);
    $filter = $controller->getEntityFilter('demo_read', 'document');

    if ($filter === null)
    {
        // Фильтра для действия нет, доступ не выдаем
        $filter = ['=ID' => null];
    }

    echo json_encode($filter);
}
```

Код выведет `{"=CREATED_BY":1}`.

## Смотрите также

- [AccessFilter](../access-filter/index.md)
- [AccessFilter::getFilter](../access-filter/get-filter.md)
- [AccessFilter::__construct](../access-filter/construct.md)
- [FilterFactory](../filter-factory/index.md)
- [BaseAccessController::getEntityFilter](../../base-access-controller/get-entity-filter.md)
