---
title: Добавить поле к проверке значений Dispatcher::validateField
description: Метод Dispatcher::validateField записывает значение поля в список проверки, а метод Dispatcher::getResult проверяет значения через менеджер полей.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Dispatcher::validateField` добавляет значение поля к проверке. Сам он значение не проверяет, а записывает его в список. Проверку выполняет [getResult](get-result.md) через `$USER_FIELD_MANAGER->CheckFields`.

Метод нужен, когда интерфейс отправляет значения полей и должен получить сообщения об ошибках вместе с HTML.

Сигнатура метода в классе `Bitrix\Main\UserField\Dispatcher`:

```php
public function validateField($fieldInfo)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| fieldInfo\* | `array` | Задает описание поля и значение. Набор ключей — в таблице ниже |

### Ключи массива fieldInfo

| Ключ | Описание |
| --- | --- |
| ENTITY_ID\*<br>`string` | Задает код объекта, которому принадлежит поле |
| FIELD\*<br>`string` | Задает код поля |
| ENTITY_VALUE_ID\*<br>`int` | Задает идентификатор записи. Для новой записи передайте `0` |
| VALUE<br>`mixed` | Задает проверяемое значение. Если ключа нет, метод записывает `null` |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Подпись запроса метод не проверяет. Проверка подписи есть только у методов, которые меняют описание поля.
- Если поля с таким кодом нет, метод пишет ошибку `Field not found` и не добавляет значение к проверке.
- Ошибки проверки метод записывает в коллекцию. Их возвращает [getResult](get-result.md) в ключе `FIELD` по коду ошибки, а не в ключе `ERROR`.
- Список проверки метод [getResult](get-result.md) не очищает. Значения проверяются при каждом вызове, пока код не создаст новый объект.

## Примеры

**Пример.** Код создает поле с ограничением длины и проверяет строку из трех символов. Ошибку проверки выводит результат обработки. В блоке `finally` метод `DropEntity` удаляет поле и таблицы тестового объекта:

```php
<?php
use Bitrix\Main\UserField\Dispatcher;
use Bitrix\Main\UserField\Display;
use Bitrix\Main\Web\Json;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$entityId = 'DEMO_UF_DISPATCHER';
$creator = new Dispatcher();
$validator = new Dispatcher();

$fieldInfo = [
    'ENTITY_ID' => $entityId,
    'FIELD' => 'UF_DEMO_CODE',
    'USER_TYPE_ID' => 'string',
    'MULTIPLE' => 'N',
    'MANDATORY' => 'N',
    'EDIT_FORM_LABEL' => 'Код',
    'SETTINGS' => ['MAX_LENGTH' => 2],
    'SIGNATURE' => $creator->getCreateSignature(['ENTITY_ID' => $entityId]),
];

try
{
    $creator->createField($fieldInfo);

    $validator->validateField([
        'ENTITY_ID' => $entityId,
        'FIELD' => 'UF_DEMO_CODE',
        'ENTITY_VALUE_ID' => 0,
        'VALUE' => 'кгг',
    ]);

    $validator->setView(new Display());
    $result = $validator->getResult();
    $fieldResult = $result['FIELD'];
    $errors = $result['ERROR'];
}
finally
{
    $userTypeEntity = new \CUserTypeEntity();
    $userTypeEntity->DropEntity($entityId);
}

echo Json::encode($fieldResult) . PHP_EOL;
echo Json::encode($errors);
```

Код выведет:

```text
{"UF_DEMO_CODE":"Длина поля \u0022Код\u0022 должна быть не более 2 символов."}
[]
```

{% note warning "" %}

Передавайте в `DropEntity` только код тестового объекта. С кодом рабочего объекта, например `USER`, метод удалит все пользовательские поля этого объекта и таблицы с их значениями.

Пишите код объекта прописными латинскими буквами и не передавайте пустую строку. Метод убирает из кода объекта все символы, кроме `A-Z`, `0-9` и `_`. Если после этого код объекта пустой, метод удалит описания пользовательских полей всех объектов сайта. Так произойдет, например, со значением `user` и с пустой строкой.

{% endnote %}

## Смотрите также

- [getResult](get-result.md)
- [addField](add-field.md)
