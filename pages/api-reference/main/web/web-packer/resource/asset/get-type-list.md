---
title: Получить список типов ресурсов Asset::getTypeList
description: Статический метод Asset::getTypeList возвращает типы ресурсов, которые поддерживает сборка.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `Asset::getTypeList` возвращает список типов ресурсов пакета.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Resource\Asset`:

```php
public static function getTypeList()
```

## Возвращаемое значение

Массив строк: `js`, `css`, `layout`, `lang` — в этом порядке. Значения совпадают с константами класса `JS`, `CSS`, `LAYOUT`, `LANG`.

## Особенности

- Метод возвращает новый массив, а не свойство: изменить список через результат нельзя.
- Порядок в этом списке не задает порядок сборки. Порядок типов в пакете определяет `Package::getOrderedTypeList`: `css`, `lang`, `layout`, `js`.
- Список используют, чтобы отбросить ключи ресурсов, которых сборка не знает: так делает разбор расширения в `Builder::getModules`.

## Примеры

**Пример.** Код выводит список типов и проверяет, что все они попали в него:

```php
<?php
use Bitrix\Main\Web\WebPacker\Resource\Asset;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo implode(', ', Asset::getTypeList()) . PHP_EOL;
var_dump(count(Asset::getTypeList()));
```

Код выведет:

```text
js, css, layout, lang
int(4)
```

## Смотрите также

- [Asset::detectType](detect-type.md)
- [Package::getOrderedTypeList](../package/get-ordered-type-list.md)
