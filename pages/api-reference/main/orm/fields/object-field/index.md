---
title: ObjectField — поле ORM с PHP-объектом
description: Класс Bitrix\Main\ORM\Fields\ObjectField хранит в колонке PHP-объект и превращает его в строку при сохранении и обратно при выборке.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\ORM\Fields`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Поле `ObjectField` хранит в колонке PHP-объект: при сохранении объект превращается в строку, при выборке строка снова становится объектом. Поле берут, когда значение — готовый объект (`DateTime`, `ArrayObject`, собственный класс), а не скаляр.

Классы допустимых объектов задает метод `configureObjectClass`, превращение в строку и обратно — методы `configureSerializeCallback` и `configureUnserializeCallback`. Без этих функций поле не работает: конструктор подставляет `encode` и `decode`, а они вызывают незаданную функцию.

От [ArrayField](../array-field/index.md) поле отличается тем, что работает с объектами, а не с массивами, и способ превращения значения в строку задает разработчик. Скалярные поля хранят значение как есть, `ObjectField` его кодирует.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [getObjectClasses](get-object-classes.md) | Возвращает классы допустимых объектов | |
| [configureObjectClass](configure-object-class.md) | Добавляет класс допустимого объекта | |
| [configureSerializeCallback](configure-serialize-callback.md) | Задает функцию превращения объекта в строку | |
| [configureUnserializeCallback](configure-unserialize-callback.md) | Задает функцию восстановления объекта из строки | |
| [encode](encode.md) | Превращает объект в строку для сохранения | |
| [decode](decode.md) | Восстанавливает объект из строки при выборке | |
| [cast](cast.md) | Проверяет тип значения | |
| [convertValueFromDb](convert-value-from-db.md) | Преобразует значение из базы данных | |
| [convertValueToDb](convert-value-to-db.md) | Возвращает значение в виде фрагмента SQL | |

## Наследование

Класс наследует [ScalarField](../scalar-field/index.md).

### Реализация методов базового класса

#|
|| Метод | Особенность реализации ||
|| `__construct($name, $parameters = [])` | Добавляет модификаторы сохранения и выборки: `encode` при сохранении, `decode` при выборке ||
|| `getGetterTypeHint()` | Возвращает `mixed`, а если заданы классы объектов — их список через `|`, с `null` у nullable-поля ||
|| `getSetterTypeHint()` | Возвращает то же, что `getGetterTypeHint()` ||
|#

## Примеры

**Пример.** Код задает поле даты, сохраняет объект в виде строки и восстанавливает объект обратно:

```php
<?php
use Bitrix\Main\ORM\Fields\ObjectField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field =
    (new ObjectField('DEMO_DATE'))
        ->configureObjectClass(DateTime::class)
        ->configureSerializeCallback(fn($value) => $value->format('c'))
        ->configureUnserializeCallback(fn($value) => new DateTime($value))
;

$stored = $field->encode(new DateTime('2026-01-02 03:04:05'));

echo $stored, "\n";
echo $field->decode($stored)->format('Y-m-d'), "\n";
```

Код выведет:

```text
2026-01-02T03:04:05+00:00
2026-01-02
```

## Смотрите также

- [ArrayField](../array-field/index.md)
- [ScalarField](../scalar-field/index.md)
- [IReadable](../i-readable/index.md)
