---
title: Получить все загруженные файлы HttpRequest::getFileList
description: Метод HttpRequest::getFileList возвращает словарь ParameterDictionary с данными всех файлов, загруженных в запросе.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HttpRequest::getFileList` возвращает данные всех файлов, загруженных в запросе, в виде словаря. Ключ словаря — имя поля формы.

Аналог в классическом API — массив `$_FILES`.

Сигнатура метода в классе `Bitrix\Main\HttpRequest`:

```php
public function getFileList()
```

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\Type\ParameterDictionary`. Это тот же объект, из которого читает метод [getFile](get-file.md), а не копия. Значение каждого поля — массив в формате элемента `$_FILES`.

Основные методы словаря:

- `get($name)` — возвращает данные файла или `null`,
- `toArray()` — возвращает данные всех файлов массивом,
- `isEmpty()` — проверяет, что файлов нет.

Если записать значение через `[]` или `unset` либо вызвать `set($name, $value)` или `setValues`, словарь выбросит исключение `Bitrix\Main\NotSupportedException`. Методы `set` с массивом и `clear` словарь наследует от `Dictionary`, они меняют данные без исключения — не используйте их для данных запроса.

## Примеры

**Пример.** Код выводит имена полей, через которые в текущем запросе загрузили файлы:

```php
<?php
use Bitrix\Main\Context;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$files = Context::getCurrent()->getRequest()->getFileList();

echo $files->isEmpty() ? 'No files' : implode(', ', array_keys($files->toArray()));
```

Если форму с файлами в полях `doc` и `image` отправили методом POST, код выведет `doc, image`. При запуске из консоли код выведет `No files`.

**Пример.** Код создает запрос с двумя файлами и выводит их имена:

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
        'doc' => ['name' => 'units.csv', 'error' => UPLOAD_ERR_OK],
        'image' => ['name' => 'scale.png', 'error' => UPLOAD_ERR_OK],
    ],
    []
);

foreach ($request->getFileList() as $field => $file)
{
    echo $field . ': ' . $file['name'] . ' ';
}
```

Код выведет `doc: units.csv image: scale.png`.

## Смотрите также

- [HttpRequest::getFile](get-file.md)
- [HttpRequest::getPostList](get-post-list.md)
