---
title: Дополнить данные соглашения Agreement::mergeData
description: Метод Agreement::mergeData дополняет текущие данные соглашения новыми ключами и заменяет совпадающие.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод дополняет данные объекта: переданные ключи заменяют текущие, остальные данные остаются. Так меняют одно поле соглашения, не собирая весь массив заново.

Сигнатура метода в классе `Bitrix\Main\UserConsent\Agreement`:

```php
public function mergeData(array $data)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| data\* | `array` | Данные, которые нужно добавить или заменить |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

При совпадении ключа значение из аргумента заменяет текущее, а не дополняет его. Ключи, которых нет в аргументе, метод сохраняет.

Метод вызывает [setData](set-data.md), поэтому вместе с данными пересчитывается признак HTML-текста и отбрасывается ключ `ID`.

## Примеры

**Пример.** Код меняет подпись и признак активности, остальные данные сохраняются:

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
]);

$agreement->mergeData([
    'ACTIVE' => 'N',
    'LABEL_TEXT' => 'Я принимаю условия',
]);

echo json_encode($agreement->getData(), JSON_UNESCAPED_UNICODE);
```

Код выведет:

```text
{"ACTIVE":"N","LABEL_TEXT":"Я принимаю условия","NAME":"demo_agreement","TYPE":"C","AGREEMENT_TEXT":"Согласие на обработку персональных данных."}
```

Переданные ключи идут первыми, потому что метод складывает аргумент с текущими данными, а порядок ключей PHP сохраняет от слагаемых.

## Смотрите также

- [Agreement::setData](set-data.md)
- [Agreement::getData](get-data.md)
