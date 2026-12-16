---
title: PagerInterface — параметры постраничной выборки провайдера
description: Интерфейс Bitrix\Main\Provider\Params\PagerInterface описывает размер страницы и смещение для выборки списка. Публичные провайдеры модулей принимают объект с этим интерфейсом, ядро реализует его классом Pager.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Provider\Params`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Интерфейс `PagerInterface` задает, какую часть списка вернуть: сколько элементов взять и сколько пропустить с начала. Размер страницы называют лимитом, число пропущенных элементов — смещением.

Объект с интерфейсом передают в публичные провайдеры модулей, когда нужна одна страница списка. Провайдеры читают из него лимит методом [getLimit](get-limit.md) и смещение методом [getOffset](get-offset.md).

Смещение задают двумя способами:

- числом элементов — методом [setOffset](set-offset.md),
- номером страницы — методом [setPage](set-page.md), который пересчитывает смещение по размеру страницы.

## Методы интерфейса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [getLimit](get-limit.md) | Возвращает размер страницы | |
| [setLimit](set-limit.md) | Задает размер страницы | |
| [getOffset](get-offset.md) | Возвращает смещение от начала списка | |
| [setOffset](set-offset.md) | Задает смещение от начала списка | |
| [setPage](set-page.md) | Задает номер страницы и пересчитывает смещение | |
| [setSize](set-size.md) | Задает размер страницы, синоним `setLimit` | |

Методы `setLimit`, `setSize` и `setPage` бросают `Bitrix\Main\ArgumentException`, если значение меньше единицы. Метод `setOffset` бросает это исключение, если значение меньше нуля. Методы возвращают объект с интерфейсом `PagerInterface`.

## Реализации {#implementations}

В модулях продукта интерфейс реализует один класс.

| Класс | Описание |
| --- | --- |
| `Bitrix\Main\Provider\Params\Pager` | Хранит лимит и смещение. Конструктор принимает `limit` со значением по умолчанию `50` и `offset` со значением по умолчанию `0` и проверяет их так же, как `setLimit` и `setOffset`. Статический метод `buildFromPageNavigation` создает объект из `Bitrix\Main\UI\PageNavigation`. Если лимит в `PageNavigation` равен нулю или не задан, метод подставляет `50`. Методы `setLimit`, `setOffset`, `setPage` и `setSize` возвращают тот же объект |

## Где принимается интерфейс {#usage}

Класс `Bitrix\Main\Provider\Params\GridParams` хранит объект в публичном свойстве `$pager` и принимает его первым аргументом конструктора. Методы `GridParams::getLimit` и `GridParams::getOffset` возвращают значения из этого объекта. От `GridParams` наследуют классы параметров провайдеров, например `Bitrix\Tasks\V2\Public\Provider\Params\TaskList\TaskListParams` и `Bitrix\Rest\Public\Provider\Params\ApplicationParams`.

Объект в параметре `$pager` принимают методы публичных провайдеров, например эти.

| Метод | Модуль |
| --- | --- |
| `Bitrix\Sale\Public\Provider\BuyerProvider::getBuyers` | `sale` |
| `Bitrix\Crm\V2\Public\Provider\Category\CategoryProvider::getList` | `crm` |
| `Bitrix\Tasks\V2\Public\Provider\TaskResultProvider::getTaskResults` | `tasks` |
| `Bitrix\Tasks\V2\Public\Provider\TaskElapsedTimeProvider::getList` | `tasks` |
| `Bitrix\Baas\Public\Provider\ServiceProvider::getList` | `baas` |

## Примеры

**Пример.** Код создает объект `Pager` для третьей страницы по 20 элементов, передает его в `GridParams` и выводит лимит и смещение:

```php
<?php
use Bitrix\Main\Provider\Params\GridParams;
use Bitrix\Main\Provider\Params\Pager;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$pager = new Pager();
$pager->setLimit(20)->setPage(3);

$params = new GridParams(pager: $pager);

echo $params->getLimit() . ' ' . $params->getOffset();
```

Код выведет `20 40`.

## Смотрите также

- [Чтение и выборка задач](../../../../../modules/tasks/read-tasks.md)
