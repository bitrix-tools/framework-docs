---
title: ITypeHintable — интерфейс поля с подсказками типов
description: Интерфейс Bitrix\Main\ORM\Fields\ITypeHintable задает методы, которые возвращают строку типа для геттера и сеттера поля ORM. Генератор аннотаций подставляет эти строки в аннотацию @method класса объекта сущности.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\ORM\Fields`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Обзор интерфейса

Интерфейс `ITypeHintable` объявляет два метода: [getGetterTypeHint](get-getter-type-hint.md) и [getSetterTypeHint](get-setter-type-hint.md). Методы возвращают строку с типом значения для геттера и сеттера поля ORM. Параметров у методов нет, тип возврата объявлен только в докблоках реализаций.

Строки типов нужны генератору аннотаций ORM. Метод `AnnotationTrait::annotateScalarField` получает типы у поля и подставляет их в аннотации `@method` геттера и сеттера в классе объекта сущности. Команда `orm:annotate` записывает готовые аннотации в файл. Как устроены аннотации и зачем они нужны, описано в статье [Аннотации классов](../../../../../orm/annotations.md).

## Методы интерфейса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [getGetterTypeHint](get-getter-type-hint.md) | Возвращает тип значения геттера поля | |
| [getSetterTypeHint](get-setter-type-hint.md) | Возвращает тип значения сеттера поля | |

## Реализации {#implementations}

Интерфейс реализуют абстрактные классы `ScalarField` и [`Relations\Relation`](../relations/relation/index.md). Наследники `ScalarField` переопределяют методы под тип своего значения.

| Класс | Особенность реализации |
| --- | --- |
| [ScalarField](../scalar-field/index.md) | Оба метода возвращают `\string`. Для nullable-колонки добавляется префикс `null|` |
| `Bitrix\Main\ORM\Fields\Relations\Relation` | Оба метода возвращают имя класса объекта связанной сущности |
| [ArrayField](../array-field/index.md) | Оба метода возвращают тип array, то есть PHP-массив |
| [DatetimeField](../datetime-field/index.md) | Оба метода возвращают `\Bitrix\Main\Type\DateTime` |
| `Bitrix\Main\ORM\Fields\IntegerField` | Оба метода возвращают `\int` |
| `Bitrix\Main\ORM\Fields\FloatField` | Оба метода возвращают `\float` |
| `Bitrix\Main\ORM\Fields\BooleanField` | Оба метода возвращают `\boolean` |
| `Bitrix\Main\ORM\Fields\DateField` | Оба метода возвращают `\Bitrix\Main\Type\Date` |
| [`Bitrix\Main\ORM\Fields\ObjectField`](../object-field/index.md) | Перечисляет классы объектов из настройки поля, а без них возвращает `mixed` |

## Примеры

**Пример.** Код проверяет, какие поля `UserTable` реализуют интерфейс, и выводит типы геттера и сеттера для поля `ID` и поля `LOGIN`:

```php
<?php
use Bitrix\Main\ORM\Fields\ITypeHintable;
use Bitrix\Main\UserTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$entity = UserTable::getEntity();

foreach (['ID', 'LOGIN'] as $name)
{
    $field = $entity->getField($name);

    if (!($field instanceof ITypeHintable))
    {
        continue;
    }

    echo $name . ': ' . $field->getGetterTypeHint() . ' / ' . $field->getSetterTypeHint() . "\n";
}
```

Код выведет:

```text
ID: \int / \int
LOGIN: \string / \string
```

## Смотрите также

- [ScalarField](../scalar-field/index.md)
- [ArrayField](../array-field/index.md)
- [Аннотации классов](../../../../../orm/annotations.md)
