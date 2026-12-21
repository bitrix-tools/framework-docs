---
title: Получить имя файла для скачивания File::getName
description: Метод File::getName возвращает имя, под которым браузер сохранит файл. По умолчанию это имя файла из пути.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `File::getName` возвращает имя, под которым браузер сохранит файл. Это имя попадает в заголовок `Content-Disposition`.

Сигнатура метода в классе `Bitrix\Main\Engine\Response\File`:

```php
public function getName()
```

## Возвращаемое значение

Метод возвращает имя, которое передали в конструктор или в метод [setName](set-name.md). Если имя в конструктор не передали, метод возвращает имя файла из пути.

У наследника [BFile](../b-file/index.md) имя по умолчанию — исходное имя файла из ключа `ORIGINAL_NAME`.

## Примеры

**Пример.** Код создает два ответа — без имени и с именем:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\Engine\Response\File;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$path = Application::getDocumentRoot() . '/upload/export/demo_api_units.csv';

echo (new File($path))->getName() . PHP_EOL;
echo (new File($path, 'units.csv'))->getName();
```

Код выведет:

```text
demo_api_units.csv
units.csv
```

## Смотрите также

- [File::setName](set-name.md)
- [File::getPath](get-path.md)
