---
title: Grid\Row\Action\BaseAction — основа действия строки грида
description: Абстрактный класс Bitrix\Main\Grid\Row\Action\BaseAction строит пункт контекстного меню строки грида из своих свойств. Наследник задает подпись, идентификатор и обработку запроса.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Grid\Row\Action`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Абстрактный класс `BaseAction` — готовая основа для [действия строки](../action/index.md). Класс реализует метод [getControl](get-control.md), который собирает пункт контекстного меню из подписи и свойств объекта. Наследнику остается задать подпись, идентификатор и обработку запроса.

Метод [prepareActions](../data-provider/prepare-actions.md) провайдера действий возвращает объекты действий. Провайдер передают в конструктор коллекции строк [Rows](../../rows/index.md).

Для пункта с вложенным меню подходит абстрактный класс [Bitrix\Main\Grid\Row\Action\MenuAction](../menu-action/index.md), для разделителя — класс [Bitrix\Main\Grid\Row\Action\SeparatorAction](../separator-action/index.md).

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [getControl](get-control.md) | Возвращает пункт контекстного меню для строки | |

## Как создать действие {#extend}

Наследник обязан реализовать три метода.

| Метод | Что делает |
| --- | --- |
| `getText(): string` | Возвращает подпись пункта меню. Метод защищенный и абстрактный. Его объявляет сам класс `BaseAction` |
| `static getId(): ?string` | Возвращает идентификатор действия. Описание — на странице [Action::getId](../action/get-id.md) |
| `processRequest(HttpRequest $request): ?Result` | Обрабатывает запрос к действию. Описание — на странице [Action::processRequest](../action/process-request.md) |

Защищенные свойства задают остальные ключи пункта меню. Если свойство не задано, ключа в пункте нет.

| Свойство | Тип | Ключ пункта | Описание |
| --- | --- | --- | --- |
| `$default` | `?bool` | `DEFAULT` | Отмечает действие по умолчанию — для двойного клика на строке. Ограничение описано на странице [getControl](get-control.md) |
| `$className` | `?string` | `ICONCLASS` | Задает CSS-класс пункта |
| `$title` | `?string` | `TITLE` | Задает всплывающую подсказку |
| `$href` | `?string` | `HREF` | Задает адрес, по которому ведет пункт |
| `$onclick` | `?string` | `ONCLICK` | Задает JS-код, который выполняется при выборе пункта |

Свойства можно задать в конструкторе наследника или в переопределенном методе `getControl` перед вызовом `parent::getControl`. Второй способ подходит, если значение зависит от данных строки.

## Примеры

**Пример.** Действие открывает карточку записи. Адрес зависит от идентификатора строки, поэтому наследник задает его в `getControl`:

```php
<?php
use Bitrix\Main\Grid\Row\Action\BaseAction;
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoOpenUnitAction extends BaseAction
{
    public function __construct()
    {
        $this->className = 'menu-popup-item-view';
    }

    public static function getId(): ?string
    {
        return 'demo_open_unit';
    }

    public function processRequest(HttpRequest $request): ?Result
    {
        return null;
    }

    protected function getText(): string
    {
        return 'Open';
    }

    public function getControl(array $rawFields): ?array
    {
        $this->href = '/units/' . (int)$rawFields['ID'] . '/';

        return parent::getControl($rawFields);
    }
}

$action = new DemoOpenUnitAction();

print_r($action->getControl(['ID' => 5]));
```

Код выведет массив с ключами `TEXT` — `Open`, `ICONCLASS` — `menu-popup-item-view` и `HREF` — `/units/5/`.

## Смотрите также

- [Grid\Row\Action\Action](../action/index.md)
- [Grid\Row\Action\DataProvider](../data-provider/index.md)
- [Grid\Row\Rows](../../rows/index.md)
- [Грид main.ui.grid](../../../../../../ui/main-ui-grid.md)
