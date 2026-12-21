---
title: Вернуть имя раздела данных DataSectionInterface::getSectionName
description: Метод DataSectionInterface::getSectionName возвращает имя ключа, под которым ответ HtmlContent отдает раздел данных.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `DataSectionInterface::getSectionName` возвращает имя раздела данных. Ответ `Bitrix\Main\Engine\Response\HtmlContent` добавляет в ключ `data` ключ с этим именем, а значение берет из [getSectionData](get-section-data.md).

Сигнатура метода в интерфейсе `Bitrix\Main\Engine\Response\ContentArea\DataSectionInterface`:

```php
public function getSectionName(): string;
```

## Возвращаемое значение

Реализация возвращает имя раздела, например `unit`. Класс `Bitrix\Main\Engine\Response\ContentArea\Component` возвращает `componentResult`.

## Особенности

- Не называйте раздел `html`, `assets` или `additionalParams`. `HtmlContent` записывает раздел после этих ключей, и раздел с таким именем заменит HTML, ресурсы или дополнительные параметры ответа.
- `HtmlContent` вызывает метод один раз, в своем конструкторе.

## Примеры

**Пример.** Код показывает, что раздел с именем `html` заменяет HTML блока в ответе:

```php
<?php
use Bitrix\Main\Engine\Response\ContentArea\ContentAreaInterface;
use Bitrix\Main\Engine\Response\ContentArea\DataSectionInterface;
use Bitrix\Main\Engine\Response\HtmlContent;
use Bitrix\Main\Web\Json;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnitCard implements ContentAreaInterface, DataSectionInterface
{
    public function __construct(private string $sectionName)
    {
    }

    public function getHtml()
    {
        return '<div class="unit-card">Kilogram</div>';
    }

    public function getSectionName(): string
    {
        return $this->sectionName;
    }

    public function getSectionData()
    {
        return ['code' => 'kg'];
    }
}

foreach (['unit', 'html'] as $sectionName)
{
    $response = new HtmlContent(new DemoUnitCard($sectionName));
    $data = Json::decode($response->getContent())['data'];

    echo $sectionName . ': ' . (is_array($data['html']) ? Json::encode($data['html']) : $data['html']) . PHP_EOL;
}
```

Код выведет:

```text
unit: <div class="unit-card">Kilogram</div>
html: {"code":"kg"}
```

С разделом `html` клиент получит в ключе `html` данные раздела вместо HTML.

## Смотрите также

- [DataSectionInterface::getSectionData](get-section-data.md)
- [DataSectionInterface](index.md)
