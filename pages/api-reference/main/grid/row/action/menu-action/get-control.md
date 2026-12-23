---
title: Собрать пункт с вложенным меню MenuAction::getControl
description: Метод Grid\Row\Action\MenuAction::getControl собирает пункт контекстного меню строки грида с подписью и списком вложенных пунктов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `MenuAction::getControl` возвращает пункт контекстного меню строки с вложенным меню. Метод берет подпись из `getText`, а список действий — из `getMenu`. Затем он вызывает `getControl` у каждого вложенного действия.

Метод реализует [Action::getControl](../action/get-control.md).

Сигнатура метода в классе `Bitrix\Main\Grid\Row\Action\MenuAction`:

```php
public function getControl(array $rawFields): array
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| rawFields\* | `array` | Задает исходные данные строки. Метод передает их каждому вложенному действию |

## Возвращаемое значение

Метод возвращает массив с описанием пункта:

#|
|| Ключ | Описание ||
|| TEXT<br>`string` | Содержит подпись из метода `getText`. Ключ есть всегда ||
|| MENU<br>`array` | Содержит вложенные пункты — результаты `getControl` вложенных действий. Ключ есть всегда. Если вложенных пунктов нет, массив пустой ||
|| ICONCLASS<br>`string` | Содержит CSS-класс из свойства `$className`. Ключ есть, только если свойство задано ||
|| TITLE<br>`string` | Содержит подсказку из свойства `$title`. Ключ есть, только если свойство задано ||
|#

## Особенности

- Метод не включает в меню вложенное действие, если `getControl` этого действия вернул `null`. Так можно скрыть часть вложенных пунктов для строки.
- Метод не включает в меню элементы массива `getMenu`, которые не реализуют интерфейс [Action](../action/index.md). Готовый массив пункта не попадет в меню, поэтому оберните его в действие.
- Если все вложенные действия скрыты, метод все равно возвращает пункт с пустым `MENU`. В меню строки остается пункт, который ничего не открывает.
- Метод объявляет тип возврата `array`, поэтому наследник не может вернуть `null` и скрыть пункт. Чтобы убрать пункт у части строк, переопределите метод [prepareControls](../data-provider/prepare-controls.md) провайдера действий.
- Компонент `main.ui.grid` заменяет непустой ключ `MENU` ключом `items` и так же обрабатывает вложенные пункты.

## Примеры

**Пример.** Вложенное меню содержит пункты `Copy` и `Delete`. Оба действия доступны не для каждой строки. Провайдер убирает из меню строки пункты, у которых не осталось вложенных. Код выводит меню для трех строк:

```php
<?php
use Bitrix\Main\Grid\Row\Action\BaseAction;
use Bitrix\Main\Grid\Row\Action\DataProvider;
use Bitrix\Main\Grid\Row\Action\MenuAction;
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnitLinkAction extends BaseAction
{
    public function __construct(private string $text, private string $accessField)
    {
    }

    public static function getId(): ?string
    {
        return null;
    }

    public function processRequest(HttpRequest $request): ?Result
    {
        return null;
    }

    protected function getText(): string
    {
        return $this->text;
    }

    public function getControl(array $rawFields): ?array
    {
        return $rawFields[$this->accessField] ? parent::getControl($rawFields) : null;
    }
}

final class DemoMoreMenuAction extends MenuAction
{
    public function __construct()
    {
        $this->title = 'More actions';
    }

    protected function getText(): string
    {
        return 'More';
    }

    protected function getMenu(): array
    {
        return [
            new DemoUnitLinkAction('Copy', 'CAN_COPY'),
            new DemoUnitLinkAction('Delete', 'CAN_DELETE'),
        ];
    }
}

final class DemoUnitActionsProvider extends DataProvider
{
    public function prepareActions(): array
    {
        return [new DemoMoreMenuAction()];
    }

    public function prepareControls(array $rawFields): array
    {
        $controls = array_filter(
            parent::prepareControls($rawFields),
            static fn (array $control): bool => ($control['MENU'] ?? null) !== []
        );

        return array_values($controls);
    }
}

$provider = new DemoUnitActionsProvider();

$rows = [
    ['ID' => 1, 'CAN_COPY' => true, 'CAN_DELETE' => true],
    ['ID' => 2, 'CAN_COPY' => true, 'CAN_DELETE' => false],
    ['ID' => 3, 'CAN_COPY' => false, 'CAN_DELETE' => false],
];
foreach ($rows as $row)
{
    echo json_encode($provider->prepareControls($row)) . PHP_EOL;
}
```

Код выведет:

```text
[{"TEXT":"More","MENU":[{"TEXT":"Copy"},{"TEXT":"Delete"}],"TITLE":"More actions"}]
[{"TEXT":"More","MENU":[{"TEXT":"Copy"}],"TITLE":"More actions"}]
[]
```

## Смотрите также

- [BaseAction::getControl](../base-action/get-control.md)
- [DataProvider::prepareControls](../data-provider/prepare-controls.md)
