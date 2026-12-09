---
title: Получить контроллер доступа для пользователя BaseAccessController::getInstance
description: Статический метод BaseAccessController::getInstance возвращает объект контроллера доступа для пользователя и создает его при первом вызове.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `BaseAccessController::getInstance` возвращает объект контроллера доступа для пользователя. Первый вызов с идентификатором пользователя создает объект, следующие вызовы с тем же идентификатором возвращают тот же объект.

Сигнатура метода в классе `Bitrix\Main\Access\BaseAccessController`:

```php
public static function getInstance($userId): static
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userId\* | `mixed` | Идентификатор пользователя, для которого нужен контроллер. Метод не приводит значение к `int` и передает его в конструктор, который принимает `int` |

## Возвращаемое значение

Метод возвращает объект того класса-наследника, у которого его вызвали.

## Особенности

- Метод хранит созданные объекты в статическом свойстве отдельно для каждого класса-наследника и каждого идентификатора пользователя. Статический метод [can](can.md) получает контроллер через `getInstance`, поэтому работает с тем же объектом.
- Контроллер загружает модель пользователя один раз, в конструкторе. Повторный вызов `getInstance` модель не перезагружает.
- Вызывайте метод у класса-наследника. Класс `BaseAccessController` абстрактный, и вызов `BaseAccessController::getInstance()` завершается ошибкой PHP.

## Примеры

**Пример.** Код объявляет контроллер документов, получает контроллер для пользователя `1` дважды и для пользователя `2` один раз и сравнивает объекты:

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

namespace
{
    use Demo\Access\DocumentAccessController;

    $first = DocumentAccessController::getInstance(1);
    $second = DocumentAccessController::getInstance(1);
    $other = DocumentAccessController::getInstance(2);

    var_export($first === $second);
    echo ' ';
    var_export($first === $other);
}
```

Код выведет `true false`.

## Смотрите также

- [BaseAccessController::can](can.md)
- [BaseAccessController::getUser](get-user.md)
