---
title: Сохранить соглашение Agreement::save
description: Метод Agreement::save сохраняет данные соглашения в базу данных, а поля — в отдельную таблицу. Ошибки проверки полей метод записывает в коллекцию ошибок.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод сохраняет данные соглашения в таблицу `b_consent_agreement`. Если объект не связан с записью, метод добавляет соглашение и записывает в объект новый идентификатор, иначе обновляет существующую запись. Поля соглашения метод сохраняет отдельно, в таблицу `b_consent_field`.

Сигнатура метода в классе `Bitrix\Main\UserConsent\Agreement`:

```php
public function save()
```

## Возвращаемое значение

Метод ничего не возвращает. Результат сохранения проверяют методами [hasErrors](has-errors.md) и [getId](get-id.md).

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\TypeError` | В данных нет ключа `FIELDS`: метод передает в `Internals\FieldTable::setConsentFields` значение `null` вместо массива. Возникает после записи соглашения, поэтому запись в таблице остается |

## Особенности

Метод очищает коллекцию ошибок в начале вызова, поэтому ошибки предыдущих операций в нее не попадают.

Перед записью метод проверяет обязательные поля: название, тип, признак активности и дату создания. Дату метод подставляет текущую. Если проверка не прошла, ошибки попадают в [getErrors](get-errors.md), а запись не выполняется.

Ключ `FIELDS` в данные записи не попадает: метод сохраняет поля отдельным вызовом `Internals\FieldTable::setConsentFields` после записи соглашения. Прежние поля соглашения при этом удаляются и записываются заново.

Ключ `FIELDS` обязателен, даже если полей нет: передавайте пустой массив. Без ключа значение равно `null`, вызов `Internals\FieldTable::setConsentFields` получает его вместо массива и PHP бросает `TypeError`. Соглашение к этому моменту уже записано, а идентификатор уже записан в объект: [getId](get-id.md) возвращает идентификатор новой записи, хотя [hasErrors](has-errors.md) ошибки не показывает.

Ошибку записи в таблицу метод в коллекцию ошибок не добавляет. Если добавление или обновление записи не удалось, метод завершается без новой ошибки, и [hasErrors](has-errors.md) возвращает `false`.

Для соглашения с HTML-текстом метод пропускает поле `AGREEMENT_TEXT` через `CBXSanitizer`, но результат очистки не присваивает. Сохраняется исходный текст: очистка выполняется при выводе методом [getHtml](get-html.md).

## Примеры

**Пример 1.** Код сохраняет собственное соглашение с полем и выводит запись из базы данных. Идентификатор зависит от установки, поэтому код выводит только результат проверки:

```php
<?php
use Bitrix\Main\UserConsent\Agreement;
use Bitrix\Main\UserConsent\Internals\AgreementTable;
use Bitrix\Main\UserConsent\Internals\FieldTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$agreement = new Agreement(0);
$agreement->setData([
    'NAME' => 'demo_agreement',
    'TYPE' => 'C',
    'ACTIVE' => 'Y',
    'AGREEMENT_TEXT' => 'Согласие на обработку персональных данных.',
    'FIELDS' => ['COMPANY_NAME' => 'ООО «Ромашка»'],
]);
$agreement->save();

try
{
    echo 'isExist: ', var_export($agreement->isExist(), true), "\n";
    echo 'hasErrors: ', var_export($agreement->hasErrors(), true), "\n";
    $row = AgreementTable::getRowById($agreement->getId());
    echo 'name: ', $row['NAME'], "\n";
    echo 'fields: ', json_encode(FieldTable::getConsentFields($agreement->getId()), JSON_UNESCAPED_UNICODE), "\n";
}
finally
{
    FieldTable::setConsentFields($agreement->getId(), []);
    AgreementTable::delete($agreement->getId());
}
```

Код выведет:

```text
isExist: true
hasErrors: false
name: demo_agreement
fields: {"COMPANY_NAME":"ООО «Ромашка»"}
```

**Пример 2.** Код сохраняет соглашение без названия и выводит ошибку проверки:

```php
<?php
use Bitrix\Main\UserConsent\Agreement;
use Bitrix\Main\UserConsent\Internals\AgreementTable;
use Bitrix\Main\UserConsent\Internals\FieldTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$agreement = new Agreement(0);
$agreement->setData([
    'TYPE' => 'C',
    'ACTIVE' => 'Y',
    'AGREEMENT_TEXT' => 'Согласие на обработку персональных данных.',
    'FIELDS' => [],
]);
$agreement->save();

try
{
    echo 'isExist: ', var_export($agreement->isExist(), true), "\n";
    foreach ($agreement->getErrors() as $error)
    {
        echo $error->getMessage(), "\n";
    }
}
finally
{
    if ($agreement->getId())
    {
        FieldTable::setConsentFields($agreement->getId(), []);
        AgreementTable::delete($agreement->getId());
    }
}
```

Код выведет:

```text
isExist: false
Не заполнено обязательное поле "Название"
```

## Смотрите также

- [Agreement::setData](set-data.md)
- [Agreement::getErrors](get-errors.md)
- [Agreement::getFields](get-fields.md)
- [Agreement::isExist](is-exist.md)
