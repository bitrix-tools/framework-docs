---
title: Получить поля соглашения Agreement::getFields
description: Метод Agreement::getFields возвращает поля стандартного соглашения с подписями и сохраненными значениями.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает поля, которые заполняют для стандартного соглашения: название компании, адрес, цели обработки и другие. Так строят форму соглашения в административном разделе.

Сигнатура метода в классе `Bitrix\Main\UserConsent\Agreement`:

```php
public function getFields()
```

## Возвращаемое значение

Метод возвращает массив полей. Ключ — код поля, значение — массив с данными поля:

#|
|| Ключ | Описание ||
|| `CODE` | Код поля ||
|| `TYPE` | Тип поля: `text` или `string` ||
|| `TAB` | Вкладка формы соглашения: `text` или `settings` ||
|| `CAPTION` | Подпись поля из языковых файлов ||
|| `PLACEHOLDER` | Подсказка поля из языковых файлов ||
|| `DEFAULT_VALUE` | Значение по умолчанию из языковых файлов ||
|| `SHOW_BY_CHECKBOX` | Признак поля, которое включают флажком. Ключ есть только у таких полей ||
|| `VALUE` | Сохраненное значение поля или пустая строка ||
|#

## Особенности

Набор полей зависит от языка соглашения: его задает поле `LANGUAGE_ID`. Язык загружает [load](load.md), поэтому у объекта, созданного с пустым идентификатором, метод возвращает пустой массив.

Значение поля метод берет из таблицы `b_consent_field` по идентификатору соглашения. Если значения нет, в ключе `VALUE` стоит пустая строка.

Метод возвращает только те поля, которые предусмотрены языком соглашения. Собственные поля соглашения метод не добавляет.

## Примеры

**Пример.** Код выводит поля стандартного соглашения с сохраненным значением названия компании:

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
    'FIELDS' => ['COMPANY_NAME' => 'ООО «Ромашка»'],
]);
$agreement->save();
$id = $agreement->getId();

try
{
    $loaded = new Agreement($id);
    foreach ($loaded->getFields() as $code => $field)
    {
        echo $code, ' | ', $field['TYPE'], ' | ', var_export($field['VALUE'], true), "\n";
    }
}
finally
{
    FieldTable::setConsentFields($id, []);
    AgreementTable::delete($id);
}
```

Код выведет все поля соглашения. Например:

```text
COMPANY_NAME | text | 'ООО «Ромашка»'
COMPANY_ADDRESS | text | ''
PURPOSES | text | ''
THIRD_PARTIES | text | ''
EMAIL | string | ''
```

## Смотрите также

- [Agreement::getFieldValues](get-field-values.md)
- [Agreement::save](save.md)
- [Agreement::getText](get-text.md)
