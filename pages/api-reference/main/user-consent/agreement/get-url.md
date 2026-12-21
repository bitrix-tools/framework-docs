---
title: Получить адрес текста Agreement::getUrl
description: Метод Agreement::getUrl возвращает адрес внешнего текста соглашения, если включена опция USE_URL, и null в остальных случаях. Фрагмент адреса метод отбрасывает.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает адрес страницы или файла с текстом соглашения. Адрес задают в форме соглашения, когда текст размещен вне сайта. Компонент `bitrix:main.userconsent.request` делает из этого адреса ссылку подписи.

Сигнатура метода в классе `Bitrix\Main\UserConsent\Agreement`:

```php
public function getUrl()
```

## Возвращаемое значение

Метод возвращает строку с адресом или `null`, если адрес не задан или выключена опция внешней ссылки.

## Особенности

Метод возвращает адрес, только если в данных стоит `USE_URL = Y` и поле `URL` не пустое. В остальных случаях метод возвращает `null`.

Адрес метод собирает объектом `Bitrix\Main\Web\Uri` и возвращает без фрагмента: якорь после символа `#` в результат не попадает.

Метод не проверяет формат адреса и не проверяет, доступна ли страница.

## Примеры

**Пример.** Код выводит адрес с фрагментом и адрес при выключенной опции:

```php
<?php
use Bitrix\Main\UserConsent\Agreement;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$agreement = new Agreement(0);
$agreement->setData([
    'NAME' => 'demo_agreement',
    'TYPE' => 'C',
    'ACTIVE' => 'Y',
    'AGREEMENT_TEXT' => 'Согласие на обработку персональных данных.',
    'USE_URL' => 'Y',
    'URL' => 'https://example.ru/agreement/#part-2',
]);
echo 'со ссылкой: ', var_export($agreement->getUrl(), true), "\n";

$agreement->mergeData(['USE_URL' => 'N']);
echo 'без опции: ', var_export($agreement->getUrl(), true), "\n";
```

Код выведет:

```text
со ссылкой: 'https://example.ru/agreement/'
без опции: NULL
```

## Смотрите также

- [Agreement::getLabel](get-label.md)
- [Agreement::getLabelText](get-label-text.md)
