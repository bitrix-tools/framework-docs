---
title: Получить ID файла File::getId
description: Метод Output\File::getId возвращает идентификатор сохраненного файла сборки или null, если файл еще не сохранялся.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `File::getId` возвращает ID файла, с которым работает вывод.

Сигнатура метода в классе `Bitrix\Main\Web\WebPacker\Output\File`:

```php
public function getId(): ?int
```

## Возвращаемое значение

| Значение | Когда |
| --- | --- |
| `null` | Файл еще не сохранялся и ID не задан |
| Число больше нуля | Файл сохранен или ID задан методом [setId](set-id.md) |
| `0` | Файл не удалось сохранить |

## Особенности

- Метод не читает `b_file` и не проверяет, что файл с таким ID существует.
- После сохранения сборки свойство объекта заполняется ID нового файла. Прежний ID при этом уже удален.

## Примеры

**Пример.** Код выводит ID у нового объекта и после `setId`:

```php
<?php
use Bitrix\Main\Web\WebPacker\Output\File;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = new File();

var_dump($file->getId());

$file->setId(42);

echo $file->getId(), PHP_EOL;
```

Код выведет:

```text
NULL
42
```

## Смотрите также

- [Задать ID файла File::setId](set-id.md)
- [Получить адрес файла File::getUri](get-uri.md)
