---
title: FallbackActionInterface — контроллер с запасным действием
description: Интерфейс Bitrix\Main\Engine\Contract\FallbackActionInterface описывает контроллер, который обрабатывает запросы к необъявленным действиям в одном методе fallbackAction.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Engine\Contract`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Интерфейс `FallbackActionInterface` описывает контроллер с запасным действием. Если контроллер не нашел действие по имени из запроса, он вызывает метод [fallbackAction](fallback-action.md) и передает в него это имя.

Без интерфейса запрос к необъявленному действию завершается ошибкой с кодом `22002`. С интерфейсом контроллер сам решает, что делать с таким запросом. Например, он может передать запрос другому контроллеру методом [forward](../../controller/forward.md) или выполнить действие под новым именем.

Так устроен контроллер элементов инфоблока модуля `iblock`. Он передает все действия контроллеру, который подходит для инфоблока из запроса.

Реализуйте интерфейс в наследнике [Controller](../../controller/index.md). Класс компонента с этим интерфейсом запасного действия не получает. Контроллер компонента `Bitrix\Main\Engine\Component\ComponentController` проверяет интерфейс у себя, а не у компонента.

## Методы интерфейса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [fallbackAction](fallback-action.md) | Обрабатывает запрос к действию, которого нет в контроллере | |

## Константы {#constants}

| Константа | Значение | Описание |
| --- | --- | --- |
| `ACTION_NAME` | `fallback` | Имя запасного действия. Под этим именем контроллер выполняет метод `fallbackAction` и ищет его настройки фильтров |

## Как контроллер выбирает запасное действие {#lifecycle}

Метод [run](../../controller/run.md) контроллера ищет действие по имени из запроса в таком порядке:

1. Если у контроллера есть публичный метод `<имя>Action`, контроллер выполняет этот метод. PHP сравнивает имя метода без учета регистра.
2. Если метода нет, контроллер ищет запись о действии в настройках [configureActions](../../controller/configure-actions.md). Если запись есть и не пустая, контроллер создает действие по ключу `class` или `callable` из нее.
3. Если записи нет или она пустая и контроллер реализует `FallbackActionInterface`, контроллер создает действие `fallback` и вызывает метод [fallbackAction](fallback-action.md) с именем из запроса.

Контроллер не вызывает `fallbackAction` в двух случаях:

- у контроллера есть защищенный или закрытый метод `<имя>Action`,
- в настройках есть запись о действии без ключей `class` и `callable`, например только с фильтрами.

В обоих случаях контроллер добавляет ошибку и не выполняет действие. Вне режима отладки текст ошибки — `Internal server error.`, код — `0` для защищенного или закрытого метода и `22002` для записи без `class` и `callable`.

## Фильтры запасного действия {#filters}

Контроллер подключает к запасному действию фильтры действия `fallback`. Настройте их ключом `fallback` в методе [configureActions](../../controller/configure-actions.md) или атрибутами фильтров над методом `fallbackAction`. Без настроек действие получает фильтры по умолчанию — проверку аутентификации, метода HTTP и CSRF-токена.

Фильтры одинаковы для всех необъявленных имен. Если разным именам нужны разные проверки, проверяйте имя в методе `fallbackAction` или передавайте запрос контроллеру с нужными фильтрами методом [forward](../../controller/forward.md).

## Примеры

**Пример.** Контроллер `DemoUnitController` объявляет действие `list`, а запросы к другим именам обрабатывает в методе `fallbackAction`. Ключ `fallback` в настройках убирает фильтры по умолчанию, чтобы пример работал из консоли. Код выполняет объявленное и необъявленное действия:

```php
<?php
use Bitrix\Main\Engine\Contract\FallbackActionInterface;
use Bitrix\Main\Engine\Controller;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnitController extends Controller implements FallbackActionInterface
{
    public function configureActions()
    {
        return [
            'list' => [
                'prefilters' => [],
            ],
            'fallback' => [
                'prefilters' => [],
            ],
        ];
    }

    public function listAction()
    {
        return ['units' => ['kg', 'g']];
    }

    public function fallbackAction($actionName)
    {
        return [
            'requested' => $actionName,
            'action' => $this->getCurrentAction()->getName(),
        ];
    }
}

$controller = new DemoUnitController();

echo implode(', ', $controller->run('list', [])['units']) . PHP_EOL;
echo implode(', ', $controller->run('convertUnits', [])) . PHP_EOL;
echo count($controller->getErrors());
```

Код выведет:

```text
kg, g
convertUnits, fallback
0
```

Контроллер выполнил запрос к действию `convertUnits` как действие `fallback` и не добавил ошибок.

## Смотрите также

- [Controller](../../controller/index.md)
- [Controller::forward](../../controller/forward.md)
- [Controllerable](../controllerable/index.md)
- [Action](../../action/index.md)
- [Контроллеры](../../../../../framework/controllers.md)
