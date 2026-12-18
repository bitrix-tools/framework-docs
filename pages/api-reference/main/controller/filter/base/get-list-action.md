---
title: Получить поля фильтра Base::getListAction
description: Действие Base::getListAction возвращает описания полей фильтра для компонента main.ui.filter. В базовом классе действие возвращает пустой массив, наследник переопределяет его.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Действие `Base::getListAction` возвращает описания полей фильтра. Компонент `main.ui.filter` вызывает его через `BX.ajax.runAction`, когда пользователь открывает список полей. В базовом классе действие возвращает пустой массив. Наследник переопределяет действие и вызывает защищенный метод `getList`.

Сигнатура метода в классе `Bitrix\Main\Controller\Filter\Base`:

```php
public function getListAction($filterId, $componentName, $signedParameters)
```

## Параметры

Значения параметров компонент `main.ui.filter` отправляет в запросе.

| Параметр | Тип | Описание |
| --- | --- | --- |
| filterId | `string` | Задает идентификатор фильтра из параметра `FILTER_ID` компонента |
| componentName | `string` | Задает имя компонента из ключа `componentName` массива `LAZY_LOAD['CONTROLLER']`. Если ключ пуст, компонент передает пустую строку |
| signedParameters | `string` | Задает подписанные параметры компонента из ключа `signedParameters` массива `LAZY_LOAD['CONTROLLER']`. Наследник читает их методом `ParameterSigner::unsignParameters` |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Базовый класс возвращает пустой массив.

Наследник возвращает результат защищенного метода `getList` — массив описаний полей. Каждое описание — массив с ключами `ID`, `TYPE`, `NAME`, `LABEL` и другими, которые зависят от типа поля.

## Примеры

**Пример.** Контроллер `UserFilter` переопределяет действие для фильтра пользователей. Код вызывает действие из PHP и выводит число полей и описание первого поля:

```php
<?php
use Bitrix\Main\Controller\Filter\Base;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class UserFilter extends Base
{
    public function getListAction($filterId, $componentName, $signedParameters)
    {
        return $this->getList('USER', ['ID' => $filterId]);
    }
}

$fields = (new UserFilter())->getListAction('user_filter', '', '');

echo count($fields) . "\n";
print_r($fields[0]);
```

Число полей зависит от установленных модулей и прав текущего пользователя. На стенде без авторизации код выведет:

```text
32
Array
(
    [ID] => field_ID
    [TYPE] => STRING
    [NAME] => ID
    [VALUE] =>
    [LABEL] => ID
    [PLACEHOLDER] =>
)
```

## Смотрите также

- [Base — как объявить свой контроллер](index.md#extend)
- [Base::getFieldAction](get-field-action.md)
