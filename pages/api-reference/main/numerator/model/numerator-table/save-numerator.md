---
title: Сохранить запись нумератора NumeratorTable::saveNumerator
description: Статический метод NumeratorTable::saveNumerator создает запись нумератора или изменяет существующую и заполняет даты и авторов изменения.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `NumeratorTable::saveNumerator` создает запись нумератора или изменяет существующую. Метод [Numerator::save](../../numerator/save.md) сохраняет им нумератор. Метод не проверяет шаблон и настройки генераторов, поэтому для своего кода используйте `Numerator::save` или [Numerator::update](../../numerator/update.md).

Сигнатура метода в классе `Bitrix\Main\Numerator\Model\NumeratorTable`:

```php
public static function saveNumerator($numeratorId, $numeratorFields)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| numeratorId\* | `int\|null` | Задает идентификатор нумератора для изменения. Пустое значение создает новую запись |
| numeratorFields\* | `array` | Задает поля нумератора. Ключи описаны ниже |

Ключи `numeratorFields`:

| Ключ | Тип | Описание |
| --- | --- | --- |
| NAME\* | `string` | Название нумератора |
| TEMPLATE\* | `string` | Шаблон номера |
| TYPE\* | `string` | Тип нумератора |
| SETTINGS\* | `array` | Настройки генераторов. Метод сохраняет их в формате JSON |
| CODE | `string\|null` | Символьный код нумератора. Если ключа нет, метод записывает `null`, и код существующего нумератора удаляется |

## Возвращаемое значение

- При создании — объект `Bitrix\Main\ORM\Data\AddResult`.
- При изменении — объект `Bitrix\Main\ORM\Data\UpdateResult`. Если нумератора с переданным идентификатором нет, результат содержит ошибку «Нумератор с таким ID не найден».

## Особенности

- Метод записывает в `UPDATED_AT` текущую дату, а в `UPDATED_BY` — идентификатор текущего пользователя или `0`, если пользователь не авторизован. При создании метод также заполняет `CREATED_AT` и `CREATED_BY`.
- Если после изменения в шаблоне нет `{NUMBER}`, метод удаляет счетчики нумератора.

## Примеры

**Пример.** Код меняет название нумератора с кодом `vendor_module_doc` и сохраняет остальные поля. Нумератор создан в примере на странице [Numerator](../../numerator/index.md):

```php
<?php
use Bitrix\Main\Numerator\Model\NumeratorTable;
use Bitrix\Main\Web\Json;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$row = NumeratorTable::getRow([
    'filter' => ['=CODE' => 'vendor_module_doc'],
]);
if ($row !== null)
{
    $result = NumeratorTable::saveNumerator($row['ID'], [
        'NAME' => 'Нумератор актов',
        'TEMPLATE' => $row['TEMPLATE'],
        'TYPE' => $row['TYPE'],
        'SETTINGS' => Json::decode($row['SETTINGS']),
        'CODE' => $row['CODE'],
    ]);

    echo $result->isSuccess() ? 'Сохранено' : implode(', ', $result->getErrorMessages());
}
```

## Смотрите также

- [Numerator::save](../../numerator/save.md)
- [Numerator::update](../../numerator/update.md)
