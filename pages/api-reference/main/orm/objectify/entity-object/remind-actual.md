---
title: Получить прочитанное значение поля EntityObject::remindActual
description: Метод EntityObject::remindActual возвращает значение поля объекта ORM, прочитанное из базы данных, без учета несохраненных изменений.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntityObject::remindActual` возвращает значение поля, прочитанное из базы данных. Метод не учитывает несохраненное изменение поля. Это универсальная форма именованных методов вида `remindActualName`.

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\EntityObject`:

```php
final public function remindActual($fieldName)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| fieldName\* | `string` | Задает имя поля ORM-класса. Регистр не важен |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает значение поля, прочитанное из базы данных. Если поле не загружено, например у нового объекта, метод возвращает `null`.

После успешного [save](save.md) сохраненные значения становятся прочитанными, и метод возвращает их.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | Поля нет в ORM-классе |

## Особенности

Если свой класс объекта объявляет именованный метод, например `remindActualName`, метод `remindActual('NAME')` вызывает его.

## Примеры

**Пример.** Код меняет название языка в объекте без сохранения и сравнивает новое значение с прочитанным:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$language = LanguageTable::getByPrimary('en')->fetchObject();
$language->setName('Changed');

echo $language->get('NAME') . ' / ' . $language->remindActual('NAME');
```

Код выведет `Changed / English`. Код не сохраняет объект, поэтому запись языка не меняется.

## Смотрите также

- [EntityObject::get](get.md)
- [EntityObject::reset](reset.md)
- [EntityObject::isChanged](is-changed.md)
