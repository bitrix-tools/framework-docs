---
title: Удалить пользовательское поле Dispatcher::deleteField
description: Метод Dispatcher::deleteField проверяет подпись запроса и удаляет пользовательское поле вместе с его значениями.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Dispatcher::deleteField` удаляет пользовательское поле. Он проверяет подпись запроса, находит поле по коду объекта и коду поля и удаляет его методом `delete` класса `CUserTypeEntity`.

Если поля нет, метод пишет ошибку `Field not found` и возвращает `false`.

Сигнатура метода в классе `Bitrix\Main\UserField\Dispatcher`:

```php
public function deleteField($fieldInfo)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| fieldInfo\* | `array` | Задает описание поля. Метод читает ключи `ENTITY_ID`, `FIELD` и `SIGNATURE` |

| Ключ | Описание |
| --- | --- |
| ENTITY_ID\*<br>`string` | Задает код объекта, которому принадлежит поле |
| FIELD\*<br>`string` | Задает код поля |
| SIGNATURE\*<br>`string` | Задает подпись запроса. Ее возвращает [getCreateSignature](get-create-signature.md) |

## Возвращаемое значение

Метод возвращает `true`, если поле удалено. Метод возвращает `false`, если описание не прошло проверку, подпись неверна, поля нет или удаление завершилось ошибкой.

Причины отказа метод записывает в коллекцию ошибок. Их возвращает [getResult](get-result.md) в ключе `ERROR`.

## Особенности

- Если поля нет, метод пишет ошибку с текстом на английском языке, `Field not found`.
- При ошибке удаления метод берет текст из исключения приложения. Исключение возвращает `$APPLICATION->GetException()`.
- После успешного удаления метод сбрасывает сохраненное описание объекта, чтобы следующий вызов прочитал поля заново.

## Примеры

**Пример.** Код создает поле и удаляет его дважды. Второй вызов возвращает `false` и оставляет ошибку, ее код выводит результат обработки. В блоке `finally` метод `DropEntity` удаляет таблицы тестового объекта:

```php
<?php
use Bitrix\Main\UserField\Dispatcher;
use Bitrix\Main\UserField\Display;
use Bitrix\Main\Web\Json;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$entityId = 'DEMO_UF_DISPATCHER';
$dispatcher = new Dispatcher();

$fieldInfo = [
    'ENTITY_ID' => $entityId,
    'FIELD' => 'UF_DEMO_CODE',
    'USER_TYPE_ID' => 'string',
    'MULTIPLE' => 'N',
    'MANDATORY' => 'N',
    'SIGNATURE' => $dispatcher->getCreateSignature(['ENTITY_ID' => $entityId]),
];

try
{
    $created = $dispatcher->createField($fieldInfo);

    $first = $dispatcher->deleteField($fieldInfo);
    $second = $dispatcher->deleteField($fieldInfo);

    $dispatcher->setView(new Display());
    $result = $dispatcher->getResult();
}
finally
{
    $userTypeEntity = new \CUserTypeEntity();
    $userTypeEntity->DropEntity($entityId);
}

echo Json::encode([$created, $first, $second]) . PHP_EOL;
echo Json::encode($result['ERROR']);
```

Код выведет:

```text
[true,true,false]
["UF_DEMO_CODE: Field not found","UF_DEMO_CODE: Поле не найдено"]
```

{% note warning "" %}

Передавайте в `DropEntity` только код тестового объекта. С кодом рабочего объекта, например `USER`, метод удалит все пользовательские поля этого объекта и таблицы с их значениями.

Пишите код объекта прописными латинскими буквами и не передавайте пустую строку. Метод убирает из кода объекта все символы, кроме `A-Z`, `0-9` и `_`. Если после этого код объекта пустой, метод удалит описания пользовательских полей всех объектов сайта. Так произойдет, например, со значением `user` и с пустой строкой.

{% endnote %}

## Смотрите также

- [createField](create-field.md)
- [editField](edit-field.md)
- [getResult](get-result.md)
