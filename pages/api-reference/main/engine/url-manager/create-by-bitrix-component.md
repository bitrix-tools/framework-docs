---
title: Построить адрес действия компонента UrlManager::createByBitrixComponent
description: Метод UrlManager::createByBitrixComponent строит адрес действия класса компонента с интерфейсом Controllerable с параметрами c и mode=class.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UrlManager::createByBitrixComponent` строит адрес действия, которое объявлено в классе компонента. Класс компонента для этого реализует интерфейс [Controllerable](../contract/controllerable/index.md).

Сигнатура метода в классе `Bitrix\Main\Engine\UrlManager`:

```php
public function createByBitrixComponent(\CBitrixComponent $component, $action, $params = array(), $absolute = false)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| component\* | `CBitrixComponent` | Задает компонент. Метод берет имя компонента из `getName` |
| action\* | `string` | Задает имя действия, например `save` |
| params | `array` | Задает параметры запроса. По умолчанию — пустой массив |
| absolute | `bool` | Значение `true` добавляет схему и хост. По умолчанию — `false` |

Типы `action`, `params` и `absolute` описывают назначение аргументов. Сигнатура PHP объявляет только тип `component`.

## Возвращаемое значение

Метод возвращает объект [Uri](../../web/uri/index.md). Параметр `action` содержит только имя действия. После параметров из `params` метод добавляет:

- `c` — имя компонента, например `bitrix:main.interface.buttons`,
- `mode` — значение `class`.

## Особенности

- Метод заменяет значения `c` и `mode` из `params` своими.
- Метод не проверяет, что компонент реализует `Controllerable`.
- Для компонента без `initComponent` метод `getName` возвращает `null`, и параметра `c` в адресе нет.

## Примеры

**Пример.** Код инициализирует компонент `bitrix:main.interface.buttons` по имени и строит адрес его действия `save`. Класс этого компонента реализует `Controllerable`:

```php
<?php
use Bitrix\Main\Engine\UrlManager;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$component = new CBitrixComponent();
$component->initComponent('bitrix:main.interface.buttons');

$uri = UrlManager::getInstance()->createByBitrixComponent($component, 'save', ['id' => 5]);

echo $uri->getUri();
```

Код выведет `/bitrix/services/main/ajax.php?action=save&SITE_ID=s1&id=5&c=bitrix%3Amain.interface.buttons&mode=class`. Значение `SITE_ID` зависит от сайта.

В методе класса компонента передайте `$this` вместо нового объекта, например `UrlManager::getInstance()->createByBitrixComponent($this, 'save')`.

## Смотрите также

- [Controllerable](../contract/controllerable/index.md)
- [UrlManager::createByComponentController](create-by-component-controller.md)
- [UrlManager::create](create.md)
