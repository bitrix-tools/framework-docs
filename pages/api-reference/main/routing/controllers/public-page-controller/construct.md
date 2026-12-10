---
title: Создать обработчик для файла публичной страницы PublicPageController::__construct
description: Конструктор PublicPageController сохраняет путь к файлу публичной страницы, который обработчик подключит по маршруту.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `PublicPageController::__construct` создает обработчик маршрута для файла публичной страницы. Конструктор только сохраняет путь и не проверяет, есть ли файл.

Сигнатура метода в классе `Bitrix\Main\Routing\Controllers\PublicPageController`:

```php
public function __construct($path)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| path\* | `string` | Задает путь к файлу страницы от корня сайта, например `/units/detail.php` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Примеры

**Пример.** Файл маршрутов `/local/routes/units.php` направляет адреса вида `/units/kg/` на страницу `/units/detail.php`:

```php
<?php
use Bitrix\Main\Routing\Controllers\PublicPageController;
use Bitrix\Main\Routing\RoutingConfigurator;

return static function (RoutingConfigurator $routes) {
    $routes
        ->any('/units/{code}/', new PublicPageController('/units/detail.php'))
        ->where('code', '[a-z]+')
    ;
};
```

Страница получит значение параметра `code` из `$_GET['code']`. Файл маршрутов подключают в настройках, как показано в разделе [Конфигурация](../../../../../framework/routing.md#configuration) статьи «Роутинг».

## Смотрите также

- [PublicPageController::getPath](get-path.md)
- [RoutingConfiguration::any](../../routing-configuration/any.md)
