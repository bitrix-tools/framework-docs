---
title: Получить значения полей Agreement::getFieldValues
description: Метод Agreement::getFieldValues возвращает сохраненные значения полей соглашения в виде массива «код — значение».
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает значения полей соглашения по кодам. Эти значения класс подставляет в текст стандартного соглашения вместо мест вида `%COMPANY_NAME%`.

Сигнатура метода в классе `Bitrix\Main\UserConsent\Agreement`:

```php
public function getFieldValues()
```

## Возвращаемое значение

Метод возвращает массив строк. Ключ — код поля, значение — сохраненное значение поля или пустая строка, если значение не задано.

## Особенности

Набор кодов зависит от языка соглашения: его задает поле `LANGUAGE_ID`. Язык загружает [load](load.md), поэтому у объекта, созданного с пустым идентификатором, метод возвращает пустой массив.

Значения метод читает из таблицы `b_consent_field`. В пределах запроса значения кешируются по идентификатору соглашения, а сохранение полей методом [save](save.md) сбрасывает кеш этого соглашения.

При подстановке в текст стандартного соглашения значения из этого метода уступают значениям из [setReplace](set-replace.md).

## Примеры

**Пример.** Код выводит значения полей стандартного соглашения:

```php
<?php
use Bitrix\Main\UserConsent\Agreement;
use Bitrix\Main\UserConsent\Internals\AgreementTable;
use Bitrix\Main\UserConsent\Internals\FieldTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$agreement = new Agreement(0);
$agreement->setData([
    'NAME' => 'demo_agreement',
    'TYPE' => 'S',
    'ACTIVE' => 'Y',
    'LANGUAGE_ID' => 'ru',
    'FIELDS' => [
        'COMPANY_NAME' => 'ООО «Ромашка»',
        'COMPANY_ADDRESS' => 'Москва, ул. Примерная, 1',
    ],
]);
$agreement->save();
$id = $agreement->getId();

try
{
    $loaded = new Agreement($id);
    echo json_encode($loaded->getFieldValues(), JSON_UNESCAPED_UNICODE);
}
finally
{
    FieldTable::setConsentFields($id, []);
    AgreementTable::delete($id);
}
```

Код выведет значения полей. Например:

```text
{"COMPANY_NAME":"ООО «Ромашка»","COMPANY_ADDRESS":"Москва, ул. Примерная, 1","PURPOSES":"","THIRD_PARTIES":"","EMAIL":""}
```

## Смотрите также

- [Agreement::getFields](get-fields.md)
- [Agreement::setReplace](set-replace.md)
- [Agreement::getText](get-text.md)
