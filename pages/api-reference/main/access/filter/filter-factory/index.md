---
title: FilterFactory — фабрика фильтров доступа
description: Интерфейс Bitrix\Main\Access\Filter\FilterFactory объявляет метод, который создает фильтр доступа для действия по объекту контроллера прав.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Access\Filter`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Интерфейс `FilterFactory` задает контракт фабрики фильтров доступа. По строке действия и объекту контроллера прав фабрика возвращает фильтр, который ограничивает выборку записей правами пользователя. Контроллер [BaseAccessController](../../base-access-controller/index.md) создает фабрику по умолчанию в конструкторе и хранит ее в защищенном свойстве `$filterFactory`, а метод [getEntityFilter](../../base-access-controller/get-entity-filter.md) получает у фабрики фильтр для действия.

Свою реализацию пишут, когда контроллеру нужен другой способ выбрать класс фильтра. Наследник `BaseAccessController` присваивает ее свойству `$filterFactory` в конструкторе после вызова `parent::__construct($userId)`.

## Методы интерфейса

| Метод | Описание | С версии |
| --- | --- | --- |
| [createFromAction](create-from-action.md) | Создает фильтр доступа для действия или возвращает `null` | |

## Реализации

Интерфейс реализуют фабрики, которые выбирают класс фильтра по-своему.

| Класс | Описание |
| --- | --- |
| `Bitrix\Main\Access\Filter\Factory\FilterControllerFactory` | Фабрика по умолчанию. Строит имя класса из строки действия и ищет класс в пространстве имен `<пространство имен контроллера>\Filter`. Контроллер создает ее в конструкторе |
| `Bitrix\Catalog\Access\Filter\Factory\CatalogFilterFactory` | Реализация модуля `catalog`. Берет класс фильтра из карты действий |

## Как реализовать фабрику

Реализация интерфейса объявляет метод `createFromAction` и возвращает объект, класс которого реализует интерфейс [Bitrix\Main\Access\Filter\AccessFilter](../access-filter/index.md), либо `null`, если фильтра для действия нет. Контракт [AccessFilter](../access-filter/index.md) требует передать объект контроллера в конструктор фильтра, поэтому фабрика создает фильтр с этим аргументом.

Свойство `$filterFactory` типизировано интерфейсом `FilterFactory`, поэтому присвоить ему можно только объект класса, который реализует этот интерфейс. Класс с методом `createFromAction`, но без `implements FilterFactory`, вызовет `TypeError`.

**Пример.** Код объявляет фабрику, которая отдает фильтр только для действия `document_read`, и контроллер, который использует эту фабрику. Код запрашивает фильтр для действия `document_read` и проверяет, что для действия `document_edit` фильтра нет.

```php
<?php
namespace
{
    require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';
}

namespace Demo\Access
{
    use Bitrix\Main\Access\AccessibleController;
    use Bitrix\Main\Access\AccessibleItem;
    use Bitrix\Main\Access\BaseAccessController;
    use Bitrix\Main\Access\Filter\AccessFilter;
    use Bitrix\Main\Access\Filter\FilterFactory;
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

    final class DocumentReadFilter implements AccessFilter
    {
        private int $userId;

        public function __construct(AccessibleController $controller)
        {
            $this->userId = $controller->getUser()->getUserId();
        }

        public function getFilter(string $entity, array $params = []): array
        {
            return ['=CREATED_BY' => $this->userId];
        }
    }

    final class DocumentFilterFactory implements FilterFactory
    {
        public function createFromAction(string $action, AccessibleController $controller): ?AccessFilter
        {
            if ($action !== 'document_read')
            {
                return null;
            }

            return new DocumentReadFilter($controller);
        }
    }

    final class DocumentAccessController extends BaseAccessController
    {
        public function __construct(int $userId)
        {
            parent::__construct($userId);
            $this->filterFactory = new DocumentFilterFactory();
        }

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

namespace
{
    use Demo\Access\DocumentAccessController;
    use Demo\Access\DocumentFilterFactory;

    $controller = new DocumentAccessController(1);

    echo json_encode($controller->getEntityFilter('document_read', 'document'));
    echo ' ';
    var_export((new DocumentFilterFactory())->createFromAction('document_edit', $controller));
}
```

Код выведет `{"=CREATED_BY":1} NULL`.

## Смотрите также

- [AccessFilter](../access-filter/index.md)
- [BaseAccessController::getEntityFilter](../../base-access-controller/get-entity-filter.md)
- [AccessibleController::getEntityFilter](../../accessible-controller/get-entity-filter.md)
- [AccessibleController](../../accessible-controller/index.md)
