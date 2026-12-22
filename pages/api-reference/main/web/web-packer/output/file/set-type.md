---
title: Задать тип содержимого File::setType
description: Метод Output\File::setType задает MIME-тип файла сборки; без него тип определяется по расширению имени.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `File::setType` задает тип содержимого файла, который записывается в поле `CONTENT_TYPE` записи `b_file`.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Output\File`:

```php
public function setType($type)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| type\* | `string` | MIME-тип, например `application/javascript` |

## Возвращаемое значение

Текущий объект. Это позволяет собрать вызовы цепочкой.

## Особенности

- Заданный тип главнее расширения имени: файл с именем `demo_type.txt` и типом `application/javascript` получает этот тип.
- Тип не задан — его определяют по расширению имени через список типов `MimeType::getMimeTypeList`. Неизвестное расширение дает `text/plain`.
- Тип используется, когда файл отдает само ядро через `CFile::ViewByUser`. По прямой ссылке из [getUri](get-uri.md) тип назначает веб-сервер, обычно по расширению. Поэтому для собранного JS задавайте имя с расширением `.js`.

## Примеры

**Пример.** Код сохраняет два файла с одинаковым именем и выводит их типы:

```php
<?php
use Bitrix\Main\Web\WebPacker\Builder;
use Bitrix\Main\Web\WebPacker\Module;
use Bitrix\Main\Web\WebPacker\Output\File;
use Bitrix\Main\Web\WebPacker\Resource\JsAsset;
use Bitrix\Main\Web\WebPacker\Resource\Package;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$builder = (new Builder())->addModule(
    new Module(
        'demo.module',
        (new Package())->addAsset((new JsAsset())->setContent("console.log('demo');"))
    )
);

$byType = (new File())
    ->setModuleId('main')
    ->setName('demo_type.txt')
    ->setType('application/javascript');

$byName = (new File())
    ->setModuleId('main')
    ->setName('demo_type.txt');

try
{
    echo 'Тип из setType: ',
        \CFile::GetFileArray($byType->output($builder)->getId())['CONTENT_TYPE'],
        PHP_EOL;
    echo 'Тип по расширению: ',
        \CFile::GetFileArray($byName->output($builder)->getId())['CONTENT_TYPE'],
        PHP_EOL;
}
finally
{
    $byType->remove();
    $byName->remove();
}
```

Код выведет:

```text
Тип из setType: application/javascript
Тип по расширению: text/plain
```

## Смотрите также

- [Задать имя файла File::setName](set-name.md)
- [MimeType — MIME-типы файлов](../../../mime-type/index.md)
