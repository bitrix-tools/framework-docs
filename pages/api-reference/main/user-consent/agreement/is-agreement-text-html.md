---
title: Проверить разметку текста Agreement::isAgreementTextHtml
description: Метод Agreement::isAgreementTextHtml проверяет, размечен ли текст соглашения HTML — от этого зависит работа getText и getHtml.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод проверяет, что текст соглашения размечен HTML. От результата зависит, снимает ли [getText](get-text.md) теги и добавляет ли [getHtml](get-html.md) переводы строк.

Сигнатура метода в классе `Bitrix\Main\UserConsent\Agreement`:

```php
public function isAgreementTextHtml(): bool
```

## Возвращаемое значение

Метод возвращает `true`, если в поле `IS_AGREEMENT_TEXT_HTML` стоит `Y`, и `false` в остальных случаях.

## Особенности

Значение берется из поля `IS_AGREEMENT_TEXT_HTML` при загрузке соглашения и при [setData](set-data.md). В данных по умолчанию такого ключа нет, поэтому у незагруженного соглашения метод возвращает `false`.

Метод [load](load.md) значение не пересчитывает. Если вызвать `load` на объекте, созданном с пустым идентификатором, метод вернет `false` и для соглашения с HTML-текстом.

## Примеры

**Пример.** Код включает разметку в данных и выводит результат проверки:

```php
<?php
use Bitrix\Main\UserConsent\Agreement;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$agreement = new Agreement(0);
echo 'по умолчанию: ', var_export($agreement->isAgreementTextHtml(), true), "\n";

$agreement->setData([
    'NAME' => 'demo_agreement',
    'TYPE' => 'C',
    'ACTIVE' => 'Y',
    'AGREEMENT_TEXT' => '<p>Согласие на обработку персональных данных.</p>',
    'IS_AGREEMENT_TEXT_HTML' => 'Y',
]);
echo 'с разметкой: ', var_export($agreement->isAgreementTextHtml(), true), "\n";
```

Код выведет:

```text
по умолчанию: false
с разметкой: true
```

## Смотрите также

- [Agreement::getText](get-text.md)
- [Agreement::getHtml](get-html.md)
- [Agreement::setData](set-data.md)
