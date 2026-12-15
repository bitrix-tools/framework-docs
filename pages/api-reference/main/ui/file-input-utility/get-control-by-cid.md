---
title: Получить имя поля по CID FileInputUtility::getControlByCid
description: Метод FileInputUtility::getControlByCid возвращает имя поля загрузки controlId, для которого зарегистрирован идентификатор CID.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `FileInputUtility::getControlByCid` ищет `CID` среди полей текущей сессии и возвращает `controlId`. Вызывайте его в обработчике загрузки, чтобы проверить `CID` из запроса и узнать, к какому полю он относится.

Сигнатура метода в классе `Bitrix\Main\UI\FileInputUtility`:

```php
public function getControlByCid($CID)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| CID\* | `string` | Задает идентификатор поля, который вернул метод [registerControl](register-control.md) |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает `controlId` или `null`. Значение `null` означает одно из трех:

- в текущей сессии нет такого `CID`, например его создали в сессии другого пользователя,
- с момента регистрации прошло больше суток,
- после регистрации изменилось значение `bitrix_sessid()`.

## Особенности

- Если регистрация устарела, метод удаляет ее из сессии вместе со списком файлов этого `CID`.
- Если в сессии еще не зарегистрировано ни одно поле, метод возвращает `null`, а PHP выдает предупреждение `foreach() argument must be of type array|object, null given`.

## Примеры

**Пример.** Код получает имя поля, а потом сдвигает время регистрации больше чем на сутки назад и повторяет вызов:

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
    var_dump($utility->getControlByCid($cid));

    $oldTime = time() - FileInputUtility::SESSION_TTL - 1;
    $session[FileInputUtility::SESSION_LIST]['demo_api_documents'][$cid]['TS'] = $oldTime;

    var_dump($utility->checkFile($cid, 145));
    var_dump($utility->getControlByCid($cid));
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
string(18) "demo_api_documents"
bool(true)
NULL
bool(false)
```

Файл проходил проверку и после истечения срока, пока код не вызвал `getControlByCid`. В блоке `finally` код удаляет список файлов примера и возвращает прежний список полей сессии.

## Смотрите также

- [FileInputUtility::isCidRegistered](is-cid-registered.md)
- [FileInputUtility::registerControl](register-control.md)
