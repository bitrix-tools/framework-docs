---
title: Добавить поле к обработке Dispatcher::addField
description: Метод Dispatcher::addField добавляет описание поля к обработке, а метод Dispatcher::getResult проверяет подпись и выводит HTML поля.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Dispatcher::addField` добавляет описание поля в список обработки. Сам он ничего не выводит. HTML поля собирает [getResult](get-result.md), когда обходит список.

Метод нужен, когда код уже получил описание поля и значение и хочет вывести их вместе с остальными полями.

Сигнатура метода в классе `Bitrix\Main\UserField\Dispatcher`:

```php
public function addField($field)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| field\* | `array` | Задает описание поля и данные для вывода. Набор ключей — в таблице ниже |

### Ключи массива field

| Ключ | Описание |
| --- | --- |
| ENTITY_ID\*<br>`string` | Задает код объекта, которому принадлежит поле |
| FIELD\*<br>`string` | Задает код поля |
| SIGNATURE\*<br>`string` | Задает подпись данных поля. Ее возвращает [getSignature](get-signature.md) |
| VALUE<br>`mixed` | Задает значение поля для вывода |
| ENTITY_VALUE_ID<br>`int` | Задает идентификатор записи, нужен полям типа `enumeration` |
| CONTEXT<br>`array` | Задает контекст поля |
| ADDITIONAL<br>`array` | Задает дополнительные параметры вывода. Метод [getResult](get-result.md) передает их объекту вывода |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Подпись метод проверяет при обработке, а не при добавлении. Ошибку подписи возвращает [getResult](get-result.md).
- Значение из ключа `VALUE` метод [getResult](get-result.md) записывает в описание поля. Если ключа нет, значение из описания удаляется.
- Порядок вывода совпадает с порядком вызовов `addField`.

## Примеры

**Пример.** Код создает поле, добавляет его с значением и выводит HTML. В конце код удаляет поле:

```php
<?php
use Bitrix\Main\UserField\Dispatcher;
use Bitrix\Main\UserField\Display;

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
    $dispatcher->setView(new Display());
    $dispatcher->getResult();

    $field = [
        'ENTITY_ID' => $entityId,
        'FIELD' => 'UF_DEMO_CODE',
        'VALUE' => 'кг',
    ];
    $field['SIGNATURE'] = $dispatcher->getSignature($field);
    $dispatcher->addField($field);

    $dispatcher->setView(new Display());
    $result = $dispatcher->getResult();
    $html = $result['FIELD']['UF_DEMO_CODE']['HTML'];
}
finally
{
    $dispatcher->deleteField($fieldInfo);
}

echo $html;
```

Код выведет:

```text
<span class="fields string field-wrap">
			<span class="fields string field-item">
			кг		</span>
	</span>
```

## Смотрите также

- [getSignature](get-signature.md)
- [getResult](get-result.md)
- [validateField](validate-field.md)
