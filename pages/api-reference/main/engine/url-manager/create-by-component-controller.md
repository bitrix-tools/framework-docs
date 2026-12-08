---
title: Построить адрес действия контроллера компонента UrlManager::createByComponentController
description: Метод UrlManager::createByComponentController строит адрес действия контроллера из файла ajax.php компонента с параметрами c и mode=ajax.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UrlManager::createByComponentController` строит адрес действия контроллера, который объявлен в файле `ajax.php` компонента. Метод вычисляет имя компонента из пути к файлу класса контроллера.

Сигнатура метода в классе `Bitrix\Main\Engine\UrlManager`:

```php
public function createByComponentController(Controller $controller, $action, $params = array(), $absolute = false)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| controller\* | [Bitrix\Main\Engine\Controller](../controller/index.md) | Задает контроллер компонента |
| action\* | `string` | Задает имя действия, например `checkDateFormat` |
| params | `array` | Задает параметры запроса. По умолчанию — пустой массив |
| absolute | `bool` | Значение `true` добавляет схему и хост. По умолчанию — `false` |

Типы `action`, `params` и `absolute` описывают назначение аргументов. Сигнатура PHP объявляет только тип `controller`.

## Возвращаемое значение

Метод возвращает объект [Uri](../../web/uri/index.md). Параметр `action` содержит только имя действия. После параметров из `params` метод добавляет:

- `c` — имя компонента, например `bitrix:main.ui.filter`,
- `mode` — значение `ajax`.

## Особенности

- Имя компонента — часть пути после каталога `/components/`, производитель и имя через двоеточие. Если в пути после `/components/` один каталог, имя компонента — этот каталог.
- Метод заменяет значения `c` и `mode` из `params` своими.
- Метод не проверяет, что файл класса лежит в каталоге `/components/`. Для контроллера модуля параметр `c` получит некорректное значение, которое зависит от абсолютного пути к файлу. Например, для сайта в `/var/www` и контроллера `Bitrix\Main\Controller\UserOption` — `rix:modules`. Для таких контроллеров вызывайте [createByController](create-by-controller.md) или метод контроллера [getActionUri](../controller/get-action-uri.md), который выбирает метод сам.

## Примеры

**Пример.** Код подключает файл `ajax.php` компонента `main.ui.filter` и строит адрес действия `checkDateFormat` его контроллера:

```php
<?php
use Bitrix\Main\Engine\UrlManager;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';
require_once $_SERVER['DOCUMENT_ROOT'] . '/bitrix/components/bitrix/main.ui.filter/ajax.php';

$uri = UrlManager::getInstance()->createByComponentController(
    new CMainUIFilterAjaxController(),
    'checkDateFormat',
    ['value' => '04.12.2026']
);

echo $uri->getUri();
```

Код выведет `/bitrix/services/main/ajax.php?action=checkDateFormat&SITE_ID=s1&value=04.12.2026&c=bitrix%3Amain.ui.filter&mode=ajax`. Значение `SITE_ID` зависит от сайта.

## Смотрите также

- [Controller::getActionUri](../controller/get-action-uri.md)
- [UrlManager::createByBitrixComponent](create-by-bitrix-component.md)
- [UrlManager::create](create.md)
