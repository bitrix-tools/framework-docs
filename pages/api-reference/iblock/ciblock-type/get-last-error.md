---
title: Получить текст последней ошибки CIBlockType::getLastError
description: 'Метод CIBlockType::getLastError возвращает текст последней ошибки Add или Update этого объекта. Разделитель сообщений, очистка текста и случаи, когда ошибка не заполняется.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Метод `CIBlockType::getLastError` возвращает текст последней ошибки, которую записал метод [Add](add.md) или [Update](update.md) этого объекта. Метод читают у того же объекта класса, который выполнял запись.

Сигнатура метода в классе `CIBlockType`:

```php
public function getLastError(): string
```

## Возвращаемое значение

Метод возвращает строку. Если ошибки не было, строка пустая.

## Особенности

- Строка хранится в свойстве объекта `LAST_ERROR`. Каждый вызов `Add` или `Update` начинает проверку с очистки этого свойства.

- Несколько сообщений разделены тегом `<br>`. Перед выводом вне HTML уберите теги функцией `strip_tags`, иначе они попадут в текст.

- Для нового типа проверка полей сначала проверяет идентификатор, затем названия. Сообщения обоих шагов попадают в одну строку, но не всегда: если идентификатор занят, проверка сразу останавливается и названия не проверяет.

- Свойство заполняют только методы [Add](add.md) и [Update](update.md). Метод [Delete](delete.md) его не меняет.

## Примеры

Пример передает в [Add](add.md) недопустимый идентификатор типа, выводит текст ошибки, затем создает тип и показывает, что после успешной записи строка ошибки пустая.

```php
<?php
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$type = new CIBlockType();

$result = $type->Add([
    'ID' => 'demo-bad',
    'LANG' => ['ru' => ['NAME' => 'Одежда']],
]);

echo var_export($result, true), PHP_EOL;
echo strip_tags($type->getLastError()), PHP_EOL;

$created = $type->Add(['ID' => 'demo_error', 'LANG' => ['ru' => ['NAME' => 'Одежда']]]);

if ($created !== false)
{
    echo 'После успешного Add: ', var_export($type->getLastError(), true), PHP_EOL;

    CIBlockType::Delete($created);
}
```

Например:

```text
false
ID типа информационного блока может содержать только буквы латинского алфавита, цифры и знак подчеркивания.
После успешного Add: ''
```

## Смотрите также

- [Добавить тип](add.md)
- [Изменить тип](update.md)
