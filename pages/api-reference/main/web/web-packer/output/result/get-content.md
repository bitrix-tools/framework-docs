---
title: Получить содержимое сборки Result::getContent
description: Метод Result::getContent возвращает строку собранного пакета или null, если сборка содержимое не заполняла.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Result::getContent` возвращает содержимое сборки — строку, которую собрал `Builder::stringify`.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Output\Result`:

```php
public function getContent()
```

## Возвращаемое значение

| Значение | Когда |
| --- | --- |
| `string` | Сборка заполнила содержимое: вывод по умолчанию `Output\Base` и вывод [Output\File](../file/index.md) у [FileController](../../file-controller/index.md) |
| `null` | Содержимое не задавали, например у нового объекта |

## Особенности

- Для вывода по умолчанию содержимое совпадает с результатом `stringify` того же сборщика.
- Код пакета обернут в замыкание `;(function () { … })();`, а содержимое каждого модуля — в такое же замыкание внутри: первую строку собранного кода занимает внешняя обертка, вторую — обертка первого модуля.
- Метод возвращает строку целиком. Собранный JS модулей ядра занимает сотни килобайт, поэтому в примерах его проверяют выборкой или поиском подстроки.

## Примеры

**Пример.** Код выводит две первые строки собранного пакета и проверяет, что код модуля попал в содержимое:

```php
<?php
use Bitrix\Main\Web\WebPacker\Builder;
use Bitrix\Main\Web\WebPacker\Module;
use Bitrix\Main\Web\WebPacker\Output\Result;
use Bitrix\Main\Web\WebPacker\Resource\JsAsset;
use Bitrix\Main\Web\WebPacker\Resource\Package;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$package = (new Package())->addAsset((new JsAsset())->setContent("console.log('demo');"));

$content = (new Builder())
    ->addModule(new Module('demo.module', $package))
    ->build()
    ->getContent();

$lines = explode("\n", $content);
echo $lines[0] . PHP_EOL;
echo $lines[1] . PHP_EOL;

var_dump(str_contains($content, "console.log('demo');"));
var_dump((new Result())->getContent());
```

Код выведет:

```text
;(function () {
;(function () {
bool(true)
NULL
```

## Смотрите также

- [Result::setContent](set-content.md)
- [Result::getId](get-id.md)
- [Builder::stringify](../../builder/stringify.md)
