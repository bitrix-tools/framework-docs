---
title: DataSectionInterface — интерфейс раздела данных в AJAX-ответе
description: Интерфейс Bitrix\Main\Engine\Response\ContentArea\DataSectionInterface добавляет к HTML-блоку раздел данных. Ответ HtmlContent отдает раздел отдельным ключом рядом с HTML.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Engine\Response\ContentArea`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Интерфейс `DataSectionInterface` описывает блок HTML, который кроме HTML отдает клиенту данные. Например, блок отдает HTML карточки и ее поля для кода страницы. Методы интерфейса задают имя раздела и его содержимое.

Интерфейс работает только вместе с [ContentAreaInterface](../content-area-interface/index.md). Ответ `Bitrix\Main\Engine\Response\HtmlContent` читает раздел данных, и больше нигде ядро его не читает. Если объект, который передали в конструктор ответа, реализует `DataSectionInterface`, ответ добавляет в ключ `data` еще один ключ. Метод [getSectionName](get-section-name.md) возвращает имя ключа, метод [getSectionData](get-section-data.md) — значение.

Ответ с разделом `unit` устроен так:

```json
{
    "status": "success",
    "data": {
        "html": "HTML блока",
        "assets": {"css": [], "js": [], "string": []},
        "additionalParams": [],
        "unit": {"code": "kg"}
    },
    "errors": []
}
```

Ответ `HtmlContent` вызывает методы раздела после [getHtml](../content-area-interface/get-html.md). Поэтому данные можно собрать при выводе HTML и вернуть в разделе.

В ядре интерфейс реализует класс `Bitrix\Main\Engine\Response\ContentArea\Component`. Раздел `componentResult` этого класса содержит ключи результата компонента, которые перечислили в аргументе `dataKeys` ответа [Component](../../component/index.md) или метода контроллера `renderComponentAjax`.

Подробнее — в разделе [Отрисовать компонент для AJAX](../../../../../../framework/controllers.md#render-component-ajax) статьи «Контроллеры».

## Методы интерфейса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [getSectionName](get-section-name.md) | Возвращает имя раздела данных | |
| [getSectionData](get-section-data.md) | Возвращает данные раздела | |

## Примеры

**Пример.** Класс `DemoUnitCard` выводит карточку единицы измерения и отдает ее поля в разделе `unit`. Код создает ответ `HtmlContent` и выводит ключи из `data` и содержимое раздела:

```php
<?php
use Bitrix\Main\Engine\Response\ContentArea\ContentAreaInterface;
use Bitrix\Main\Engine\Response\ContentArea\DataSectionInterface;
use Bitrix\Main\Engine\Response\HtmlContent;
use Bitrix\Main\Web\Json;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnitCard implements ContentAreaInterface, DataSectionInterface
{
    public function __construct(private array $unit)
    {
    }

    public function getHtml()
    {
        return '<div class="unit-card">' . htmlspecialcharsbx($this->unit['title']) . '</div>';
    }

    public function getSectionName(): string
    {
        return 'unit';
    }

    public function getSectionData()
    {
        return ['code' => $this->unit['code']];
    }
}

$response = new HtmlContent(new DemoUnitCard(['code' => 'kg', 'title' => 'Kilogram']));
$data = Json::decode($response->getContent())['data'];

echo implode(', ', array_keys($data)) . PHP_EOL;
echo Json::encode($data['unit']);
```

Код выведет:

```text
html, assets, additionalParams, unit
{"code":"kg"}
```

## Смотрите также

- [ContentAreaInterface](../content-area-interface/index.md)
- [AjaxJson](../../ajax-json/index.md)
- [Контроллеры](../../../../../../framework/controllers.md#render-component-ajax)
