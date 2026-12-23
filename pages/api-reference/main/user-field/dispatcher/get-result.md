---
title: Получить результат обработки полей Dispatcher::getResult
description: Метод Dispatcher::getResult проверяет значения, выводит HTML накопленных полей, собирает ошибки и ресурсы, а затем сбрасывает состояние объекта.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Dispatcher::getResult` обрабатывает все накопленные поля и проверки. Он возвращает массив с ключами `FIELD`, `ERROR` и `ASSET` и сбрасывает состояние объекта.

Метод обходит список проверки, затем список полей. Для каждого поля он проверяет подпись, находит описание, передает данные объекту вывода и записывает HTML в результат.

Сигнатура метода в классе `Bitrix\Main\UserField\Dispatcher`:

```php
public function getResult()
```

## Возвращаемое значение

Метод возвращает массив с тремя ключами.

#|
|| Ключ | Описание ||
|| FIELD<br>`array` | Задает результат обработки полей. Ключ — код поля, значение — массив с ключами `HTML` и `FIELD` ||
|| ERROR<br>`array` | Задает список сообщений об ошибках. Если у ошибки есть код, строка имеет вид `код: сообщение` ||
|| ASSET<br>`array` | Задает список подключенных ресурсов. Метод объединяет JavaScript и CSS и убирает повторы ||
|#

Массив `FIELD` по каждому полю содержит два ключа. Ключ `HTML` — строка, которую вернул метод [display](../i-display/display.md) объекта вывода. Ключ `FIELD` — описание поля с ключами из таблицы ниже.

| Ключ | Описание |
| --- | --- |
| `ID` | Задает идентификатор поля |
| `USER_TYPE_ID` | Задает код типа поля |
| `ENTITY_ID` | Задает код объекта, которому принадлежит поле |
| `ENTITY_VALUE_ID` | Задает идентификатор записи, по умолчанию `0` |
| `MANDATORY` | Задает признак обязательного поля |
| `MULTIPLE` | Задает признак множественного поля |
| `FIELD` | Задает код поля из ключа `FIELD_NAME` описания |
| `EDIT_FORM_LABEL` | Задает подпись поля в форме редактирования |
| `LIST_COLUMN_LABEL` | Задает заголовок колонки в списке |
| `LIST_FILTER_LABEL` | Задает подпись поля в фильтре списка |
| `HELP_MESSAGE` | Задает подсказку к полю |
| `SETTINGS` | Задает настройки типа поля |
| `SHOW_FILTER` | Задает видимость поля в фильтре списка |
| `SHOW_IN_LIST` | Задает видимость поля в списке |
| `SORT` | Задает сортировку поля |
| `CONTEXT_PARAMS` | Задает параметры контекста поля |
| `ENUM` | Задает варианты списка. Ключ есть только у поля типа `enumeration` |
| `SIGNATURE` | Задает подпись поля. Ключ есть только у поля, которое создал или изменил этот объект |

## Особенности

- Метод сбрасывает список полей, результат, коллекцию ошибок и объект вывода. Список проверки и сохраненные подписи полей остаются.
- Объект вывода тоже сбрасывается. Перед следующим вызовом задайте его снова методом [setView](set-view.md).
- Перед сбором ресурсов метод вызывает `ShowAjaxHead` приложения и очищает ранее подключенные ресурсы.
- Поле без верной подписи или без сохраненного описания не попадает в ключ `FIELD`. Причина отказа попадает в ключ `ERROR`.
- Ошибки проверки значений метод записывает в ключ `FIELD` по коду ошибки, а не в ключ `ERROR`.
- Если объекта вывода нет, метод [getView](get-view.md) выбрасывает исключение, и обработка прерывается. Задайте объект методом [setView](set-view.md) до вызова.

## Примеры

**Пример.** Код создает поле, добавляет его со значением, получает результат и повторяет вызов, чтобы показать сброс состояния. В блоке `finally` метод `DropEntity` удаляет поле и таблицы тестового объекта:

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
    $dispatcher->createField($fieldInfo);

    $field = [
        'ENTITY_ID' => $entityId,
        'FIELD' => 'UF_DEMO_CODE',
        'VALUE' => 'кг',
    ];
    $field['SIGNATURE'] = $dispatcher->getSignature($field);
    $dispatcher->addField($field);

    $dispatcher->setView(new Display());
    $result = $dispatcher->getResult();

    $dispatcher->setView(new Display());
    $again = $dispatcher->getResult();
}
finally
{
    $userTypeEntity = new \CUserTypeEntity();
    $userTypeEntity->DropEntity($entityId);
}

echo implode(',', array_keys($result)) . PHP_EOL;
echo Json::encode(array_keys($result['FIELD'])) . PHP_EOL;
echo $result['FIELD']['UF_DEMO_CODE']['HTML'] . PHP_EOL;
echo Json::encode([$again['FIELD'], $again['ERROR']]);
```

Код выведет:

```text
FIELD,ERROR,ASSET
["UF_DEMO_CODE"]

<span class="fields string field-wrap">
			<span class="fields string field-item">
			кг		</span>
	</span>
[[],[]]
```

{% note warning "" %}

Передавайте в `DropEntity` только код тестового объекта. С кодом рабочего объекта, например `USER`, метод удалит все пользовательские поля этого объекта и таблицы с их значениями.

Пишите код объекта прописными латинскими буквами и не передавайте пустую строку. Метод убирает из кода объекта все символы, кроме `A-Z`, `0-9` и `_`. Если после этого код объекта пустой, метод удалит описания пользовательских полей всех объектов сайта. Так произойдет, например, со значением `user` и с пустой строкой.

{% endnote %}

## Смотрите также

- [addField](add-field.md)
- [setView](set-view.md)
- [getSignature](get-signature.md)
