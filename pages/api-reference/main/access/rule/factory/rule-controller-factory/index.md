---
title: RuleControllerFactory — фабрика правил доступа
description: Класс Bitrix\Main\Access\Rule\Factory\RuleControllerFactory — фабрика правил по умолчанию в подсистеме прав. Находит класс правила по строке действия и пространству имен контроллера и создает его объект.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Access\Rule\Factory`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `RuleControllerFactory` — фабрика правил по умолчанию. Контроллер [BaseAccessController](../../../base-access-controller/index.md) создает ее в конструкторе и хранит в защищенном свойстве `$ruleFactory`. Метод контроллера [check](../../../base-access-controller/check.md) получает у фабрики объект правила для действия, например `user_field_view`, и вызывает его метод [execute](../../abstract-rule/execute.md). Методы `can`, `checkByItemId` и `batchCheck` проверяют право через `check`.

Фабрика строит имя класса правила из строки действия. Строку она делит по символу `_`, каждую часть переводит в нижний регистр с заглавной первой буквой, склеивает части и добавляет суффикс `Rule`. Класс фабрика ищет в пространстве имен `<пространство имен класса контроллера>\Rule`. Например, для контроллера `Bitrix\Main\UserField\Access\UserFieldAccessController` и действия `user_field_view` фабрика создает объект `Bitrix\Main\UserField\Access\Rule\UserFieldViewRule`.

Модули наследуют фабрику, чтобы искать правила по-другому, например подставлять общее правило, если для действия нет своего класса. Обычно контроллер модуля присваивает свою фабрику свойству `$ruleFactory` в конструкторе после вызова `parent::__construct($userId)`.

Класс реализует интерфейс [RuleFactory](../../rule-factory/index.md). Интерфейс объявляет один метод — `createFromAction`.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [createFromAction](create-from-action.md) | Создает объект правила для действия или возвращает `null` | |

## Как написать наследника {#extend}

Наследник переопределяет защищенные методы или константу.

| Элемент | Назначение |
| --- | --- |
| `protected function getClassName(string $action, AccessibleController $controller): ?string` | Возвращает полное имя класса правила для действия. Если метод вернул `null`, [createFromAction](create-from-action.md) возвращает `null` |
| `protected function getNamespace(AccessibleController $controller): string` | Возвращает пространство имен правил с завершающим символом `\`. По умолчанию это пространство имен класса контроллера и вложенное пространство с именем из константы `SUFFIX` |
| `protected const SUFFIX = 'Rule'` | Задает суффикс имени класса правила и имя вложенного пространства имен правил |

## Наследники {#inheritors}

Все наследники, кроме `IblockRuleFactory`, переопределяют метод `getClassName`. Классы модулей `note`, `biconnector` и `bizproc` объявлены как `final`.

| Класс | Модуль | Отличия от базового класса |
| --- | --- | --- |
| `Bitrix\Catalog\Access\Rule\Factory\CatalogRuleFactory` | `catalog` | Берет имя правила из словаря действий модуля. Если действия нет в словаре, возвращает `null`. Если класса правила нет, возвращает правило `BaseRule` |
| `Bitrix\Catalog\Access\IblockRule\Factory\IblockRuleFactory` | `catalog` | Наследует `CatalogRuleFactory` и задает константу `SUFFIX` со значением `IblockRule`. Ищет правила в пространстве имен `Bitrix\Catalog\Access\IblockRule`, запасное правило — `BaseIblockRule`. Контроллер модуля хранит эту фабрику в отдельном свойстве и использует для проверки доступа к инфоблокам |
| `Bitrix\HumanResources\Access\Rule\Factory\RuleFactory` | `humanresources` | Берет имя правила из словаря действий модуля. Если класса правила нет, выбирает общее правило по типу права. Если действия нет в словаре или в карте прав, возвращает `null` |
| `Bitrix\Mail\Access\Rule\Factory\RuleFactory` | `mail` | Берет имя правила из словаря действий модуля. Если класса правила нет, выбирает общее правило по типу права. Если действия нет в словаре или в карте прав, возвращает `null` |
| `Bitrix\Sign\Access\Rule\Factory\SignRuleFactory` | `sign` | Берет имя правила из словаря действий модуля. Если действия нет в словаре, возвращает `null`. Если класса правила нет, возвращает правило `BaseRule`. Контроллер модуля хранит фабрику в своем закрытом свойстве и переопределяет метод `check` |
| `Bitrix\Note\Internal\Access\Rule\Factory\NoteRuleFactory` | `note` | Удаляет из действия префикс модуля `note_`. Если класса правила нет, возвращает правило `BaseRule` |
| `Bitrix\BIConnector\Access\Rule\Factory\BIConstructorRuleFactory` | `biconnector` | Удаляет из действия префикс модуля `bic_`. Если класса правила нет, выбирает правило `DashboardRule`, `TableRule` или `BaseRule` по частям действия |
| `Bitrix\Bizproc\Internal\Access\Rule\Factory\RuleFactory` | `bizproc` | Возвращает правило `Bitrix\Bizproc\Internal\Access\Rule\BaseRule` для любого действия |

## Пример

**Пример.** Код объявляет наследника фабрики, который понимает действие `user_field_read` как другое название действия `user_field_view`. Затем код получает правило для `user_field_read` у наследника и у базовой фабрики:

```php
<?php
use Bitrix\Main\Access\AccessibleController;
use Bitrix\Main\Access\Rule\Factory\RuleControllerFactory;
use Bitrix\Main\UserField\Access\UserFieldAccessController;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoRuleFactory extends RuleControllerFactory
{
    private const ALIASES = [
        'user_field_read' => 'user_field_view',
    ];

    protected function getClassName(string $action, AccessibleController $controller): ?string
    {
        return parent::getClassName(self::ALIASES[$action] ?? $action, $controller);
    }
}

$controller = UserFieldAccessController::getInstance(1);

$rule = (new DemoRuleFactory())->createFromAction('user_field_read', $controller);
echo get_class($rule) . "\n";

var_export((new RuleControllerFactory())->createFromAction('user_field_read', $controller));
```

Код выведет:

```text
Bitrix\Main\UserField\Access\Rule\UserFieldViewRule
NULL
```

Наследник нашел правило просмотра по псевдониму. Базовая фабрика искала класс `UserFieldReadRule`, которого нет, и вернула `null`.

## Смотрите также

- [BaseAccessController](../../../base-access-controller/index.md)
- [BaseAccessController::check](../../../base-access-controller/check.md)
- [AbstractRule](../../abstract-rule/index.md)
- [AccessibleController](../../../accessible-controller/index.md)
