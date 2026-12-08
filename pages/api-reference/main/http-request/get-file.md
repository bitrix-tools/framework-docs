---
title: Получить загруженный файл HttpRequest::getFile
description: Метод HttpRequest::getFile возвращает массив с данными загруженного файла по имени поля формы.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HttpRequest::getFile` возвращает данные файла, который пользователь загрузил через поле формы. Метод берет данные из массива `$_FILES`, который ядро передало в запрос.

Аналог в классическом API — элемент массива `$_FILES`.

Сигнатура метода в классе `Bitrix\Main\HttpRequest`:

```php
public function getFile($name)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Задает имя поля формы, через которое загрузили файл |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает массив в формате элемента `$_FILES` с ключами `name`, `full_path`, `type`, `tmp_name`, `error` и `size`. Метод не меняет структуру массива. Если поле задано с квадратными скобками, например `doc[]`, каждый ключ содержит массив значений по всем файлам.

Если поля нет в запросе, метод возвращает `null`.

## Примеры

**Пример.** Код проверяет, что файл из поля `doc` загружен без ошибок, и выводит его имя и размер:

```php
<?php
use Bitrix\Main\Context;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$request = Context::getCurrent()->getRequest();
$file = $request->getFile('doc');

if (is_array($file) && $file['error'] === UPLOAD_ERR_OK)
{
    echo htmlspecialcharsbx($file['name']) . ' ' . $file['size'];
}
else
{
    echo 'No file';
}
```

Если форму с файлом `units.csv` размером 120 байт в поле `doc` отправили методом POST, код выведет `units.csv 120`. При запуске из консоли код выведет `No file`.

Чтобы сохранить загруженный файл, передайте массив в метод `SaveFile` класса `CFile` из классического API.

**Пример.** Код создает запрос с данными файла и читает их:

```php
<?php
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$request = new HttpRequest(
    new Server(['REQUEST_METHOD' => 'POST']),
    [],
    [],
    [
        'doc' => [
            'name' => 'units.csv',
            'type' => 'text/csv',
            'tmp_name' => '/tmp/php1a2b3c',
            'error' => UPLOAD_ERR_OK,
            'size' => 120,
        ],
    ],
    []
);

$file = $request->getFile('doc');
echo $file['name'] . ' ' . $file['size'];
```

Код выведет `units.csv 120`.

## Смотрите также

- [HttpRequest::getFileList](get-file-list.md)
- [HttpRequest::getPost](get-post.md)
