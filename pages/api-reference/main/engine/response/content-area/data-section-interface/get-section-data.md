---
title: Вернуть данные раздела DataSectionInterface::getSectionData
description: Метод DataSectionInterface::getSectionData возвращает данные, которые ответ HtmlContent отдает клиенту в разделе рядом с HTML.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `DataSectionInterface::getSectionData` возвращает данные раздела. Ответ `Bitrix\Main\Engine\Response\HtmlContent` кодирует их в JSON вместе с остальным ответом и записывает в ключ `data` под именем из [getSectionName](get-section-name.md).

Сигнатура метода в интерфейсе `Bitrix\Main\Engine\Response\ContentArea\DataSectionInterface`:

```php
public function getSectionData();
```

## Возвращаемое значение

Реализация возвращает массив с данными раздела. Сигнатура не объявляет тип возврата, и `HtmlContent` не проверяет значение. Клиент получит значение в JSON как есть.

Класс `Bitrix\Main\Engine\Response\ContentArea\Component` возвращает часть результата компонента:

- если `dataKeys` — массив ключей, метод оставляет в результате компонента только эти ключи,
- если `dataKeys` — функция, метод передает ей результат компонента и возвращает то, что вернет функция,
- если `dataKeys` пустой, метод возвращает пустой массив.

## Особенности

- `HtmlContent` вызывает метод после [getHtml](../content-area-interface/get-html.md). Данные, которые объект собрал при выводе HTML, уже доступны.
- Не возвращайте в разделе данные, которые пользователю видеть нельзя. Клиент получает раздел целиком.

## Примеры

**Пример.** Класс `DemoUnitList` выводит список единиц измерения и при выводе считает строки. Число строк класс отдает в разделе `listInfo`. Код создает ответ `HtmlContent` и выводит этот раздел:

```php
<?php
use Bitrix\Main\Engine\Response\ContentArea\ContentAreaInterface;
use Bitrix\Main\Engine\Response\ContentArea\DataSectionInterface;
use Bitrix\Main\Engine\Response\HtmlContent;
use Bitrix\Main\Web\Json;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnitList implements ContentAreaInterface, DataSectionInterface
{
    private int $count = 0;

    public function __construct(private array $units)
    {
    }

    public function getHtml()
    {
        $html = '';
        foreach ($this->units as $title)
        {
            $html .= '<li>' . htmlspecialcharsbx($title) . '</li>';
            $this->count++;
        }

        return '<ul>' . $html . '</ul>';
    }

    public function getSectionName(): string
    {
        return 'listInfo';
    }

    public function getSectionData()
    {
        return ['count' => $this->count];
    }
}

$response = new HtmlContent(new DemoUnitList(['Kilogram', 'Meter']));

echo Json::encode(Json::decode($response->getContent())['data']['listInfo']);
```

Код выведет `{"count":2}`.

Метод `getSectionData` вернул число строк, которое посчитал метод `getHtml`.

## Смотрите также

- [DataSectionInterface::getSectionName](get-section-name.md)
- [ContentAreaInterface::getHtml](../content-area-interface/get-html.md)
