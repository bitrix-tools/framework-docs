---
title: Errorable — объект с накопленными ошибками
description: Интерфейс Bitrix\Main\Errorable описывает объект, который отдает накопленные ошибки списком и по коду. Контроллер забирает через него ошибки действия и фильтров.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Интерфейс `Errorable` реализуют классы, которые копят ошибки во время работы и отдают их вызывающему коду. Ошибка — объект [Error](../error/index.md).

Контроллер проверяет интерфейс и забирает ошибки методом [getErrors](get-errors.md):

- у действия после его выполнения,
- у обработчика события `onBeforeAction`, например префильтра, который остановил действие и передал себя в параметре `handler` объекта `EventResult`.

Действие `InlineAction` забирает ошибки компонента, который принимает AJAX-запросы к действиям. Контроллер получает их вместе с ошибками действия.

Ошибки попадают в ответ контроллера со статусом `error`. Если действие вернуло объект `HttpResponse`, ядро отдает его как есть, без ошибок и статуса `error`. Если объект не реализует интерфейс, контроллер его ошибки не видит.

Трейт [ErrorableImplementation](../errorable-implementation/index.md) дает готовую реализацию методов. Трейт не объявляет интерфейс, поэтому класс указывает `implements Errorable` сам.

## Методы интерфейса

| Метод | Описание | С версии |
| --- | --- | --- |
| [getErrors](get-errors.md) | Возвращает все ошибки объекта | |
| [getErrorByCode](get-error-by-code.md) | Возвращает ошибку с заданным кодом | |

## Реализации

Интерфейс реализуют, например, классы:

| Класс | Описание |
| --- | --- |
| [Engine\Controller](../engine/controller/index.md) | Контроллер. Отдает ошибки действия, фильтров и подбора аргументов |
| [Engine\Action](../engine/action/index.md) | Действие контроллера |
| [Engine\ActionFilter\Base](../engine/action-filter/base/index.md) | Базовый класс фильтров действий |
| [Engine\Response\AjaxJson](../engine/response/ajax-json/index.md) | Ответ контроллера в формате JSON с ошибками |

## Примеры

**Пример.** Компонент принимает AJAX-запрос к действию `save` и сообщает об ошибке через `Errorable`. Код запускает действие через `ComponentController` так же, как роутер AJAX-запросов, и выводит ошибки контроллера:

```php
<?php
use Bitrix\Main\Engine\Component\ComponentController;
use Bitrix\Main\Engine\Contract\Controllerable;
use Bitrix\Main\Error;
use Bitrix\Main\ErrorCollection;
use Bitrix\Main\Errorable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoUnitEditComponent extends CBitrixComponent implements Controllerable, Errorable
{
    private ErrorCollection $errors;

    public function __construct($component = null)
    {
        parent::__construct($component);
        $this->errors = new ErrorCollection();
    }

    public function configureActions()
    {
        return [
            'save' => [
                'prefilters' => [],
            ],
        ];
    }

    public function saveAction(string $code = '')
    {
        if ($code === '')
        {
            $this->errors->setError(new Error('Unit code is required', 'UNIT_CODE_EMPTY'));

            return null;
        }

        return ['code' => $code];
    }

    public function getErrors()
    {
        return $this->errors->toArray();
    }

    public function getErrorByCode($code)
    {
        return $this->errors->getErrorByCode($code);
    }
}

$controller = new ComponentController(new DemoUnitEditComponent());
$controller->run('save', [[]]);

foreach ($controller->getErrors() as $error)
{
    echo $error->getCode() . ' ' . $error->getMessage();
}
```

Код выведет `UNIT_CODE_EMPTY Unit code is required`.

## Смотрите также

- [ErrorableImplementation](../errorable-implementation/index.md)
- [ErrorCollection](../error-collection/index.md)
- [Result](../result/index.md)
- [Работа с контроллерами](../../../framework/components.md#component-controllers)
