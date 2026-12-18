---
title: Base — контроллер полей фильтра
description: Класс Bitrix\Main\Controller\Filter\Base — основа контроллера, который отдает поля фильтра main.ui.filter по запросу. Наследник переопределяет getListAction и getFieldAction и строит ответ защищенными методами getList и getField.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Controller\Filter`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Base` — основа контроллера, который отдает поля фильтра по запросу. Компонент `main.ui.filter` с параметром `LAZY_LOAD` не загружает все поля сразу. Когда пользователь открывает список полей, компонент вызывает действие `getList` контроллера. Когда пользователь добавляет поле в обычном окне настройки, компонент вызывает действие `getField`.

В базовом классе оба действия возвращают пустой массив. Наследник переопределяет их и строит ответ защищенными методами `getList` и `getField`.
Класс наследует [Controller](../../../engine/controller/index.md). Как зарегистрировать контроллер модуля и получить имя действия для `BX.ajax.runAction`, описано в статье [Контроллеры](../../../../../framework/controllers.md).

## Как объявить свой контроллер {#extend}

Наследник переопределяет действия [getListAction](get-list-action.md) и [getFieldAction](get-field-action.md). Внутри действий он вызывает защищенные методы базового класса.

| Метод | Назначение |
| --- | --- |
| `getList($entityTypeId, array $filterSettingsParams, ?array $additionalParams = null)` | Создает фильтр методом [Factory::createEntityFilter](../../../filter/factory/create-entity-filter.md) и возвращает описания всех его полей. Метод отдает поля в облегченном виде, который ждет компонент `main.ui.filter` |
| `getField($entityTypeId, array $filterSettingsParams, $id, ?array $additionalParams = null)` | Создает фильтр тем же методом и возвращает полное описание поля с кодом `id`. Если поля нет, метод добавляет ошибку `MAIN_CONTROLLER_FILTER_FIELD_NOT_FOUND` и возвращает `null` |

Аргументы `entityTypeId`, `filterSettingsParams` и `additionalParams` методы передают в `Factory::createEntityFilter`. Тип объекта задает обработчик события `OnBuildFilterFactoryMethods`. Модуль `main` отвечает на тип `USER`. Если обработчика для типа нет, методы выбрасывают `Bitrix\Main\NotSupportedException`. В `filterSettingsParams` передают идентификатор фильтра в ключе `ID`.

Компонент `main.ui.filter` с параметром `USE_CHECKBOX_LIST_FOR_SETTINGS_POPUP` выбирает поля списком с флажками. В этом режиме он загружает добавленные поля не действием `getField`, а действием из ключа `getFields` массива `LAZY_LOAD['CONTROLLER']` и передает в него массив кодов `ids`. В классе `Base` такого действия нет, его объявляет наследник.

**Пример.** Контроллер `UserFilter` модуля `my.content` отдает поля фильтра пользователей. Класс лежит в пространстве имен из ключа `defaultNamespace` секции `controllers` файла `.settings.php` модуля:

```php
<?php
namespace My\Content\Infrastructure\Controller\Ajax;

use Bitrix\Main\Controller\Filter\Base;

final class UserFilter extends Base
{
    public function getListAction($filterId, $componentName, $signedParameters)
    {
        return $this->getList('USER', ['ID' => $filterId]);
    }

    public function getFieldAction($filterId, $id, $componentName, $signedParameters)
    {
        return $this->getField('USER', ['ID' => $filterId], $id);
    }
}
```

Имена действий контроллера передают компоненту `main.ui.filter` в параметре `LAZY_LOAD`. Компонент отправляет в действия идентификатор фильтра из параметра `FILTER_ID`, а также `componentName` и `signedParameters` из массива `CONTROLLER`.

**Пример.** Фрагмент параметров `main.ui.filter` подключает контроллер. Идентификаторы действий построены по схеме `vendor:module.ControllerName.actionName`:

```php
<?php
$filterParams = [
    'FILTER_ID' => 'user_filter',
    'LAZY_LOAD' => [
        'CONTROLLER' => [
            'getList' => 'my:content.UserFilter.getList',
            'getField' => 'my:content.UserFilter.getField',
            'componentName' => '',
            'signedParameters' => '',
        ],
    ],
];
```

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [getListAction](get-list-action.md) | Возвращает описания полей фильтра. В базовом классе возвращает пустой массив | |
| [getFieldAction](get-field-action.md) | Возвращает описание одного поля фильтра. В базовом классе возвращает пустой массив | |

## Наследование {#inheritance}

Класс наследует [Bitrix\Main\Engine\Controller](../../../engine/controller/index.md). Методы контроллера — настройка действий, ошибки, текущий пользователь — работают как в родителе.

## Смотрите также

- [Factory::createEntityFilter](../../../filter/factory/create-entity-filter.md)
- [Filter](../../../filter/filter/index.md)
- [Контроллеры](../../../../../framework/controllers.md)
