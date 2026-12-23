---
title: Принять файлы из запроса Uploader::checkPost
description: Метод Uploader::checkPost разбирает запрос браузера и принимает, отдает или удаляет файл. Без данных загрузки возвращает false.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Uploader::checkPost` разбирает запрос браузера и выполняет операцию из него: принимает файлы, отдает загруженный файл или удаляет его. Вызывайте метод на странице, куда поле отправляет файлы.

Сигнатура метода в классе `Bitrix\Main\UI\Uploader\Uploader`:

```php
public function checkPost($checkPost = true)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| checkPost | `bool` | Откуда читать данные загрузки. Значение `true` — из POST-запроса, `false` — из GET-запроса, например для просмотра файла. По умолчанию — `true` |

## Возвращаемое значение

Метод возвращает `false`, если в запросе нет данных загрузки. На запрос удаления метод возвращает `true`, даже если такого файла нет.

На запрос просмотра метод отдает файл и завершает скрипт. Если файл не найден, метод возвращает `true`.

При загрузке метод отправляет браузеру ответ в формате JSON и завершает выполнение скрипта. Код после вызова не выполнится.

## Особенности

- При загрузке и удалении метод проверяет идентификатор сессии. Передавайте в запросе параметр `sessid`.
- Исключения `\Exception` метод не выбрасывает наружу. Он отправляет JSON с ключами `status` со значением `error` и `error` с текстом ошибки, затем завершает скрипт.
- Метод не проверяет права пользователя. Проверьте их до вызова.
- Временный файл удаляется позже автоматически. Чтобы удалить его сразу после сохранения, вызовите в обработчике [deleteFile](delete-file.md).

## Примеры

**Пример.** Страница проверяет, что пользователь авторизован, принимает файлы и сохраняет их обработчиком события `onFileIsUploaded`:

```php
<?php
use Bitrix\Main\UI\Uploader\Uploader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

global $USER;

if (!$USER->IsAuthorized())
{
    http_response_code(403);
    die('Нет доступа');
}

class DemoUploadHandler
{
    public function saveFile($hash, &$file, &$log, &$cidLog, &$error)
    {
        $fileId = (int)CFile::SaveFile($file['files']['default'], 'main');
        if ($fileId <= 0)
        {
            $error = 'Файл не сохранен';

            return false;
        }

        $file['file_id'] = $fileId;

        return true;
    }
}

$uploader = new Uploader([
    'controlId' => 'documentScan',
    'allowUpload' => 'I',
    'events' => [
        'onFileIsUploaded' => [new DemoUploadHandler(), 'saveFile'],
    ],
]);

if (!$uploader->checkPost())
{
    echo 'В запросе нет данных загрузки';
}
```

Если авторизованный пользователь откроет страницу в браузере, код выведет `В запросе нет данных загрузки`. На запрос от поля загрузки страница вернет JSON. Идентификатор сохраненного файла придет в нем с ключом `file_id`. Неавторизованный пользователь получит ответ `Нет доступа` с кодом 403.

## Смотрите также

- [Uploader::setHandler](set-handler.md)
- [Uploader::deleteFile](delete-file.md)
- [Загрузка файлов Uploader](../../../../../ui/uploader.md)
