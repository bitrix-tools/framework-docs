---
title: Получить фильтр доступных записей BaseAccessController::getEntityFilter
description: Метод BaseAccessController::getEntityFilter возвращает фильтр, который оставляет в выборке только записи, доступные пользователю контроллера для действия.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `BaseAccessController::getEntityFilter` возвращает фильтр для выборки записей, доступных пользователю контроллера для действия. Метод находит класс фильтра по строке действия и возвращает результат его метода `getFilter`.

Сигнатура метода в классе `Bitrix\Main\Access\BaseAccessController`:

```php
public function getEntityFilter(string $action, string $entityName, $params = null): ?array
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| action\* | `string` | Строка действия, например `document_read`. По строке контроллер находит класс фильтра |
| entityName\* | `string` | Имя набора записей, для которого нужен фильтр. Метод передает его в `getFilter` первым аргументом. Докблок интерфейса `Bitrix\Main\Access\AccessibleController` советует передавать имя ORM-класса таблицы |
| params | `mixed` | Данные для фильтра. По умолчанию — `null` |

## Возвращаемое значение

Метод возвращает массив, который вернул метод `getFilter` класса фильтра. Состав массива задает класс фильтра.

Если класса фильтра для действия нет или класс не реализует интерфейс [AccessFilter](../filter/access-filter/index.md), метод возвращает `null`.

## Особенности

- Метод приводит `params` к массиву и добавляет ключ `action` со строкой действия. Значение `null` превращается в пустой массив. Если в `params` уже есть ключ `action`, метод заменяет его значение.
- Фабрика фильтров по умолчанию ищет класс `<пространство имен контроллера>\Filter\<Действие>Filter`. Строку действия фабрика преобразует так же, как для правил: `document_read` превращается в `DocumentReadFilter`.
- Докблок интерфейса [AccessFilter](../filter/access-filter/index.md) описывает соглашение для класса фильтра. Если у пользователя полный доступ, фильтр может вернуть пустой массив. Если доступа нет, фильтр может вернуть условие, которому не соответствует ни одна запись.
- Метод не перехватывает исключения класса фильтра. Докблок [AccessFilter](../filter/access-filter/index.md) допускает исключение `Bitrix\Main\Access\Filter\UnknownEntityException`, если фильтр не знает набор записей из `entityName`.

## Примеры

**Пример.** Код объявляет контроллер документов с фильтром для действия `document_read`. Фильтр оставляет в выборке документы, автор которых — пользователь контроллера. Код получает фильтр для пользователя `1`, затем запрашивает фильтр для действия `document_edit`, у которого класса фильтра нет:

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
            return DemoUserModel::createFromId($userId);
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
            return ['=CREATED_BY' => $this->user->getUserId()];
        }
    }
}

namespace
{
    use Demo\Access\DocumentAccessController;

    $controller = DocumentAccessController::getInstance(1);

    echo json_encode($controller->getEntityFilter('document_read', 'document'));
    echo ' ';
    var_export($controller->getEntityFilter('document_edit', 'document'));
}
```

Код выведет `{"=CREATED_BY":1} NULL`.

Чтобы выбрать доступные записи, передайте фильтр в ключ `filter` метода `getList` ORM-класса.

## Смотрите также

- [BaseAccessController::check](check.md)
- [DataManager](../../orm/data/data-manager/index.md)
