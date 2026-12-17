---
title: Создать коллекцию строк Rows::__construct
description: Конструктор Grid\Row\Rows создает коллекцию строк грида из сборщика строк и провайдеров действий.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `Rows::__construct` создает коллекцию строк. Сборщик строк готовит значения колонок, провайдеры действий возвращают действия для меню строки.

Сигнатура метода в классе `Bitrix\Main\Grid\Row\Rows`:

```php
public function __construct(RowAssembler $rowAssembler, DataProvider ...$actionsProviders)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| rowAssembler\* | `Bitrix\Main\Grid\Row\RowAssembler` | Задает сборщик строк. Если значения готовить не нужно, передайте `Bitrix\Main\Grid\Row\Assembler\EmptyRowAssembler` |
| actionsProviders | [DataProvider](../action/data-provider/index.md) | Задает провайдеры действий отдельными аргументами. Без них у строк нет меню |

## Особенности

Если провайдеров несколько, часть пунктов меню может пропасть. Причина и решение описаны на странице метода [prepareRows](prepare-rows.md).

## Примеры

**Пример.** Код создает коллекцию с одним провайдером действий и выводит пункт меню первой строки:

```php
<?php
use Bitrix\Main\Grid\Row\Action\Action;
use Bitrix\Main\Grid\Row\Action\DataProvider;
use Bitrix\Main\Grid\Row\Assembler\EmptyRowAssembler;
use Bitrix\Main\Grid\Row\Rows;
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoArchiveUnitAction implements Action
{
    public static function getId(): ?string
    {
        return 'demo_archive_unit';
    }

    public function processRequest(HttpRequest $request): ?Result
    {
        return null;
    }

    public function getControl(array $rawFields): ?array
    {
        return ['TEXT' => 'Archive'];
    }
}

final class DemoUnitActionsProvider extends DataProvider
{
    public function prepareActions(): array
    {
        return [new DemoArchiveUnitAction()];
    }
}

$rows = new Rows(
    new EmptyRowAssembler(['TITLE']),
    new DemoUnitActionsProvider()
);

$result = $rows->prepareRows([
    ['ID' => 5, 'TITLE' => 'North'],
]);

echo $result[0]['actions'][0]['TEXT'];
```

Код выведет `Archive`.

## Смотрите также

- [Rows::prepareRows](prepare-rows.md)
- [Grid\Row\RowAssembler](../row-assembler/index.md)
