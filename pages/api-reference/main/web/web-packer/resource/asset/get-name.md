---
title: Получить имя файла ресурса Asset::getName
description: Метод Asset::getName возвращает имя файла из пути ресурса или null, если пути нет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Asset::getName` возвращает имя файла ресурса — последний сегмент пути.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Resource\Asset`:

```php
public function getName()
```

## Возвращаемое значение

| Значение | Когда |
| --- | --- |
| `string` | Путь задан: возвращается имя файла с расширением |
| `null` | Пути нет — ресурс создан с содержимым или адресом |

## Особенности

- Имя считается по пути, а не по адресу: [setUri](set-uri.md) на результат не влияет.
- Каталоги в результат не попадают, только последний сегмент.
- Метод не проверяет, что файл с таким именем есть на диске.

## Примеры

**Пример.** Код выводит имя файла у ресурса из файла и у ресурса с содержимым:

```php
<?php
use Bitrix\Main\Web\WebPacker\Resource\Asset;
use Bitrix\Main\Web\WebPacker\Resource\JsAsset;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo Asset::create('/bitrix/js/main/core/core.js')->getName() . PHP_EOL;
var_dump((new JsAsset())->setContent("console.log('demo');")->getName());
```

Код выведет:

```text
core.js
NULL
```

## Смотрите также

- [Asset::getPath](get-path.md)
- [Asset::getContent](get-content.md)
