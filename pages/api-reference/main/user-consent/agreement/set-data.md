---
title: Заменить данные соглашения Agreement::setData
description: Метод Agreement::setData заменяет данные соглашения целиком, отбрасывает ключ ID и пересчитывает признак HTML-текста.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод заменяет данные объекта переданным массивом. Так создают соглашение в коде: заполняют поля, затем вызывают [save](save.md). В базу данных метод ничего не пишет.

Сигнатура метода в классе `Bitrix\Main\UserConsent\Agreement`:

```php
public function setData(array $data)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| data\* | `array` | Полный набор данных соглашения. Ключи совпадают с полями [getData](get-data.md) |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Метод заменяет данные целиком, а не дополняет их: ключи, которых нет в переданном массиве, из объекта пропадают. Дополнить текущие данные можно методом [mergeData](merge-data.md).

Ключ `ID` метод отбрасывает, поэтому идентификатор объекта задает только загрузка и сохранение.

Метод пересчитывает признак HTML-текста по ключу `IS_AGREEMENT_TEXT_HTML`, который возвращает [isAgreementTextHtml](is-agreement-text-html.md).

Язык стандартного соглашения метод не загружает: объект, созданный с пустым идентификатором, не получает текст и подпись из языковых файлов, пока соглашение не загружено через [load](load.md).

## Примеры

**Пример.** Код заменяет данные дважды и выводит результат:

```php
<?php
use Bitrix\Main\UserConsent\Agreement;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$agreement = new Agreement(0);
$agreement->setData([
    'NAME' => 'demo_agreement',
    'TYPE' => 'C',
    'ACTIVE' => 'Y',
    'AGREEMENT_TEXT' => '<p>Согласие на обработку персональных данных.</p>',
    'IS_AGREEMENT_TEXT_HTML' => 'Y',
]);
echo 'html: ', var_export($agreement->isAgreementTextHtml(), true), "\n";

$agreement->setData(['ACTIVE' => 'N']);
echo 'данные: ', json_encode($agreement->getData(), JSON_UNESCAPED_UNICODE), "\n";
echo 'html: ', var_export($agreement->isAgreementTextHtml(), true), "\n";
```

Код выведет:

```text
html: true
данные: {"ACTIVE":"N"}
html: false
```

## Смотрите также

- [Agreement::mergeData](merge-data.md)
- [Agreement::getData](get-data.md)
- [Agreement::save](save.md)
