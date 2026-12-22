---
title: Задать имя файла File::setName
description: Метод Output\File::setName задает имя файла для сборки; без имени сохранение файла невозможно.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `File::setName` задает имя файла с расширением: по нему ядро определяет тип содержимого, если тип не задан явно.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Output\File`:

```php
public function setName($name)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Имя файла с расширением, например `demo_loader.js` |

## Возвращаемое значение

Текущий объект. Это позволяет собрать вызовы цепочкой.

## Особенности

- Без имени сохранение файла бросает `SystemException` с текстом `File name is empty.`.
- Расширение имени задает тип содержимого, когда [setType](set-type.md) не задан. Неизвестное расширение дает тип `text/plain`.
- Имя используется как подсказка: если на портале выключено сохранение исходных имен, ядро записывает файл под собственным именем.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `SystemException` | Имя не задано и вызван метод сохранения файла |

## Примеры

**Пример.** Код сохраняет файл без имени, получает ошибку и задает имя:

```php
<?php
use Bitrix\Main\Web\WebPacker\Builder;
use Bitrix\Main\Web\WebPacker\Output\File;
use Bitrix\Main\SystemException;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = (new File())->setModuleId('main');

try
{
    $file->output(new Builder());
}
catch (SystemException $exception)
{
    echo $exception->getMessage(), PHP_EOL;
}

echo 'Имя задано: ', $file->setName('demo_name.js') instanceof File ? 'да' : 'нет', PHP_EOL;
```

Код выведет:

```text
File name is empty.
Имя задано: да
```

## Смотрите также

- [Задать тип содержимого File::setType](set-type.md)
- [Задать модуль файла File::setModuleId](set-module-id.md)
