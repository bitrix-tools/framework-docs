---
title: Получить поле фильтра Base::getFieldAction
description: Действие Base::getFieldAction возвращает описание одного поля фильтра для компонента main.ui.filter. В базовом классе действие возвращает пустой массив, наследник переопределяет его.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Действие `Base::getFieldAction` возвращает описание одного поля фильтра. Компонент `main.ui.filter` вызывает его через `BX.ajax.runAction`, когда пользователь добавляет поле в фильтр. О режиме списка с флажками — в разделе [Как объявить свой контроллер](index.md#extend).

В базовом классе действие возвращает пустой массив. Наследник переопределяет действие и вызывает защищенный метод `getField`.

Сигнатура метода в классе `Bitrix\Main\Controller\Filter\Base`:

```php
public function getFieldAction($filterId, $id, $componentName, $signedParameters)
```

## Параметры

Значения параметров компонент `main.ui.filter` отправляет в запросе.

| Параметр | Тип | Описание |
| --- | --- | --- |
| filterId | `string` | Задает идентификатор фильтра из параметра `FILTER_ID` компонента |
| id | `string` | Задает код поля, например `NAME` |
| componentName | `string` | Задает имя компонента из ключа `componentName` массива `LAZY_LOAD['CONTROLLER']`. Если ключ пуст, компонент передает пустую строку |
| signedParameters | `string` | Задает подписанные параметры компонента из ключа `signedParameters` массива `LAZY_LOAD['CONTROLLER']`. Наследник читает их методом `ParameterSigner::unsignParameters` |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Базовый класс возвращает пустой массив.

Наследник возвращает результат защищенного метода `getField` — массив с полным описанием поля. Если поля с кодом `id` нет, метод `getField` возвращает `null` и добавляет в контроллер ошибку с кодом `MAIN_CONTROLLER_FILTER_FIELD_NOT_FOUND`.

## Примеры

**Пример.** Контроллер `UserFilter` переопределяет действие для фильтра пользователей. Код запрашивает существующее поле `NAME` и поле, которого нет в фильтре:

```php
<?php
use Bitrix\Main\Controller\Filter\Base;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class UserFilter extends Base
{
    public function getFieldAction($filterId, $id, $componentName, $signedParameters)
    {
        return $this->getField('USER', ['ID' => $filterId], $id);
    }
}

$controller = new UserFilter();

print_r($controller->getFieldAction('user_filter', 'NAME', '', ''));

var_dump($controller->getFieldAction('user_filter', 'UNKNOWN', '', ''));
echo $controller->getErrors()[0]->getCode() . "\n";
```

Для русского языка код выведет:

```text
Array
(
    [ID] => field_NAME
    [TYPE] => STRING
    [NAME] => NAME
    [VALUE] =>
    [LABEL] => Имя
    [PLACEHOLDER] =>
)
NULL
MAIN_CONTROLLER_FILTER_FIELD_NOT_FOUND
```

## Смотрите также

- [Base — как объявить свой контроллер](index.md#extend)
- [Base::getListAction](get-list-action.md)
