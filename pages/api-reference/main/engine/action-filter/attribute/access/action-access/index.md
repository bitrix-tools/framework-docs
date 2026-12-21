---
title: ActionAccess — атрибут проверки прав на действие
description: Атрибут Bitrix\Main\Engine\ActionFilter\Attribute\Access\ActionAccess подключает к действию контроллера префильтр, который проверяет право пользователя через контроллер доступа.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Engine\ActionFilter\Attribute\Access`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Атрибут `ActionAccess` подключает к действию контроллера проверку прав из системы прав `Bitrix\Main\Access`. Укажите над методом действия строку действия из словаря прав своего модуля. Контроллер выполнит действие, только если контроллер доступа [AccessibleController](../../../../../access/accessible-controller/index.md) разрешит это действие текущему пользователю.

Атрибут реализует интерфейс [FilterAttributeInterface](../../filter-attribute-interface/index.md) и добавляет к префильтрам действия фильтр `Bitrix\Main\Engine\ActionFilter\AccessCheck`. Атрибут можно указать над методом несколько раз. Каждый экземпляр добавляет свой фильтр, и контроллер выполняет действие, только если его разрешили все фильтры.

Например, так проверяет права контроллер настроек почтовых ящиков модуля `mail`.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Задает действие для проверки прав и стратегию проверки | |
| [getFilters](get-filters.md) | Возвращает фильтр проверки прав `AccessCheck` | |
| [getType](get-type.md) | Возвращает тип `EnablePrefilter` — фильтр дополняет префильтры | |

## Что нужно контроллеру {#controller}

Контроллер с атрибутом `ActionAccess` должен реализовать интерфейс [Bitrix\Main\Engine\Contract\AccessCheckControllerInterface](../../../../contract/access-check-controller-interface/index.md). Интерфейс объявляет один метод — `getAccessController(): AccessibleController`. Метод возвращает контроллер доступа своего модуля для текущего пользователя.

Если контроллер не реализует интерфейс, фильтр выбрасывает `Bitrix\Main\SystemException` с текстом `Controller ... must implement ... to use #[ActionAccess] attribute`. Контроллер перехватывает исключение, добавляет ошибку в свой список и не выполняет действие.

## Как фильтр проверяет право {#check}

Фильтр `AccessCheck` срабатывает перед действием:

1. Получает контроллер доступа методом `getAccessController` контроллера.
2. Создает стратегию проверки статическим методом [create](../../../access/access-check-strategy-interface/create.md). Аргумент `strategy` атрибута задает класс стратегии, по умолчанию — `Bitrix\Main\Engine\ActionFilter\Access\ItemIdFromRequestStrategy`. Фильтр передает аргумент `strategyArgs` в `create` как настройки стратегии.
3. Приводит действие к строке. Для перечисления со значениями фильтр берет значение варианта, для перечисления без значений — имя варианта.
4. Вызывает метод стратегии [check](../../../access/access-check-strategy-interface/check.md) с действием и параметрами запроса контроллера. Параметры — это объединенные параметры GET и POST. Если параметр есть и в GET, и в POST, в массив попадает значение из POST.
5. Если стратегия вернула `false`, фильтр не дает выполнить действие.

Стратегия по умолчанию берет идентификатор объекта из параметра запроса `id` и проверяет право методом [checkByItemId](../../../../../access/accessible-controller/check-by-item-id.md) контроллера доступа. Другое имя параметра задайте ключом `itemIdRequestKey` в `strategyArgs`. Если значение параметра не число или параметра нет, стратегия передает в `checkByItemId` идентификатор `null`.

Чтобы написать свою стратегию, реализуйте интерфейс [AccessCheckStrategyInterface](../../../access/access-check-strategy-interface/index.md).

## Особенности {#features}

- При отказе фильтр сохраняет ошибку только у себя. Контроллер эту ошибку не получает. Результат фильтра не содержит сам фильтр в параметре `handler`, а контроллер забирает ошибки только у фильтра из этого параметра. В итоге метод `run` контроллера возвращает `null`, а список ошибок контроллера остается пустым. AJAX-ответ такого действия содержит статус `success`, данные `null` и пустой список ошибок. Проверяйте результат действия на клиенте по данным, а не только по статусу.
- Если контроллер доступа реализует [Errorable](../../../../../errorable/index.md) и у него есть ошибки, фильтр сохраняет первую из них целиком, с ее текстом и кодом. Иначе фильтр создает ошибку с кодом `access_denied` и пустым текстом. Текст пустой, потому что в модуле `main` языковой файл для текста ошибки лежит не у того класса, который этот текст читает.
- Атрибут не задает HTTP-статус `403`. Фильтр `AccessCheck` может задать этот статус, но атрибут не передает в фильтр нужный аргумент.
- Атрибут дополняет префильтры, а не заменяет их. Фильтры по умолчанию — проверка аутентификации, HTTP-метода и CSRF-токена — сохраняются.

## Наследование {#inheritance}

Класс реализует интерфейс [FilterAttributeInterface](../../filter-attribute-interface/index.md). Реализации методов [getFilters](get-filters.md) и [getType](get-type.md) — на страницах этого класса.

## Примеры

**Пример.** Контроллер `DemoFieldController` проверяет право на просмотр пользовательского поля. Контроллер доступа в примере — контроллер пользовательских полей модуля `main`. Его правило просмотра разрешает действие всем. Атрибут `Rule\Prefilters([])` убирает фильтры по умолчанию, чтобы пример работал из консоли. Код выполняет действие с параметром `id` и выводит результат:

```php
<?php
use Bitrix\Main\Access\AccessibleController;
use Bitrix\Main\Engine\ActionFilter\Attribute\Access\ActionAccess;
use Bitrix\Main\Engine\ActionFilter\Attribute\Rule;
use Bitrix\Main\Engine\Contract\AccessCheckControllerInterface;
use Bitrix\Main\Engine\Controller;
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Server;
use Bitrix\Main\UserField\Access\ActionDictionary;
use Bitrix\Main\UserField\Access\UserFieldAccessController;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoFieldController extends Controller implements AccessCheckControllerInterface
{
    public function getAccessController(): AccessibleController
    {
        return UserFieldAccessController::getInstance(1);
    }

    #[Rule\Prefilters([])]
    #[ActionAccess(ActionDictionary::ACTION_USER_FIELD_VIEW)]
    public function viewAction(int $id)
    {
        return ['field' => $id];
    }
}

$request = new HttpRequest(new Server($_SERVER), ['id' => '15'], [], [], []);

$controller = new DemoFieldController($request);
$result = $controller->run('view', [$request->getQueryList()->toArray()]);

echo $result['field'] . PHP_EOL;
echo implode(', ', array_keys($controller->getConfigurationOfActions()['view']));
```

Код выведет `15` и `prefilters, +prefilters`.

Атрибут `ActionAccess` положил фильтр в ключ `+prefilters`, атрибут `Rule\Prefilters` — пустой набор в ключ `prefilters`.

## Смотрите также

- [AccessCheckStrategyInterface](../../../access/access-check-strategy-interface/index.md)
- [FilterAttributeInterface](../../filter-attribute-interface/index.md)
- [AccessibleController](../../../../../access/accessible-controller/index.md)
- [BaseAccessController](../../../../../access/base-access-controller/index.md)
- [Атрибуты фильтров](../../../../../../../framework/pre-post-filters.md#filter-attributes)
