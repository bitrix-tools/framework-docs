---
title: Получить пункты меню строки DataProvider::prepareControls
description: Метод Grid\Row\Action\DataProvider::prepareControls собирает пункты контекстного меню для одной строки грида из действий провайдера.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `DataProvider::prepareControls` возвращает пункты контекстного меню для одной строки грида. Для этого метод вызывает [prepareActions](prepare-actions.md) и у каждого действия получает пункт меню методом [getControl](../action/get-control.md).

Коллекция строк [Rows](../../rows/index.md) сама вызывает этот метод для каждой строки и записывает результат в ключ `actions` строки.

Сигнатура метода в классе `Bitrix\Main\Grid\Row\Action\DataProvider`:

```php
public function prepareControls(array $rawFields): array
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| rawFields\* | `array` | Задает исходные данные строки. Метод передает их в `getControl` каждого действия |

## Возвращаемое значение

Метод возвращает массив пунктов меню, ключи — номера от нуля. Порядок пунктов совпадает с порядком действий из `prepareActions`. Если действие вернуло `null`, его пункта в массиве нет. Если действий нет, массив пуст.

## Особенности

- Метод не запоминает действия и при каждом вызове заново вызывает `prepareActions`.
- Если в коллекцию строк передали несколько провайдеров, часть пунктов меню может пропасть. Причина и решение описаны на странице метода [Rows::prepareRows](../../rows/prepare-rows.md).

## Примеры

**Пример.** Действие `Publish` показывает пункт только для неопубликованных строк. Провайдер возвращает разное меню для двух строк:

```php
<?php
use Bitrix\Main\Grid\Row\Action\BaseAction;
use Bitrix\Main\Grid\Row\Action\DataProvider;
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoEditUnitAction extends BaseAction
{
    public static function getId(): ?string
    {
        return 'demo_edit_unit';
    }

    public function processRequest(HttpRequest $request): ?Result
    {
        return null;
    }

    protected function getText(): string
    {
        return 'Edit';
    }
}

final class DemoPublishUnitAction extends BaseAction
{
    public static function getId(): ?string
    {
        return 'demo_publish_unit';
    }

    public function processRequest(HttpRequest $request): ?Result
    {
        return null;
    }

    protected function getText(): string
    {
        return 'Publish';
    }

    public function getControl(array $rawFields): ?array
    {
        if (($rawFields['PUBLISHED'] ?? 'N') === 'Y')
        {
            return null;
        }

        return parent::getControl($rawFields);
    }
}

final class DemoUnitActionsProvider extends DataProvider
{
    public function prepareActions(): array
    {
        return [
            new DemoEditUnitAction(),
            new DemoPublishUnitAction(),
        ];
    }
}

$provider = new DemoUnitActionsProvider();

$rawRows = [
    ['ID' => 5, 'PUBLISHED' => 'N'],
    ['ID' => 7, 'PUBLISHED' => 'Y'],
];
foreach ($rawRows as $rawFields)
{
    $texts = array_column($provider->prepareControls($rawFields), 'TEXT');
    echo $rawFields['ID'] . ': ' . implode(', ', $texts) . PHP_EOL;
}
```

Код выведет строки `5: Edit, Publish` и `7: Edit`.

## Смотрите также

- [DataProvider::prepareActions](prepare-actions.md)
- [BaseAction::getControl](../base-action/get-control.md)
- [Rows::prepareRows](../../rows/prepare-rows.md)
