---
title: Получить фильтр доступных записей AccessFilter::getFilter
description: Метод AccessFilter::getFilter объявляет контракт фильтра доступа — вернуть условия фильтра ORM для объекта выборки по правам пользователя.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод объявлен в интерфейсе, тела у него нет. Контракт задает, что реализация получает имя объекта выборки и дополнительные параметры, а возвращает массив условий фильтра ORM. Контроллер вызывает метод в [BaseAccessController::getEntityFilter](../../base-access-controller/get-entity-filter.md) и возвращает его результат вызывающему коду.

Сигнатура метода в интерфейсе `Bitrix\Main\Access\Filter\AccessFilter`:

```php
public function getFilter(string $entity, array $params = []): array;
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| entity\* | `string` | Задает объект выборки, для которого нужен фильтр. Докблок метода `getEntityFilter` контроллера советует передавать имя класса ORM-таблицы. По этому значению реализация выбирает набор условий |
| params | `array` | Задает дополнительные данные для фильтра. По умолчанию — пустой массив. Контроллер добавляет в массив ключ `action` со строкой действия |

## Возвращаемое значение

Метод возвращает массив условий фильтра ORM. Массив передают в ключ `filter` метода `getList`, и выборка возвращает только доступные записи.

Значение зависит от прав пользователя. Пустой массив означает отсутствие фильтрации, так реализация отвечает на полный доступ. Заведомо ложное условие означает, что недоступна ни одна запись. Состав условий задает реализация, интерфейс его не ограничивает.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\Access\Filter\UnknownEntityException` | Реализация получила объект выборки, для которого не умеет строить фильтр |

Исключение объявлено в докблоке интерфейса и не обязательно для каждой реализации. Контроллер исключение не перехватывает, поэтому оно доходит до кода, который запросил фильтр.

## Особенности

- Один фильтр обслуживает несколько объектов. Реализация разбирает значение `$entity` и возвращает свой набор условий для каждого объекта.
- Ключ `action` в массиве `$params` добавляет контроллер. Реализация читает его, чтобы построить условия для конкретного действия.
- При полном доступе реализация возвращает пустой массив. Так поступает фильтр складских документов для администратора.
- Если доступ закрыт, реализация возвращает условие, которому не соответствует ни одна запись. Фильтр складских документов возвращает в этом случае условие `=ID => null`.
- Условия записывают в формате фильтра ORM, например `=DOC_TYPE` или `=ID`. Такой массив передают в `getList` без преобразования.
- Реализация строит условия и может сама проверять права через контроллер. Фильтр складских документов вызывает `check` для каждого типа документа и собирает условия из разрешенных типов. Ограничение выборки действует, пока массив условий передан в запрос.

## Примеры

**Пример.** Код объявляет контроллер доступа и фильтр для действия `group_read`. Фильтр отбирает группы, в которых состоит пользователь контроллера, и обслуживает две таблицы — группы и связи пользователей с группами. Затем код получает у контроллера фильтр для каждой таблицы и проверяет, что фильтр есть, а после передает условия в метод `getList`:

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
    use Bitrix\Main\Access\Filter\UnknownEntityException;
    use Bitrix\Main\GroupTable;
    use Bitrix\Main\UserGroupTable;

    final class GroupReadFilter extends AbstractAccessFilter
    {
        public function getFilter(string $entity, array $params = []): array
        {
            $rows = UserGroupTable::getList([
                'select' => ['GROUP_ID'],
                'filter' => ['=USER_ID' => $this->user->getUserId()],
            ])->fetchAll();

            $groupIds = array_column($rows, 'GROUP_ID');

            if ($entity === GroupTable::class)
            {
                return ['=ID' => $groupIds];
            }

            if ($entity === UserGroupTable::class)
            {
                return ['=USER_ID' => $this->user->getUserId()];
            }

            throw new UnknownEntityException($entity, $this);
        }
    }
}

namespace
{
    use Bitrix\Main\GroupTable;
    use Bitrix\Main\UserGroupTable;
    use Demo\Access\DemoAccessController;

    $controller = new DemoAccessController(1);

    $groupFilter = $controller->getEntityFilter('group_read', GroupTable::class);

    if ($groupFilter === null)
    {
        // Фильтра для действия нет, доступ не выдаем
        $groupFilter = ['=ID' => null];
    }

    $groups = GroupTable::getList([
        'select' => ['ID', 'NAME'],
        'filter' => $groupFilter,
    ])->fetchAll();

    $linkFilter = $controller->getEntityFilter('group_read', UserGroupTable::class);

    if ($linkFilter === null)
    {
        // Фильтра для действия нет, доступ не выдаем
        $linkFilter = ['=ID' => null];
    }

    $links = UserGroupTable::getList([
        'select' => ['GROUP_ID'],
        'filter' => $linkFilter,
    ])->fetchAll();

    echo json_encode(array_column($groups, 'NAME'), JSON_UNESCAPED_UNICODE);
    echo ' ' . count($links);
}
```

Код выведет имена групп, в которых состоит пользователь `1`, и число связей этого пользователя с группами. Числа зависят от данных установки.

**Например:**

```text
["Администраторы","Пользователи, имеющие право голосовать за рейтинг","Пользователи имеющие право голосовать за авторитет"] 3
```

`null` от `getEntityFilter` означает, что фильтра для действия нет, и выборку без условий в этом случае не делают.

Если запросить фильтр для таблицы, которую фильтр не обслуживает, метод выбросит `UnknownEntityException`. Например, так произойдет при запросе `getFilter` для `Bitrix\Main\UserTable::class`.

## Смотрите также

- [AccessFilter](index.md)
- [AccessFilter::__construct](construct.md)
- [BaseAccessController::getEntityFilter](../../base-access-controller/get-entity-filter.md)
- [FilterFactory](../filter-factory/index.md)
