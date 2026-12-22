---
title: Определить язык и завершиться Policy::installDefault
description: Метод Policy::installDefault определяет язык контекста и завершается, если для языка нет политики и стандартного текста, а в остальных случаях ничего не устанавливает.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод определяет язык контекста и проверяет, что для языка есть обязательная политика и стандартный текст. В текущей версии метод ничего не устанавливает: после проверки он завершается.

Сигнатура метода в классе `Bitrix\Main\UserConsent\Policy`:

```php
public static function installDefault()
```

## Возвращаемое значение

Метод ничего не возвращает и ничего не записывает. Соглашение, поля и настройки после вызова остаются прежними.

## Особенности

Язык метод берет у текущего контекста методом `Context::getCurrent()->getLanguage()`. Аргумента для языка у метода нет.

Если язык не входит в список обязательных или для него нет стандартного текста, метод завершается на первой проверке. Если язык подходит, метод тоже завершается: после проверок в теле метода нет действий. Соглашения метод не создает и настройки не меняет.

## Примеры

**Пример.** Код вызывает метод и сравнивает число соглашений до и после вызова:

```php
<?php
use Bitrix\Main\UserConsent\Internals\AgreementTable;
use Bitrix\Main\UserConsent\Policy;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$countAgreements = static function ()
{
    return AgreementTable::getList([
        'select' => ['ID'],
        'count_total' => true,
    ])->getCount();
};

$countBefore = $countAgreements();
Policy::installDefault();
$countAfter = $countAgreements();

echo 'число соглашений не изменилось: ', $countBefore === $countAfter ? 'да' : 'нет', "\n";
```

Код выведет:

```text
число соглашений не изменилось: да
```

## Смотрите также

- [Policy::isRequired](is-required.md)
- [Policy::hasText](has-text.md)
- [Agreement](../agreement/index.md)
