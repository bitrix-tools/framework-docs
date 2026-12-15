---
title: Зарегистрировать поле загрузки FileInputUtility::registerControl
description: Метод FileInputUtility::registerControl регистрирует поле загрузки файлов в сессии и возвращает идентификатор CID.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `FileInputUtility::registerControl` регистрирует поле загрузки в сессии и возвращает его `CID`. К этому `CID` метод [registerFile](register-file.md) привязывает файлы. Разница между `CID` и `controlId` описана в разделе [Как устроен контроль](index.md#как-устроен-контроль).

Сигнатура метода в классе `Bitrix\Main\UI\FileInputUtility`:

```php
public function registerControl($CID, $controlId = "")
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| CID\* | `string` | Задает идентификатор одного вывода поля. Если передать пустое значение, метод создаст новый. Если передать только этот аргумент, метод использует его как `controlId` |
| controlId | `string` | Задает имя поля, общее для вывода и обработки формы. По умолчанию — пустая строка |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает `CID` — переданный или новый. Новый `CID` — хеш `md5` от случайной строки, 32 символа.

## Особенности

- Вызовы `registerControl('unit_documents')` и `registerControl('', 'unit_documents')` делают одно и то же — регистрируют поле `unit_documents` с новым `CID`.
- Повторный вызов с тем же `CID` и тем же `controlId` сохраняет список файлов и не продлевает срок регистрации.
- Используйте для каждого поля свой `CID`. Если передать тот же `CID` с другим `controlId`, метод очистит список файлов этого `CID`, но прежняя регистрация останется. Метод `getControlByCid` вернет первое имя, а новые файлы этого `CID` пройдут проверку `checkFiles` для обоих полей.
- При каждом вызове метод удаляет устаревшие регистрации этого же `controlId` вместе со списками файлов. Регистрация устаревает, если прошло больше суток или изменилось значение `bitrix_sessid()`.
- Проверяйте `CID` из запроса методом [isCidRegistered](is-cid-registered.md). Не передавайте его в `registerControl` — метод зарегистрирует любое значение.
- Метод не проверяет формат `CID`. Если поле обращается к `ajax.php` компонента `bitrix:main.file.input`, `CID` должен состоять из 32 символов `0-9` и `a-f`. Если передать пустое значение, метод сам создаст `CID` в таком формате.

## Примеры

**Пример.** Код регистрирует поле, привязывает файл с идентификатором `145` и регистрирует поле повторно с тем же `CID`:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\UI\FileInputUtility;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$session = Application::getInstance()->getSession();
$controls = $session[FileInputUtility::SESSION_LIST] ?? null;

$utility = FileInputUtility::instance();
$cid = $utility->registerControl('', 'demo_api_documents');

try
{
    echo strlen($cid) . PHP_EOL;

    $utility->registerFile($cid, 145);
    $sameCid = $utility->registerControl($cid, 'demo_api_documents');

    var_dump($sameCid === $cid);
    var_dump($utility->checkFile($cid, 145));
}
finally
{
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
32
bool(true)
bool(true)
```

В блоке `finally` код удаляет список файлов примера и возвращает прежний список полей сессии.

## Смотрите также

- [FileInputUtility::registerFile](register-file.md)
- [FileInputUtility::getControlByCid](get-control-by-cid.md)
- [FileInputUtility::getUserFieldCid](get-user-field-cid.md)
