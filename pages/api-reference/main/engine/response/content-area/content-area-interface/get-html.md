---
title: Вернуть HTML блока ContentAreaInterface::getHtml
description: Метод ContentAreaInterface::getHtml возвращает HTML блока, который ответ HtmlContent передает в ключе html AJAX-ответа.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ContentAreaInterface::getHtml` возвращает HTML блока. Код действия не вызывает метод напрямую — это делает конструктор ответа `Bitrix\Main\Engine\Response\HtmlContent`. Конструктор вызывает `getHtml` один раз и записывает результат в ключ `html` данных ответа.

Сигнатура метода в интерфейсе `Bitrix\Main\Engine\Response\ContentArea\ContentAreaInterface`:

```php
public function getHtml();
```

## Возвращаемое значение

Реализация возвращает строку с HTML. Сигнатура не объявляет тип возврата, и `HtmlContent` не проверяет значение. Если вернуть число или массив, клиент получит его в ключе `html` как есть.

## Особенности

- `HtmlContent` вызывает метод в своем конструкторе, а не при отправке ответа. Сразу после вызова конструктор собирает ресурсы. Поэтому CSS и JS, которые метод подключил через `Bitrix\Main\Page\Asset` или `Bitrix\Main\UI\Extension::load`, попадают в ключ `assets` ответа.
- Метод должен вернуть HTML, а не вывести его. Перед отправкой ответ очищает буферы вывода, и клиент не получит выведенный текст. Если HTML выводит шаблон или компонент, перехватите вывод — вызовите `ob_start()` перед выводом и `ob_get_clean()` после. Так делает класс `Bitrix\Main\Engine\Response\ContentArea\Component`.
- Экранируйте данные, которые вставляете в HTML, например функцией `htmlspecialcharsbx`.

## Примеры

**Пример.** Класс `DemoUnitList` подключает шаблон, который выводит HTML, и перехватывает вывод в строку. Роль шаблона в примере играет метод `renderTemplate`. Код создает ответ `HtmlContent` и выводит HTML из ключа `html`:

```php
<?php
use Bitrix\Main\Engine\Response\ContentArea\ContentAreaInterface;
use Bitrix\Main\Engine\Response\HtmlContent;
use Bitrix\Main\Web\Json;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnitList implements ContentAreaInterface
{
    public function __construct(private array $units)
    {
    }

    public function getHtml()
    {
        ob_start();
        $this->renderTemplate();

        return ob_get_clean();
    }

    private function renderTemplate(): void
    {
        echo '<ul>';
        foreach ($this->units as $code => $title)
        {
            echo '<li>' . htmlspecialcharsbx($title) . ' (' . htmlspecialcharsbx($code) . ')</li>';
        }
        echo '</ul>';
    }
}

$response = new HtmlContent(new DemoUnitList(['kg' => 'Kilogram', 'm' => 'Meter']));

echo Json::decode($response->getContent())['data']['html'];
```

Код выведет `<ul><li>Kilogram (kg)</li><li>Meter (m)</li></ul>`.

## Смотрите также

- [ContentAreaInterface](index.md)
- [DataSectionInterface::getSectionData](../data-section-interface/get-section-data.md)
