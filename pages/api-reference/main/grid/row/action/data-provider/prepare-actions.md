---
title: Получить действия строк DataProvider::prepareActions
description: Абстрактный метод Grid\Row\Action\DataProvider::prepareActions возвращает действия строк грида, которые описывает провайдер.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `DataProvider::prepareActions` возвращает действия строк провайдера. Метод абстрактный — реализуйте его в наследнике.

Коллекция строк [Rows](../../rows/index.md) сама вызывает этот метод, когда готовит строки и когда ищет действие, к которому пришел запрос.

Сигнатура метода в классе `Bitrix\Main\Grid\Row\Action\DataProvider`:

```php
abstract public function prepareActions(): array;
```

## Возвращаемое значение

Метод возвращает массив объектов, которые реализуют интерфейс [Action](../action/index.md). Порядок элементов задает порядок пунктов в меню строки. Ключи массива не важны. Если действий нет, верните пустой массив.

## Особенности

- Метод [prepareControls](prepare-controls.md) вызывает `prepareActions` при каждом вызове, то есть для каждой строки грида. Не выполняйте в методе запросы к базе данных и другие долгие операции. Если для действий нужны данные, получите их один раз и сохраните в свойстве провайдера.
- Если метод при каждом вызове создает новые объекты, у каждой строки свой объект действия. Свойства, которые действие меняет для одной строки, не переходят на следующую.
- Коллекция строк находит действие из запроса по идентификатору, который возвращает метод [getId](../action/get-id.md). Если у двух действий один идентификатор, коллекция берет первое. Действия без обработчика, например разделитель [Bitrix\Main\Grid\Row\Action\SeparatorAction](../separator-action/index.md), возвращают `null` вместо идентификатора.

## Примеры

**Пример.** Провайдер возвращает два действия и разделитель между ними. Коллекция строк выводит три пункта меню:

```php
<?php
use Bitrix\Main\Grid\Row\Action\BaseAction;
use Bitrix\Main\Grid\Row\Action\DataProvider;
use Bitrix\Main\Grid\Row\Action\SeparatorAction;
use Bitrix\Main\Grid\Row\Assembler\EmptyRowAssembler;
use Bitrix\Main\Grid\Row\Rows;
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoOpenUnitAction extends BaseAction
{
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
}

final class DemoDeleteUnitAction extends BaseAction
{
    public static function getId(): ?string
    {
        return 'demo_delete_unit';
    }

    public function processRequest(HttpRequest $request): ?Result
    {
        return null;
    }

    protected function getText(): string
    {
        return 'Delete';
    }
}

final class DemoUnitActionsProvider extends DataProvider
{
    public function prepareActions(): array
    {
        return [
            new DemoOpenUnitAction(),
            new SeparatorAction(),
            new DemoDeleteUnitAction(),
        ];
    }
}

$rows = new Rows(
    new EmptyRowAssembler(['TITLE']),
    new DemoUnitActionsProvider()
);

$result = $rows->prepareRows([
    ['ID' => 5, 'TITLE' => 'North'],
]);

foreach ($result[0]['actions'] as $control)
{
    echo ($control['TEXT'] ?? '---') . PHP_EOL;
}
```

Код выведет строки `Open`, `---` и `Delete`.

## Смотрите также

- [DataProvider::prepareControls](prepare-controls.md)
- [Rows::getActions](../../rows/get-actions.md)
- [Rows::processRequest](../../rows/process-request.md)
