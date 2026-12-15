---
title: Отобрать файлы поля FileInputUtility::checkFiles
description: Метод FileInputUtility::checkFiles оставляет в массиве только идентификаторы файлов, которые сервер привязал к полю загрузки в этой сессии.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `FileInputUtility::checkFiles` оставляет в массиве только идентификаторы файлов, которые привязаны к полю `controlId` в текущей сессии. Вызывайте его при обработке формы, прежде чем сохранить идентификаторы из запроса.

Метод ищет файлы по всем `CID` этого поля, поэтому коду формы достаточно знать `controlId`.

Сигнатура метода в классе `Bitrix\Main\UI\FileInputUtility`:

```php
public function checkFiles($controlId, $arFiles)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| controlId\* | `string` | Задает имя поля, которое передали в метод [registerControl](register-control.md). Для компонента `bitrix:main.file.input` это значение параметра `CONTROL_ID` |
| arFiles\* | `array` | Задает идентификаторы файлов из запроса |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает массив идентификаторов, которые прошли проверку. Ключи — номера от нуля. Если ни один файл не привязан к полю или поле не зарегистрировано в сессии, массив пустой.

{% note warning "" %}

Передавайте в `arFiles` только массив. Если передать другое значение, метод вернет его без проверки. Если поле формы содержит один идентификатор, передайте его в массиве — `checkFiles($controlId, [$fileId])`.

Метод не проверяет ни идентификатор сессии в запросе, ни права. Перед вызовом проверьте идентификатор сессии функцией `check_bitrix_sessid` и право пользователя менять объект.

{% endnote %}

## Особенности

- Приводите идентификаторы файлов из запроса к целому числу до вызова, например через `array_map('intval', $ids)`. Метод сравнивает идентификаторы нестрого и возвращает их в исходном виде. Если не привести их к числу, в результат может попасть строка `'0145'` или значение `true`.
- Метод не проверяет срок регистрации. Файл проходит проверку, пока его список есть в сессии.
- Файл, который удалил метод [checkDeletedFiles](check-deleted-files.md), остается в списке поля и проходит проверку. Исключите его из списка, который сохраняете, например функцией `array_diff`.
- После сохранения формы файл остается привязанным к полю. Если проверить тот же идентификатор с тем же `controlId` повторно, он снова пройдет проверку. Если файл нельзя использовать в двух объектах, проверяйте это в своем коде.

## Примеры

**Пример.** К полю привязан файл с идентификатором `145`. Код приводит значения из запроса к целым числам и отбрасывает файл `146`:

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
    $utility->registerFile($cid, 145);

    $requestIds = ['145', '146'];
    $fileIds = $utility->checkFiles('demo_api_documents', array_map('intval', $requestIds));

    echo implode(', ', $fileIds);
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

Код выведет `145`. В блоке `finally` код удаляет список файлов примера и возвращает прежний список полей сессии.

## Смотрите также

- [FileInputUtility::checkFile](check-file.md)
- [FileInputUtility::checkDeletedFiles](check-deleted-files.md)
- [Загрузка файлов Uploader](../../../../ui/uploader.md#проверить-файл-перед-сохранением)
