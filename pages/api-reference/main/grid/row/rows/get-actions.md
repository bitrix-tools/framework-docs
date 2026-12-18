---
title: Получить действия строк Rows::getActions
description: Метод Grid\Row\Rows::getActions возвращает действия строк грида от всех провайдеров с идентификаторами в ключах.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Rows::getActions` возвращает действия строк от всех провайдеров. По этому списку метод [processRequest](process-request.md) находит действие из запроса.

Сигнатура метода в классе `Bitrix\Main\Grid\Row\Rows`:

```php
final public function getActions(): array
```

## Возвращаемое значение

Метод возвращает массив объектов [Action](../action/action/index.md). Ключи — идентификаторы, которые возвращает метод [getId](../action/action/get-id.md) действия. Если провайдеров нет, массив пуст.

## Особенности

- Если у нескольких действий один идентификатор, в массив попадает первое из них.
- Действия без идентификатора, например разделитель [SeparatorAction](../action/separator-action/index.md), получают в массиве ключ `''`. В массив попадает только первое такое действие.
- При первом вызове метод собирает действия от провайдеров и запоминает их. Следующие вызовы возвращают те же объекты.

## Примеры

**Пример.** Код выводит идентификаторы действий строк:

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
    new EmptyRowAssembler([]),
    new DemoUnitActionsProvider()
);

echo implode(', ', array_keys($rows->getActions()));
```

Код выведет `demo_archive_unit`.

## Смотрите также

- [Rows::processRequest](process-request.md)
- [Grid\Row\Action\Action](../action/action/index.md)
