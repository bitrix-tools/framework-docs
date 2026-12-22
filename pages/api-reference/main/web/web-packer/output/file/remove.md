---
title: Удалить файл File::remove
description: Метод Output\File::remove удаляет файл сборки по ID объекта; без ID метод ничего не делает.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `File::remove` удаляет файл, с которым работает объект вывода.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Output\File`:

```php
public function remove()
```

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Без ID метод сразу выходит: удалять нечего.
- С ID метод вызывает [removeById](remove-by-id.md), а тот — `CFile::Delete`.
- ID после удаления не обнуляется: [getUri](get-uri.md) вернет пустую строку, потому что записи в `b_file` уже нет, а повторный вызов `remove` снова обратится к удалению.
- Чтобы удалить временную сборку даже при ошибке, вызывайте метод в блоке `finally`.

## Примеры

**Пример.** Код собирает файл, удаляет его и смотрит адрес до и после удаления:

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

$file = (new File())->setModuleId('main')->setName('demo_remove.js');

try
{
    $result = $file->output($builder);

    echo 'Адрес до удаления был: ', $file->getUri() !== '' ? 'да' : 'нет', PHP_EOL;

    $file->remove();

    echo 'Адрес после удаления: ', var_export($file->getUri(), true), PHP_EOL;
    var_dump($result->getId() > 0);
}
finally
{
    $file->remove();
}
```

Код выведет:

```text
Адрес до удаления был: да
Адрес после удаления: ''
bool(true)
```

## Смотрите также

- [Удалить файл по ID File::removeById](remove-by-id.md)
- [Получить адрес файла File::getUri](get-uri.md)
