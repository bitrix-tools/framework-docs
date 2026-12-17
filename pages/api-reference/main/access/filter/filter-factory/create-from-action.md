---
title: Создать фильтр доступа по действию FilterFactory::createFromAction
description: Метод FilterFactory::createFromAction объявляет контракт фабрики фильтров доступа — вернуть фильтр для действия и объекта контроллера прав либо null, если фильтра нет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод объявлен в интерфейсе, тела у него нет. Контракт задает, что реализация получает строку действия и объект контроллера прав и возвращает объект фильтра доступа либо `null`. Контроллер [BaseAccessController](../../base-access-controller/index.md) объявляет свойство `$filterFactory` с типом `FilterFactory` и создает `FilterControllerFactory` в конструкторе, наследник может присвоить свойству свою реализацию. Метод [getEntityFilter](../../base-access-controller/get-entity-filter.md) вызывает `createFromAction` и при `null` возвращает `null` вместо массива условий, пустой массив условий он не создает.

Сигнатура метода в интерфейсе `Bitrix\Main\Access\Filter\FilterFactory`:

```php
public function createFromAction(string $action, AccessibleController $controller): ?AccessFilter;
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| action\* | `string` | Задает действие, для которого нужен фильтр, например `document_read`. Значение использует реализация |
| controller\* | `Bitrix\Main\Access\AccessibleController` | Задает объект контроллера прав. Реализация по умолчанию берет у его класса пространство имен, а объект передает в конструктор фильтра |

## Возвращаемое значение

Метод возвращает объект класса, который реализует интерфейс [Bitrix\Main\Access\Filter\AccessFilter](../access-filter/index.md), либо `null`. Возможность вернуть `null` объявлена в сигнатуре через тип `?AccessFilter`. Состав фильтра задает его класс, а метод [AccessFilter::getFilter](../access-filter/get-filter.md) возвращает массив условий для выборки.

Реализация по умолчанию возвращает `null` в двух случаях. Если класса фильтра нет или если класс не реализует интерфейс [AccessFilter](../access-filter/index.md), метод возвращает `null`. В остальных случаях он создает объект класса фильтра и передает контроллер в конструктор.

## Как реализация по умолчанию выбирает класс

Интерфейс не задает способ, которым реализация выбирает класс фильтра. Дальше описано поведение реализации по умолчанию — `Bitrix\Main\Access\Filter\Factory\FilterControllerFactory`.

1. Имя класса фабрика строит из строки действия. Строку она делит по символу `_`, каждую часть приводит к нижнему регистру с заглавной первой буквой, склеивает части и добавляет суффикс `Filter`.
2. Класс фабрика ищет в пространстве имен `<пространство имен класса контроллера>\Filter`. Для контроллера `Demo\Access\DocumentAccessController` и действия `document_read` она ищет класс `Demo\Access\Filter\DocumentReadFilter`.
3. Наличие класса фабрика проверяет функцией `class_exists`, поэтому срабатывает автозагрузка.
4. Объект фильтра фабрика создает при каждом вызове заново и передает в конструктор объект контроллера.

## Примеры

**Пример.** Код объявляет контроллер и фильтр для действия `document_read` в пространстве имен `Filter`, затем создает фабрику по умолчанию и запрашивает у нее фильтры для двух действий:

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

    final class DocumentAccessController extends BaseAccessController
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

    final class DocumentReadFilter extends AbstractAccessFilter
    {
        public function getFilter(string $entity, array $params = []): array
        {
            return ['=ID' => 0];
        }
    }
}

namespace
{
    use Bitrix\Main\Access\Filter\Factory\FilterControllerFactory;
    use Demo\Access\DocumentAccessController;

    $controller = new DocumentAccessController(1);
    $factory = new FilterControllerFactory();

    $filter = $factory->createFromAction('document_read', $controller);
    echo get_class($filter) . "\n";

    var_export($factory->createFromAction('document_edit', $controller));
}
```

Код выведет:

```text
Demo\Access\Filter\DocumentReadFilter
NULL
```

Для действия `document_edit` фабрика искала класс `Demo\Access\Filter\DocumentEditFilter`, которого нет, и вернула `null`.

## Смотрите также

- [AccessFilter](../access-filter/index.md)
- [FilterFactory](index.md)
- [BaseAccessController::getEntityFilter](../../base-access-controller/get-entity-filter.md)
- [AccessibleController::getEntityFilter](../../accessible-controller/get-entity-filter.md)
