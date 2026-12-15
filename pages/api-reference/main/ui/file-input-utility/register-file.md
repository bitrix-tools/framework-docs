---
title: Привязать файл к полю FileInputUtility::registerFile
description: Метод FileInputUtility::registerFile добавляет идентификатор файла в список файлов поля загрузки в сессии.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `FileInputUtility::registerFile` добавляет идентификатор файла в список файлов `CID`. После этого файл проходит проверки [checkFile](check-file.md) и [checkFiles](check-files.md). Вызывайте метод, когда сохранили загруженный файл или выводите форму с файлами, которые уже есть в объекте.

Сигнатура метода в классе `Bitrix\Main\UI\FileInputUtility`:

```php
public function registerFile($CID, $fileId)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| CID\* | `string` | Задает идентификатор поля, который вернул метод [registerControl](register-control.md) |
| fileId\* | `int` | Задает идентификатор файла, например результат метода `CFile::SaveFile` |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Привязывайте только файлы, которые пользователь вправе скачать и удалить. Проверьте это право до привязки. Метод не проверяет, существует ли файл и есть ли у пользователя права на него.
- Передавайте идентификатор, который получил сервер, а не значение из запроса.
- Сначала зарегистрируйте `CID` методом [registerControl](register-control.md). Метод `registerFile` не проверяет регистрацию. Без нее `checkFile` вернет `true`, а `checkFiles` не найдет файл.
- Повторный вызов с тем же файлом добавляет в список вторую запись. Чтобы снять привязку, вызовите [unRegisterFile](un-register-file.md) столько же раз.

## Примеры

**Пример.** Код сохраняет файл и проверяет его до привязки к полю и после:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\UI\FileInputUtility;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$session = Application::getInstance()->getSession();
$controls = $session[FileInputUtility::SESSION_LIST] ?? null;

$utility = FileInputUtility::instance();
$cid = $utility->registerControl('', 'demo_api_documents');
$fileId = (int)\CFile::SaveFile([
    'name' => 'demo_api_scan.txt',
    'type' => 'text/plain',
    'content' => 'Unit passport',
    'MODULE_ID' => 'main',
], 'main');

try
{
    var_dump($utility->checkFile($cid, $fileId));

    $utility->registerFile($cid, $fileId);
    var_dump($utility->checkFile($cid, $fileId));
}
finally
{
    \CFile::Delete($fileId);
    $session->remove(FileInputUtility::SESSION_VAR_PREFIX . $cid);
    $session->remove(FileInputUtility::SESSION_LIST);
    if ($controls !== null)
    {
        $session->set(FileInputUtility::SESSION_LIST, $controls);
    }
}
```

Код выведет:

```text
bool(false)
bool(true)
```

В блоке `finally` код удаляет список файлов примера и возвращает прежний список полей сессии.

## Смотрите также

- [FileInputUtility::registerControl](register-control.md)
- [FileInputUtility::unRegisterFile](un-register-file.md)
