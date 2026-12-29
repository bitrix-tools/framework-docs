---
title: Получить текст последней ошибки CIBlockSection::getLastError
description: 'Метод CIBlockSection::getLastError возвращает текст последней ошибки Add или Update этого объекта. Сообщения разделены тегом br, Delete текст ошибки не заполняет.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Метод `CIBlockSection::getLastError` возвращает текст последней ошибки, которую записал объект при вызове [Add](add.md) или [Update](update.md).

Сигнатура метода в классе `CIBlockSection`:

```php
public function getLastError(): string
```

## Возвращаемое значение

Метод возвращает строку. Если ошибок не было, возвращает пустую строку.

Несколько сообщений разделены тегом `<br>`. Текст не экранирован, поэтому перед выводом на страницу его обрабатывают функцией `htmlspecialcharsbx`.

## Особенности

- Текст ошибки принадлежит объекту. Вызовы разных объектов не смешивают сообщения, поэтому для чтения ошибки используйте тот же объект, у которого вызывали `Add` или `Update`.

- Метод [Delete](delete.md) текст ошибки не заполняет. Он статический и работает без состояния объекта, причину отказа читают через `$APPLICATION->GetException()` в обработчике события.

- Перед проверкой полей метод `CheckFields` очищает текст ошибки. Поэтому `getLastError` возвращает сообщения последнего вызова, а не историю.

- Для несуществующего раздела `Update` возвращает `false` и не очищает текст ошибки. В этом случае `getLastError` вернет текст предыдущего вызова или пустую строку, поэтому существование раздела проверяют заранее.

## Примеры

Пример создает временный инфоблок и пытается добавить раздел без названия. Метод возвращает `false`, а `getLastError` сообщает причину.

```php
<?php
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$iblock = new CIBlock();
$iblockId = (int)$iblock->Add([
    'NAME' => 'Демонстрационный инфоблок',
    'CODE' => 'demo_sections_error',
    'IBLOCK_TYPE_ID' => 'news',
    'SITE_ID' => 's1',
    'WORKFLOW' => 'N',
]);

if ($iblockId <= 0)
{
    throw new RuntimeException('Не удалось создать инфоблок: ' . $iblock->getLastError());
}

try
{
    $section = new CIBlockSection();
    $result = $section->Add(['IBLOCK_ID' => $iblockId]);

    echo 'Результат добавления: ', $result === false ? 'false' : 'true', PHP_EOL;
    echo 'Последняя ошибка: ', trim($section->getLastError()), PHP_EOL;
}
finally
{
    CIBlock::Delete($iblockId);
}
```

Код выведет:

```text
Результат добавления: false
Последняя ошибка: Не введено название раздела.<br>
```

## Смотрите также

- [Добавить раздел](add.md)
- [Изменить раздел](update.md)
