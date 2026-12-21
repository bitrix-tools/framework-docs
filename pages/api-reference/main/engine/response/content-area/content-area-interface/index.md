---
title: ContentAreaInterface — интерфейс блока HTML для AJAX-ответа
description: Интерфейс Bitrix\Main\Engine\Response\ContentArea\ContentAreaInterface описывает блок HTML, который ответ HtmlContent отдает в AJAX-ответе вместе с CSS и JS страницы.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Engine\Response\ContentArea`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Интерфейс `ContentAreaInterface` описывает блок HTML, который действие контроллера отдает в AJAX-ответе. Метод [getHtml](get-html.md) объекта возвращает HTML блока.

Ответ `Bitrix\Main\Engine\Response\HtmlContent` принимает объект с этим интерфейсом первым аргументом конструктора:

```php
public function __construct(ContentAreaInterface $content, $status = self::STATUS_SUCCESS, ?ErrorCollection $errorCollection = null, array $additionalResponseParams = [])
```

Конструктор `HtmlContent` сразу вызывает `getHtml` и собирает CSS и JS, которые код зарегистрировал в `Bitrix\Main\Page\Asset` к этому моменту. В них попадают и ресурсы, которые подключил сам метод `getHtml`. Ответ получает формат [AjaxJson](../../ajax-json/index.md). В ключе `data` ответ передает такие ключи:

| Ключ | Что содержит |
| --- | --- |
| `html` | Результат `getHtml` |
| `assets` | Содержит три списка ресурсов. `css` и `js` — подключаемые файлы стилей и скриптов, `string` — строки для вставки в страницу |
| `additionalParams` | Массив `additionalResponseParams` из конструктора `HtmlContent` |

Если объект реализует еще и [DataSectionInterface](../data-section-interface/index.md), ответ добавляет в `data` ключ с разделом данных объекта.

Ответ `HtmlContent` добавляет заголовок `X-Process-Assets`. По этому заголовку функция `BX.ajax.runAction` сама подключает на странице ресурсы из ключа `assets`. Код страницы сам вставляет HTML в страницу, например через `BX.Runtime.html`.

Реализации в ядре:

- `Bitrix\Main\Engine\Response\ContentArea\Component` — выполняет компонент. Ответ `Bitrix\Main\Engine\Response\Component` и метод контроллера `renderComponentAjax` используют этот класс.
- `Bitrix\Main\UserField\Engine\SettingsArea` — выводит форму настроек пользовательского поля.

Для компонента свой класс не нужен — верните из действия результат `renderComponentAjax`. Реализуйте интерфейс, если HTML собирает не компонент, например свой шаблон или готовая строка.

Подробнее — в разделе [Отрисовать компонент для AJAX](../../../../../../framework/controllers.md#render-component-ajax) статьи «Контроллеры».

## Методы интерфейса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [getHtml](get-html.md) | Возвращает HTML блока | |

## Примеры

**Пример.** Класс `DemoUnitCard` выводит карточку единицы измерения. Действие контроллера возвращает карточку ответом `HtmlContent`. Код запускает действие из консоли и выводит ключи из `data`, кроме списков ресурсов:

```php
<?php
use Bitrix\Main\Engine\Controller;
use Bitrix\Main\Engine\Response\ContentArea\ContentAreaInterface;
use Bitrix\Main\Engine\Response\HtmlContent;
use Bitrix\Main\Web\Json;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnitCard implements ContentAreaInterface
{
    public function __construct(private string $code, private string $title)
    {
    }

    public function getHtml()
    {
        return '<div class="unit-card">'
            . htmlspecialcharsbx($this->title) . ' (' . htmlspecialcharsbx($this->code) . ')'
            . '</div>';
    }
}

final class DemoUnitController extends Controller
{
    public function configureActions()
    {
        return [
            'card' => [
                'prefilters' => [],
            ],
        ];
    }

    public function cardAction(string $code): HtmlContent
    {
        return new HtmlContent(new DemoUnitCard($code, 'Kilogram'), additionalResponseParams: ['code' => $code]);
    }
}

$response = (new DemoUnitController())->run('card', [['code' => 'kg']]);
$content = Json::decode($response->getContent());

echo $content['status'] . PHP_EOL;
echo $content['data']['html'] . PHP_EOL;
echo Json::encode($content['data']['additionalParams']) . PHP_EOL;
echo implode(', ', array_keys($content['data']['assets']));
```

Код выведет:

```text
success
<div class="unit-card">Kilogram (kg)</div>
{"code":"kg"}
css, js, string
```

## Смотрите также

- [DataSectionInterface](../data-section-interface/index.md)
- [AjaxJson](../../ajax-json/index.md)
- [Контроллеры](../../../../../../framework/controllers.md#render-component-ajax)
- [Request и Response](../../../../../../framework/request-response.md#response-component)
