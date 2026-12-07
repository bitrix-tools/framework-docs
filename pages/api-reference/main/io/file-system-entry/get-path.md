---
title: Получить путь FileSystemEntry::getPath
description: Метод getPath возвращает логический путь записи, приведенный к единому виду при создании объекта.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает логический путь, который конструктор привел к единому виду методом `Path::normalize`:

- повторные разделители схлопываются,
- завершающие разделители отбрасываются,
- на Windows обратные слэши заменяются на `/`, а завершающие точки, пробелы и `+` отбрасываются,
- сегменты `.` и `..` разворачиваются. Один `..` в начале абсолютного пути исключения не вызывает, `/../demo` превращается в `/demo`.

Сигнатура метода в классе `Bitrix\Main\IO\FileSystemEntry`:

```php
public function getPath()
```

## Возвращаемое значение

Возвращает `string` — нормализованный логический путь. После вызова [rename](rename.md) с пустой строкой для несуществующей записи метод возвращает `null`.

## Примеры

**Пример.** Код создает объект по пути с повторными разделителями и выводит нормализованный путь:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\IO\File;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = new File(Application::getDocumentRoot() . '//upload///demo-units.txt');
echo $file->getPath(); // <корень сайта>/upload/demo-units.txt
```

Результат — `<корень сайта>/upload/demo-units.txt`.

## Смотрите также

- [FileSystemEntry::getPhysicalPath](get-physical-path.md)
- [FileSystemEntry::getName](get-name.md)
