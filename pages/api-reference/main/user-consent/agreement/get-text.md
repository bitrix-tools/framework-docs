---
title: Получить текст Agreement::getText
description: Метод Agreement::getText возвращает текст соглашения без разметки, а для стандартного соглашения — с подставленными значениями и без заголовка при аргументе cutTitle.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает текст соглашения. У собственного соглашения это поле `AGREEMENT_TEXT`, у стандартного — текст из языковых файлов с подставленными значениями.

Сигнатура метода в классе `Bitrix\Main\UserConsent\Agreement`:

```php
public function getText($cutTitle = false)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| cutTitle | `bool` | Отрезать заголовок. Действует только для стандартного соглашения. По умолчанию — `false` |

## Возвращаемое значение

Метод возвращает строку — текст соглашения.

## Особенности

У соглашения с HTML-текстом метод снимает теги и возвращает текст без разметки. Признак разметки задает [isAgreementTextHtml](is-agreement-text-html.md).

У стандартного соглашения текст собирается из языковых файлов модуля по полю `LANGUAGE_ID`. В текст подставляются значения из [setReplace](set-replace.md), провайдера данных и [полей соглашения](get-field-values.md): значения из `setReplace` приоритетнее остальных.

Аргумент `$cutTitle` действует только для стандартного соглашения: метод отрезает заголовок, который возвращает [getTitle](get-title.md), и убирает пробелы по краям. Для собственного соглашения аргумент ничего не меняет.

У стандартного соглашения, созданного в коде через [setData](set-data.md) с пустым идентификатором, метод возвращает пустую строку: язык языковых файлов загружает только [load](load.md).

## Примеры

**Пример 1.** Код выводит текст собственного соглашения с HTML-разметкой:

```php
<?php
use Bitrix\Main\UserConsent\Agreement;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$agreement = new Agreement(0);
$agreement->setData([
    'NAME' => 'demo_agreement',
    'TYPE' => 'C',
    'ACTIVE' => 'Y',
    'AGREEMENT_TEXT' => '<p>Согласие на обработку персональных данных.</p><p>Второй абзац.</p>',
    'IS_AGREEMENT_TEXT_HTML' => 'Y',
]);

echo $agreement->getText();
```

Код выведет `Согласие на обработку персональных данных.Второй абзац.`

**Пример 2.** Код выводит начало текста стандартного соглашения без заголовка:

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
    $loaded = new Agreement($id, ['button_caption' => 'Отправить']);
    echo mb_substr($loaded->getText(true), 0, 80);
}
finally
{
    FieldTable::setConsentFields($id, []);
    AgreementTable::delete($id);
}
```

Код выведет начало текста без заголовка. Например:

```text
Настоящим в соответствии с Федеральным законом № 152-ФЗ «О персональных данных» 
```

## Смотрите также

- [Agreement::getHtml](get-html.md)
- [Agreement::getTitle](get-title.md)
- [Agreement::setReplace](set-replace.md)
