---
title: Проверить регистрацию CID FileInputUtility::isCidRegistered
description: Метод FileInputUtility::isCidRegistered проверяет, зарегистрирован ли идентификатор CID поля загрузки в текущей сессии.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `FileInputUtility::isCidRegistered` проверяет, зарегистрирован ли `CID` в текущей сессии. Вызывайте его в обработчике загрузки, прежде чем сохранить файл. Если нужно имя поля, используйте [getControlByCid](get-control-by-cid.md) — он выполняет ту же проверку.

Сигнатура метода в классе `Bitrix\Main\UI\FileInputUtility`:

```php
public function isCidRegistered($CID)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| CID\* | `string` | Задает идентификатор поля, который вернул метод [registerControl](register-control.md) |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает:

- `true`, если [getControlByCid](get-control-by-cid.md) нашел поле,
- `false`, если такого `CID` в сессии нет или его регистрация устарела.

## Особенности

- Если регистрация устарела, метод удаляет ее из сессии вместе со списком файлов.
- Если в сессии еще не зарегистрировано ни одно поле, метод возвращает `false`, а PHP выдает предупреждение `foreach() argument must be of type array|object, null given`.
- Метод [registerFile](register-file.md) не регистрирует `CID`. Если вызвать только его, метод `isCidRegistered` вернет `false`.

## Примеры

**Пример.** Код проверяет зарегистрированный `CID` и неизвестный:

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
    var_dump($utility->isCidRegistered($cid));
    var_dump($utility->isCidRegistered(md5('unknown')));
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
bool(true)
bool(false)
```

В блоке `finally` код удаляет список файлов примера и возвращает прежний список полей сессии.

## Смотрите также

- [FileInputUtility::getControlByCid](get-control-by-cid.md)
- [FileInputUtility::checkFile](check-file.md)
