---
title: Получить тип ресурса Asset::getType
description: Метод Asset::getType возвращает тип ресурса, который задает класс-наследник.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Asset::getType` возвращает тип ресурса.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Resource\Asset`:

```php
public function getType()
```

## Возвращаемое значение

Строка с типом: `js`, `css`, `layout` или `lang`. Значение задает класс-наследник, поэтому у объекта `JsAsset` метод всегда возвращает `js`.

## Особенности

- Значение не зависит от пути: тип задан в свойстве наследника.
- По типу пакет раскладывает ресурсы при сборке — какие вызовы получает загрузчик, зависит от него. Об этом — на странице [Package::toArray](../package/to-array.md).
- Метод сравнивает тип в [setPath](set-path.md): путь с чужим расширением не принимается.

## Примеры

**Пример.** Код выводит тип у ресурса, созданного по пути, и у ресурса с содержимым:

```php
<?php
use Bitrix\Main\Web\WebPacker\Resource\Asset;
use Bitrix\Main\Web\WebPacker\Resource\JsAsset;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo Asset::create('/bitrix/js/main/colorpicker/css/colorpicker.css')->getType() . PHP_EOL;
echo (new JsAsset())->setContent("console.log('demo');")->getType() . PHP_EOL;
```

Код выведет:

```text
css
js
```

## Смотрите также

- [Asset::getTypeList](get-type-list.md)
- [Asset::detectType](detect-type.md)
