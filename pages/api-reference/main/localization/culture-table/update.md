---
title: Изменить региональные настройки CultureTable::update
description: Метод CultureTable::update изменяет региональные настройки так же, как DataManager::update, и после успешного изменения очищает кеш списка сайтов, в котором хранятся форматы региональных настроек.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `CultureTable::update` изменяет региональные настройки по идентификатору. Он переопределяет метод [DataManager::update](../../orm/data/data-manager/update.md) — вызывает родительский метод, а после успешного изменения очищает каталог управляемого кеша. В этом каталоге классический метод `CSite::GetList` хранит список сайтов вместе с форматами их региональных настроек. Без очистки список сайтов возвращал бы старые форматы до окончания срока кеша.

Сигнатура метода в классе `Bitrix\Main\Localization\CultureTable`:

```php
public static function update($primary, array $data)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| primary\* | `int` | Задает идентификатор региональных настроек — значение поля `ID` |
| data\* | `array` | Задает новые значения полей. Поля описаны в разделе [Поля](index.md#fields) |

Сигнатура PHP объявляет только тип `data`.

## Возвращаемое значение

Метод возвращает объект [UpdateResult](../../orm/data/update-result/index.md). Метод `isSuccess` этого объекта возвращает `false`, если поля не прошли проверку. Например, код передал пустое обязательное поле `NAME`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | Код передал неверный ключ, например с неизвестным полем |
| `Bitrix\Main\DB\SqlQueryException` | База данных отклонила запрос |

## Особенности

- Метод очищает кеш только при успешном изменении и только если константа `CACHED_b_lang` не равна `false`. По умолчанию константа задает время кеша — один час.
- Метод очищает кеш, даже если запись с таким идентификатором не нашлась. Родительский метод в этом случае тоже возвращает успешный результат.
- Класс не переопределяет метод `add` и не очищает кеш при добавлении. Новые региональные настройки появляются в списке сайтов, только когда их назначают сайту.

## Примеры

**Пример.** Код создает временные региональные настройки `demo_api_culture`, меняет в них формат даты и выводит новое значение. Затем код пробует записать пустое название. Блок `finally` удаляет временные региональные настройки:

```php
<?php
use Bitrix\Main\Localization\CultureTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$id = CultureTable::add([
    'CODE' => 'demo_api_culture',
    'NAME' => 'demo_api_culture',
])->getId();

try
{
    $result = CultureTable::update($id, ['FORMAT_DATE' => 'YYYY-MM-DD']);
    echo var_export($result->isSuccess(), true) . ' ' . CultureTable::getRowById($id)['FORMAT_DATE'] . "\n";

    $result = CultureTable::update($id, ['NAME' => '']);
    echo var_export($result->isSuccess(), true) . "\n";
}
finally
{
    CultureTable::delete($id);
}
```

Код выведет:

```text
true YYYY-MM-DD
false
```

Второй вызов вернул `false`, потому что поле `NAME` обязательное.

## Смотрите также

- [CultureTable::delete](delete.md)
- [DataManager::update](../../orm/data/data-manager/update.md)
- [Culture](../../context/culture/index.md)
