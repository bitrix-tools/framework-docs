---
title: Получить подпись без отметок ссылки Agreement::getLabelText
description: Метод Agreement::getLabelText возвращает подпись к флажку согласия без символов %, которыми в getLabel отмечена ссылка.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает подпись к флажку согласия текстом без символов `%`. Такую подпись выводят, когда ссылку на текст соглашения выводят отдельно. Компонент `bitrix:main.userconsent.request` передает результат в шаблон как текст подписи.

Сигнатура метода в классе `Bitrix\Main\UserConsent\Agreement`:

```php
public function getLabelText()
```

## Возвращаемое значение

Метод возвращает строку — подпись без символов `%`.

## Особенности

Метод берет результат [getLabel](get-label.md) и удаляет из него все символы `%`. Поэтому подпись без ссылки метод возвращает без изменений, а подпись со ссылкой — без отметок, которыми размечена ссылка.

Подстановки значений из [setReplace](set-replace.md) метод не отменяет: они выполняются в `getLabel` до удаления символов `%`.

## Примеры

**Пример.** Код выводит подпись со ссылкой в двух видах:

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
    'LABEL_TEXT' => 'Я принимаю %условия соглашения%',
    'USE_URL' => 'Y',
    'URL' => 'https://example.ru/agreement/',
]);

echo 'getLabel: ', $agreement->getLabel(), "\n";
echo 'getLabelText: ', $agreement->getLabelText(), "\n";
```

Код выведет:

```text
getLabel: Я принимаю %условия соглашения%
getLabelText: Я принимаю условия соглашения
```

## Смотрите также

- [Agreement::getLabel](get-label.md)
- [Agreement::getUrl](get-url.md)
