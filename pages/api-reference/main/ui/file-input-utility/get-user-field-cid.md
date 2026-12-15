---
title: Получить имя поля загрузки для пользовательского поля FileInputUtility::getUserFieldCid
description: Метод FileInputUtility::getUserFieldCid составляет имя поля загрузки controlId из описания пользовательского поля.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `FileInputUtility::getUserFieldCid` составляет имя поля загрузки из описания пользовательского поля типа «Файл». Передайте это имя в параметр `CONTROL_ID` компонента `bitrix:main.file.input` и в методы [checkFiles](check-files.md) и [checkDeletedFiles](check-deleted-files.md). Ядро проверяет пользовательские поля под тем же именем.

В имени метода есть `Cid`, но метод возвращает `controlId`, а не идентификатор одного вывода поля.

Сигнатура метода в классе `Bitrix\Main\UI\FileInputUtility`:

```php
public function getUserFieldCid(array $userField)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

#|
|| Параметр | Тип | Описание ||
|| userField\* | `array` | Задает описание пользовательского поля. Метод читает ключи:

- `ENTITY_ID` — объект, которому принадлежит поле, например `USER`,
- `ID` — идентификатор поля,
- `FIELD_NAME` — код поля, например `UF_DOCUMENTS`,
- `MULTIPLE` — признак множественного поля, `Y` или `N`.

||
|#

## Возвращаемое значение

Метод возвращает строку вида `{ENTITY_ID}-{ID}-{FIELD_NAME}`.

## Особенности

- Для множественного поля метод отбрасывает от `FIELD_NAME` часть в квадратных скобках в конце. Например, `UF_DOCUMENTS[]` превращается в `UF_DOCUMENTS`. Для одиночного поля `FIELD_NAME` не меняется.
- Метод не проверяет, есть ли в массиве нужные ключи. Если ключа нет, PHP выдаст предупреждение.
- Метод не обращается ни к сессии, ни к базе данных и не регистрирует поле.
- В имени нет идентификатора записи. Формы двух записей с одним полем получают одинаковый `controlId`, и проверка файлов их не различает. В своем коде проверяйте право пользователя менять запись.

## Примеры

**Пример.** Код составляет имя для множественного поля пользователя:

```php
<?php
use Bitrix\Main\UI\FileInputUtility;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo FileInputUtility::instance()->getUserFieldCid([
    'ENTITY_ID' => 'USER',
    'ID' => 12,
    'FIELD_NAME' => 'UF_DOCUMENTS[]',
    'MULTIPLE' => 'Y',
]);
```

Код выведет `USER-12-UF_DOCUMENTS`.

## Смотрите также

- [FileInputUtility::registerControl](register-control.md)
- [FileInputUtility::checkFiles](check-files.md)
