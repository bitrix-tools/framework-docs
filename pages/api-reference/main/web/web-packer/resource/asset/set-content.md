---
title: Задать содержимое ресурса Asset::setContent
description: Метод Asset::setContent записывает содержимое ресурса как есть и возвращает текущий объект.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Asset::setContent` задает содержимое ресурса. Так в пакет попадает код без файла: например, скрипт, который собрали в коде.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Resource\Asset`:

```php
public function setContent($content)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| content\* | `string`<br>`array` | Содержимое ресурса. Для языкового файла — массив фраз |

## Возвращаемое значение

Текущий объект ресурса — для цепочки вызовов.

## Особенности

- Значение сохраняется как есть: к строке не приводится, файл не читается и не создается.
- Пустая строка считается незаданным содержимым: [getContent](get-content.md) попробует прочитать файл, а без пути вернет `null`.
- Заданное содержимое перекрывает файл: пока оно не пустое, файл по пути не читается.
- Путь при этом не сбрасывается: [getName](get-name.md) продолжает возвращать имя файла.

## Примеры

**Пример.** Код задает содержимое, читает его и проверяет, что пустое значение содержимым не считается:

```php
<?php
use Bitrix\Main\Web\WebPacker\Resource\JsAsset;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$asset = (new JsAsset())->setContent("console.log('demo');");
echo $asset->getContent() . PHP_EOL;

$asset->setContent('');
var_dump($asset->getContent());
```

Код выведет:

```text
console.log('demo');
NULL
```

## Смотрите также

- [Asset::getContent](get-content.md)
- [Asset::setPath](set-path.md)
