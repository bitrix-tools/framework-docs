---
title: Получить ключ текущего объекта Collection::key
description: Метод Collection::key возвращает ключ элемента для текущего объекта обхода коллекции.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Collection::key` возвращает ключ текущего объекта обхода коллекции. Метод входит в интерфейс `Iterator`. В `foreach ($collection as $key => $object)` PHP вызывает метод сам.

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\Collection`:

```php
public function key()
```

## Возвращаемое значение

Метод возвращает ключ элемента — значение первичного ключа в JSON. Числовой ключ PHP приводит к `int`, строковый остается строкой в кавычках, например `"en"`. Формат ключей — в разделе [Ключи элементов](index.md#element-keys). Если обход закончен, метод возвращает `null`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `TypeError` | Обход не начат — код еще не вызвал [rewind](rewind.md) и [current](current.md) |

## Примеры

**Пример.** Код выводит ключи элементов коллекции языков:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$languages = LanguageTable::wakeUpCollection(['en', 'ru']);

foreach ($languages as $key => $language)
{
    echo $key . ' ';
}
```

Код выведет `"en" "ru" `.

## Смотрите также

- [Collection::current](current.md)
- [Collection::sysRemove](sys-remove.md)
