---
title: Component — ответ с HTML компонента для AJAX
description: Класс Bitrix\Main\Engine\Response\Component выполняет компонент и возвращает JSON-ответ с HTML компонента, подключенными ресурсами и выбранными ключами arResult.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Engine\Response`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Component` — ответ AJAX-действия, который содержит HTML компонента. Конструктор сразу выполняет компонент методом `$APPLICATION->IncludeComponent` и записывает его вывод в JSON-ответ. Функция `BX.ajax.runAction` подключает на странице CSS- и JS-файлы из ответа, а HTML на страницу вставляет ваш код.

В действии контроллера тот же ответ создает защищенный метод `renderComponentAjax` класса [Controller](../../controller/index.md). Он принимает те же аргументы, но `dataKeys` — только массивом.

Если HTML собирает не компонент, верните ответ `Bitrix\Main\Engine\Response\HtmlContent` с объектом [ContentAreaInterface](../content-area/content-area-interface/index.md).

Подробнее — в разделах [Component](../../../../../framework/request-response.md#response-component) статьи «Request и Response» и [Отрисовать компонент для AJAX](../../../../../framework/controllers.md#render-component-ajax) статьи «Контроллеры».

## Как создать ответ {#create}

Конструктор принимает имя, шаблон и параметры компонента, а также данные для ответа:

```php
public function __construct(
    $componentName,
    $componentTemplate = '',
    array $componentParams = [],
    array $additionalResponseParams = [],
    $dataKeys = []
)
```

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| componentName\* | `string` | Задает имя компонента, например `bitrix:main.include` |
| componentTemplate | `string` | Задает шаблон компонента. По умолчанию — пустая строка, компонент выводит шаблон `.default` |
| componentParams | `array` | Задает параметры компонента. По умолчанию — `[]` |
| additionalResponseParams | `array` | Задает данные для ключа `additionalParams` в ответе. По умолчанию — `[]` |
| dataKeys | `array`, `callable` | Задает данные для ключа `componentResult`. Массив — список ключей `$arResult`. Функция получает `$arResult` и возвращает данные для ответа. По умолчанию — `[]` |

Функцию в `dataKeys` передавайте замыканием или строкой с ее именем. Массив вида `[$object, 'method']` класс считает списком ключей, и конструктор завершается ошибкой `Error`.

{% note warning "" %}

Передавайте в `dataKeys` только те ключи, которые можно показать пользователю. Клиент получит их значения целиком.

{% endnote %}

Если компонента с таким именем нет, результат зависит от `dataKeys`. Без `dataKeys` конструктор создает ответ со статусом `success`. С массивом ключей конструктор выбрасывает `TypeError`.

## Что содержит ответ {#content}

Тело ответа — JSON с ключами `status`, `data` и `errors`, как у [AjaxJson](../ajax-json/index.md). Статус всегда `success`, массив `errors` пустой. Ключ `data` содержит:

| Ключ | Значение |
| --- | --- |
| `html` | HTML, который вывел компонент |
| `assets` | Ресурсы страницы: списки CSS- и JS-файлов в ключах `css` и `js`, строки ресурсов, например теги `<script>`, в ключе `string` |
| `additionalParams` | Массив из аргумента `additionalResponseParams` |
| `componentResult` | Данные из `$arResult`, которые выбрал аргумент `dataKeys`. Без `dataKeys` — пустой массив. Ключей, которых нет в `$arResult`, в ответе не будет |

Класс собирает ресурсы из [Asset](../../../page/asset/index.md) в момент создания ответа. В них попадают все ресурсы, которые код подключил к этому моменту, а не только ресурсы компонента.

Ответ добавляет заголовок `X-Process-Assets: assets`.

## Наследование {#inheritance}

Класс объявлен `final`. Он наследует `Bitrix\Main\Engine\Response\HtmlContent`, а `HtmlContent` — [AjaxJson](../ajax-json/index.md). Своих методов, кроме конструктора, у класса нет.

Унаследованные методы работают как в классе [AjaxJson](../ajax-json/index.md). Методы `createSuccess`, `createError` и `createDenied` создают объект `AjaxJson`, а не `Component`.

## Примеры

**Пример.** Код создает включаемую область `demo_api_area.php`, выполняет компонент `bitrix:main.include` и выводит HTML, дополнительные данные и ключ `FILE` из `$arResult`. В конце код удаляет файл:

```php
<?php
use Bitrix\Main\Engine\Response\Component;
use Bitrix\Main\IO\File;
use Bitrix\Main\Web\Json;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$path = '/upload/demo_api_area.php';
File::putFileContents($_SERVER['DOCUMENT_ROOT'] . $path, '<p>Units: 3</p>');

try
{
    $response = new Component(
        'bitrix:main.include',
        '',
        [
            'AREA_FILE_SHOW' => 'file',
            'PATH' => $path,
        ],
        ['source' => 'demo'],
        ['FILE']
    );

    $data = Json::decode($response->getContent())['data'];

    echo $data['html'] . PHP_EOL;
    echo $data['additionalParams']['source'] . PHP_EOL;
    echo $data['componentResult']['FILE'] . PHP_EOL;
}
finally
{
    File::deleteFile($_SERVER['DOCUMENT_ROOT'] . $path);
}
```

Код выведет `<p>Units: 3</p>`, `demo` и полный путь к файлу, например `/opt/www/upload/demo_api_area.php`.

## Смотрите также

- [AjaxJson](../ajax-json/index.md)
- [ContentAreaInterface](../content-area/content-area-interface/index.md)
- [Controller](../../controller/index.md)
- [Request и Response](../../../../../framework/request-response.md#response-component)
- [Контроллеры](../../../../../framework/controllers.md#render-component-ajax)
