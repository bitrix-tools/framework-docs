---
title: Подписать параметры компонента Export::signExportParameters
description: Метод Export::signExportParameters подписывает параметры компонента выгрузки для контроллера, на котором его вызвали. Без такой подписи контроллер не выполняет компонент.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Export::signExportParameters` подписывает параметры компонента выгрузки. Подпись действует только для контроллера, на котором вызвали метод, и только для переданного имени компонента. Строку подписи передают в параметре запроса `signedParameters`.

Сигнатура метода в классе `Bitrix\Main\Controller\Export`:

```php
public static function signExportParameters(string $componentName, array $parameters): string
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| componentName\* | `string` | Задает имя компонента выгрузки. Строка должна совпадать со значением параметра `COMPONENT_NAME` в запросе |
| parameters\* | `array` | Задает параметры компонента. Контроллер передает их компоненту вместе с параметрами шага |

## Возвращаемое значение

Метод возвращает строку подписанных параметров.

## Особенности

- Вызывайте метод на классе своего контроллера, например `\My\Content\Infrastructure\Controller\Ajax\Export::signExportParameters`. Подпись, полученную на другом классе, контроллер не примет, и действия `dispatcher` и `export` ответят ошибкой `Component name is not allowed.`.
- Подпись привязана к строке имени компонента. Если в `COMPONENT_NAME` передать имя в другом написании, контроллер подпись не примет.

## Примеры

**Пример.** Код подписывает одинаковые параметры для двух контроллеров и для двух имен компонента. Все три подписи различаются:

```php
<?php
use Bitrix\Main\Controller\Export;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoDocumentExport extends Export
{
    protected $module = 'main';
}

class DemoReportExport extends Export
{
    protected $module = 'main';
}

$parameters = ['STATUS' => 'published'];

$document = DemoDocumentExport::signExportParameters('my:content.export', $parameters);
$report = DemoReportExport::signExportParameters('my:content.export', $parameters);
$otherComponent = DemoDocumentExport::signExportParameters('my:content.report', $parameters);

var_dump($document !== '');
var_dump($document === $report);
var_dump($document === $otherComponent);
```

Код выведет:

```text
bool(true)
bool(false)
bool(false)
```

## Смотрите также

- [Export — подписать параметры компонента](index.md#sign)
- [Export::getExportControllerIdentity](get-export-controller-identity.md)
