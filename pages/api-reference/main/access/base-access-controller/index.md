---
title: BaseAccessController — базовый контроллер доступа
description: Абстрактный класс Bitrix\Main\Access\BaseAccessController — основа контроллера доступа. Проверяет право пользователя на действие с объектом через классы правил и строит фильтр для выборки доступных записей. Свой контроллер доступа пишут наследником.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Access`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `BaseAccessController` — базовый класс для контроллеров доступа. Контроллер отвечает, может ли пользователь выполнить действие с объектом, например прочитать или изменить документ. Класс реализует интерфейс [AccessibleController](../accessible-controller/index.md).

Класс абстрактный. Свой контроллер доступа пишут наследником, например так устроены `Bitrix\Tasks\Access\TaskAccessController` в модуле `tasks`, `Bitrix\Catalog\Access\AccessController` в модуле `catalog` и `Bitrix\Main\UserField\Access\UserFieldAccessController` в модуле `main`.

Сам контроллер правила не содержит. Он находит класс правила по строке действия и передает правилу модель объекта. Модель пользователя правило получает из контроллера методом [getUser](get-user.md). Перед проверкой и после нее контроллер отправляет события, и обработчики событий могут заменить ответ правила. Как устроены события, описано на странице метода [check](check.md).

Пример готового контроллера — в статье [Права доступа к задачам](../../../../modules/tasks/permissions.md).

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [getInstance](get-instance.md) | Возвращает объект контроллера для пользователя и создает его при первом вызове | |
| [can](can.md) | Проверяет право пользователя на действие с объектом по идентификаторам. Статический метод | |
| [getUser](get-user.md) | Возвращает модель пользователя, для которого создан контроллер | |
| [checkByItemId](check-by-item-id.md) | Загружает модель объекта по идентификатору и проверяет право на действие | |
| [check](check.md) | Проверяет право на действие с моделью объекта | |
| [batchCheck](batch-check.md) | Проверяет несколько действий с одной моделью объекта | |
| [getEntityFilter](get-entity-filter.md) | Возвращает фильтр, который оставляет в выборке только доступные пользователю записи | |

## Как написать свой контроллер

Контроллер состоит из класса-наследника `BaseAccessController`, классов правил и, если нужна выборка доступных записей, классов фильтров. Модели пользователя и объекта контроллер получает из двух методов наследника.

### Методы наследника

Наследник реализует два абстрактных защищенных метода:

- `loadUser(int $userId): AccessibleUser` — возвращает модель пользователя. Модель реализует интерфейс [AccessibleUser](../user/accessible-user/index.md), основа для нее — класс [UserModel](../user/user-model/index.md). Конструктор контроллера вызывает метод один раз.
- `loadItem(?int $itemId = null): ?AccessibleItem` — возвращает модель объекта по идентификатору. Модель реализует интерфейс [AccessibleItem](../accessible-item/index.md). Метод [checkByItemId](check-by-item-id.md) вызывает его перед проверкой.

Если наследник объявляет свой конструктор, вызовите в нем `parent::__construct($userId)`. Конструктор базового класса загружает модель пользователя и создает [фабрику правил](../rule/factory/rule-controller-factory/index.md) и фабрику фильтров.

### Правила

Правило — класс, который отвечает на вопрос о праве для одного действия. Класс правила реализует интерфейс [RuleInterface](../rule/rule-interface/index.md), обычно наследует [AbstractRule](../rule/abstract-rule/index.md) и реализует метод `execute(?AccessibleItem $item = null, $params = null): bool`.

[Фабрика правил по умолчанию](../rule/factory/rule-controller-factory/index.md) строит имя класса из строки действия и ищет его в пространстве имен `<пространство имен класса контроллера>\Rule`. Для контроллера `Demo\Access\DocumentAccessController` и действия `document_edit` фабрика ищет класс `Demo\Access\Rule\DocumentEditRule`. Если класса нет или он не реализует [RuleInterface](../rule/rule-interface/index.md), фабрика возвращает `null`, и методы проверки выбрасывают исключение `Bitrix\Main\Access\Exception\UnknownActionException`.

### Фильтры

Фильтр строит условие выборки, в которую попадают только доступные пользователю записи. Класс фильтра реализует интерфейс [AccessFilter](../filter/access-filter/index.md), обычно наследует [AbstractAccessFilter](../filter/abstract-access-filter/index.md). Фабрика фильтров ищет класс так же, как фабрика правил, но с суффиксом `Filter` в пространстве имен `<пространство имен контроллера>\Filter`. Метод [getEntityFilter](get-entity-filter.md) возвращает фильтр.

Контроллер хранит фабрики в защищенных свойствах `$ruleFactory` и `$filterFactory`. Чтобы искать правила и фильтры по-другому, присвойте свойствам свои фабрики в конструкторе наследника после вызова `parent::__construct($userId)`. Фабрика правил реализует интерфейс [RuleFactory](../rule/rule-factory/index.md), фабрика фильтров — [FilterFactory](../filter/filter-factory/index.md).

**Пример.** Код объявляет контроллер документов с моделью пользователя, моделью документа и правилом `document_edit`, затем проверяет право двух пользователей изменить документ `10`:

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

    final class DocumentModel implements AccessibleItem
    {
        // владельцы документов: идентификатор документа => идентификатор пользователя
        private const OWNERS = [10 => 1, 11 => 2];

        private int $id = 0;
        private int $ownerId = 0;

        public static function createFromId(int $itemId): AccessibleItem
        {
            $model = new self();
            $model->id = $itemId;
            $model->ownerId = self::OWNERS[$itemId] ?? 0;

            return $model;
        }

        public function getId(): int
        {
            return $this->id;
        }

        public function getOwnerId(): int
        {
            return $this->ownerId;
        }
    }

    final class DocumentAccessController extends BaseAccessController
    {
        protected function loadItem(?int $itemId = null): ?AccessibleItem
        {
            return $itemId ? DocumentModel::createFromId($itemId) : null;
        }

        protected function loadUser(int $userId): AccessibleUser
        {
            return DemoUserModel::createFromId($userId);
        }
    }
}

namespace Demo\Access\Rule
{
    use Bitrix\Main\Access\AccessibleItem;
    use Bitrix\Main\Access\Rule\AbstractRule;
    use Demo\Access\DocumentModel;

    final class DocumentEditRule extends AbstractRule
    {
        public function execute(?AccessibleItem $item = null, $params = null): bool
        {
            return $item instanceof DocumentModel
                && $item->getOwnerId() === $this->user->getUserId();
        }
    }
}

namespace
{
    use Demo\Access\DocumentAccessController;

    var_export(DocumentAccessController::can(1, 'document_edit', 10));
    echo ' ';
    var_export(DocumentAccessController::can(2, 'document_edit', 10));
}
```

Код выведет `true false`.

Пример объявляет все классы в одном файле, чтобы его можно было запустить целиком.

## Смотрите также

- [AccessibleController](../accessible-controller/index.md)
- [UserModel](../user/user-model/index.md)
- [AccessibleItem](../accessible-item/index.md)
- [RuleControllerFactory](../rule/factory/rule-controller-factory/index.md)
- [Права доступа к задачам](../../../../modules/tasks/permissions.md)
