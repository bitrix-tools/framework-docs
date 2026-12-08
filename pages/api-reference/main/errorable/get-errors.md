---
title: Получить ошибки объекта Errorable::getErrors
description: Метод Errorable::getErrors возвращает массив ошибок, которые накопил объект. Контроллер вызывает его у действия, фильтра и компонента.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Errorable::getErrors` возвращает ошибки, которые накопил объект. Контроллер вызывает метод у действия и у обработчика `onBeforeAction`, например префильтра, который остановил действие. Действие `InlineAction` забирает ошибки компонента с AJAX-действиями. Контроллер добавляет полученные ошибки к своим.

Сигнатура метода в интерфейсе `Bitrix\Main\Errorable`:

```php
public function getErrors();
```

## Возвращаемое значение

Метод возвращает массив объектов [Error](../error/index.md). Классы ядра, которые реализуют интерфейс, возвращают пустой массив, если ошибок нет.

## Примеры

**Пример.** Функция выводит коды ошибок любого объекта с интерфейсом `Errorable`. Код передает в нее фильтр [Csrf](../engine/action-filter/csrf/index.md) после проверки запроса без токена:

```php
<?php
use Bitrix\Main\Engine\ActionFilter\Csrf;
use Bitrix\Main\Errorable;
use Bitrix\Main\Event;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

function printErrorCodes(Errorable $source): void
{
    foreach ($source->getErrors() as $error)
    {
        echo $error->getCode() . PHP_EOL;
    }
}

$filter = new Csrf(returnNew: false);
$filter->onBeforeAction(new Event('main', 'OnDemoCheck'));

printErrorCodes($filter);
```

Код выведет `invalid_csrf`.

## Смотрите также

- [Errorable::getErrorByCode](get-error-by-code.md)
- [ErrorableImplementation::getErrors](../errorable-implementation/get-errors.md)
- [Controller::getErrors](../engine/controller/get-errors.md)
