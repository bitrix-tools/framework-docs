---
title: Собрать пакет Builder::build
description: Метод Builder::build запускает сборку пакета и возвращает результат вывода — по умолчанию объект Result с содержимым.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Builder::build` собирает пакет и отдает его выводу. Вывод по умолчанию `Output\Base` возвращает [Result](../output/result/index.md) с содержимым пакета.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Builder`:

```php
public function build()
```

## Возвращаемое значение

Объект [Result](../output/result/index.md). Что в нем заполнено, зависит от вывода:

| Вывод | Что заполнено в результате |
| --- | --- |
| `Output\Base` — по умолчанию | Содержимое пакета, ID файла — `null` |
| [Output\File](../output/file/index.md) у [FileController](../file-controller/index.md) | Содержимое и ID сохраненного файла; при неудачной записи среди ошибок есть `Empty file ID.` |

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\Bitrix\Main\InvalidOperationException` | В пакете есть стили, верстка или языковые фразы, а расширение `ui.webpacker` не добавлено методом [addExtension](add-extension.md) |

## Особенности

- Метод не собирает код сам: он вызывает `output` у вывода, а тот — [stringify](stringify.md). Поэтому исключение сборки приходит из `stringify`.
- Признак минификации на результат не влияет: [useMinification](use-minification.md) только сохраняет значение.
- Каждый вызов собирает пакет заново: содержимое не кешируется.

## Примеры

**Пример.** Код собирает пакет из скрипта и стилей и выводит результат успешной сборки и сообщение об ошибке для стилей без расширения `ui.webpacker`:

```php
<?php
use Bitrix\Main\InvalidOperationException;
use Bitrix\Main\Web\WebPacker\Builder;
use Bitrix\Main\Web\WebPacker\Module;
use Bitrix\Main\Web\WebPacker\Resource\Asset;
use Bitrix\Main\Web\WebPacker\Resource\JsAsset;
use Bitrix\Main\Web\WebPacker\Resource\Package;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$jsPackage = (new Package())->addAsset((new JsAsset())->setContent("console.log('demo');"));
$result = (new Builder())->addModule(new Module('demo.module', $jsPackage))->build();

var_dump($result->getId());
var_dump($result->isSuccess());

$cssPackage = (new Package())
    ->addAsset(Asset::create('/bitrix/js/main/colorpicker/css/colorpicker.css'));

try
{
    (new Builder())->addModule(new Module('demo.style', $cssPackage))->build();
}
catch (InvalidOperationException $e)
{
    echo $e->getMessage() . PHP_EOL;
}
```

Код выведет:

```text
NULL
bool(true)
Resource of type `css` not allowed without core extension.
```

## Смотрите также

- [Builder::stringify](stringify.md)
- [Builder::getOutput](get-output.md)
- [Result — результат сборки WebPacker](../output/result/index.md)
