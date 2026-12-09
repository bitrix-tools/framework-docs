---
title: Получить один нумератор типа Numerator::getOneByType
description: Статический метод Numerator::getOneByType возвращает поля одного нумератора заданного типа.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Numerator::getOneByType` возвращает поля одного нумератора заданного типа. Метод подходит, когда у типа один нумератор. Если нумераторов типа несколько, выберите нужный из результата [getListByType](get-list-by-type.md) с сортировкой. Порядок выборки в этом методе не задан.

Сигнатура метода в классе `Bitrix\Main\Numerator\Numerator`:

```php
public static function getOneByType($type = null)
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| type | `string` | Задает тип нумератора. По умолчанию — `null`, метод ищет тип `DEFAULT` |

## Возвращаемое значение

Метод возвращает массив полей нумератора в формате [getListByType](get-list-by-type.md) или `null`, если нумераторов этого типа нет. Идентификатор находится в ключе `id`.

## Примеры

**Пример.** Код находит нумератор типа `VENDOR_MODULE_DOC`, загружает его и выдает номер. Нумератор создан в примере на странице [Numerator](index.md):

```php
<?php
use Bitrix\Main\Numerator\Numerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$fields = Numerator::getOneByType('VENDOR_MODULE_DOC');
if ($fields !== null)
{
    $numerator = Numerator::load($fields['id']);
    if ($numerator !== null)
    {
        echo $numerator->getNext();
    }
}
```

Для нового нумератора код выведет `DOC-00001`.

## Смотрите также

- [Numerator::getListByType](get-list-by-type.md)
- [Numerator::load](load.md)
