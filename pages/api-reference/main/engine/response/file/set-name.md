---
title: Задать имя файла для скачивания File::setName
description: Метод File::setName задает имя, под которым браузер сохранит файл. Имя попадает в заголовок Content-Disposition.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `File::setName` задает имя, под которым браузер сохранит файл. Конструктор вызывает этот метод для имени из второго аргумента или для имени файла из пути.

Сигнатура метода в классе `Bitrix\Main\Engine\Response\File`:

```php
public function setName($name)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Задает имя файла для скачивания, например `units.csv` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает текущий объект ответа.

## Особенности

- Метод сохраняет имя без проверки. Метод `send` удаляет переводы строк из имени.
- Метод `send` записывает имя в заголовок `Content-Disposition` дважды. В параметр `filename` попадает имя в латинице, в параметр `filename*` — имя в UTF-8. Например, для имени `units list.csv` заголовок содержит `filename="units-list.csv"; filename*=utf-8''units%20list.csv`.
- `setName` не меняет путь к файлу.

## Примеры

**Пример.** Код задает имя с кириллицей и выводит его:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\Engine\Response\File;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$response = new File(Application::getDocumentRoot() . '/upload/export/units.csv');
$response->setName('Единицы измерения.csv');

echo $response->getName();
```

Код выведет `Единицы измерения.csv`.

## Смотрите также

- [File::getName](get-name.md)
- [File::setContentType](set-content-type.md)
