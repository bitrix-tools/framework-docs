---
title: Получить путь к файлу File::getPath
description: Метод File::getPath возвращает путь к файлу на диске, который отдаст ответ.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `File::getPath` возвращает путь к файлу на диске, который отдаст ответ. Путь передают в конструктор или в метод [setPath](set-path.md).

Сигнатура метода в классе `Bitrix\Main\Engine\Response\File`:

```php
public function getPath()
```

## Возвращаемое значение

Метод возвращает путь без изменений — так, как его передали. Метод не проверяет, есть ли файл.

У наследника [BFile](../b-file/index.md) метод возвращает `null`. Класс `BFile` отдает файл из массива описания, а не по пути.

## Примеры

**Пример.** Код создает ответ и выводит путь к файлу относительно корня сайта:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\Engine\Response\File;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$root = Application::getDocumentRoot();
$response = new File($root . '/upload/export/units.csv');

echo substr($response->getPath(), strlen($root));
```

Код выведет `/upload/export/units.csv`.

## Смотрите также

- [File::setPath](set-path.md)
- [File::getName](get-name.md)
