---
title: Убрать объект по ключу элемента Collection::sysRemove
description: Служебный метод Collection::sysRemove убирает объект из коллекции по ключу элемента и ставит отметку об удалении.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Collection::sysRemove` убирает объект из коллекции по ключу элемента — первичному ключу в JSON. Методы [remove](remove.md) и [removeByPrimary](remove-by-primary.md) вызывают его, когда вычислят ключ. Коду приложения нужны эти два метода.

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\Collection`:

```php
public function sysRemove($srPrimary)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| srPrimary\* | `string` | Задает ключ элемента, например `1` или `"en"` в кавычках. Формат ключей — в разделе [Ключи элементов](index.md#element-keys) |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Если объекта с таким ключом нет, метод создает объект из ключа без запроса к базе данных и отмечает его как удаленный.
- Если у объекта есть отметка «добавлен» от метода [add](add.md), метод убирает его без отметки «удален». Отметку «добавлен» снимает только `save` объекта-владельца, [save](save.md) коллекции ее не снимает.

## Примеры

**Пример.** Код убирает язык по ключу элемента, который возвращает `foreach`. Запросов к базе данных нет:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$languages = LanguageTable::wakeUpCollection(['en', 'ru']);

foreach ($languages as $key => $language)
{
    if ($language->getLid() === 'en')
    {
        $languages->sysRemove($key);
    }
}

echo implode(',', $languages->getLidList());
```

Код выведет `ru`.

## Смотрите также

- [Collection::remove](remove.md)
- [Collection::removeByPrimary](remove-by-primary.md)
