---
title: Построить символьный код из названия CIBlockElement::generateMnemonicCode
description: 'Метод CIBlockElement::generateMnemonicCode строит символьный код из названия по настройкам поля CODE инфоблока. Уникальность не проверяет, при выключенной транслитерации возвращает null.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Метод `CIBlockElement::generateMnemonicCode` строит символьный код из названия элемента по настройкам поля `CODE` инфоблока.

Сигнатура метода в классе `CIBlockElement`:

```php
public function generateMnemonicCode(string $name, int $iblockId, array $options = []): ?string
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Задает название, из которого строится код |
| iblockId\* | `int` | Задает `ID` инфоблока с настройками поля `CODE` |
| options | `array` | Задает настройки транслитерации, которые перекрывают настройки инфоблока. Ключи `LANGUAGE_ID`, `TRANS_LEN`, `TRANS_CASE`, `TRANS_SPACE`, `TRANS_OTHER`, `TRANS_EAT` |

### Опции транслитерации {#options}

| Ключ | Описание |
| --- | --- |
| `LANGUAGE_ID` | Язык транслитерации, например `ru` или `en`. Заменяет язык сайтов инфоблока |
| `TRANS_LEN` | Предельная длина кода в символах |
| `TRANS_CASE` | Регистр букв: `L` — нижний, `U` — верхний, пустое значение — без изменения |
| `TRANS_SPACE` | Чем заменять пробел. Без опции действует настройка инфоблока, исходно это `-` |
| `TRANS_OTHER` | Чем заменять остальные недопустимые символы. Без опции действует настройка инфоблока, исходно это `-` |
| `TRANS_EAT` | Значение `Y` удаляет повторные замены подряд, например `__` становится `_` |

## Возвращаемое значение

Метод возвращает строку символьного кода или `null`.

| Результат | Когда возвращается |
| --- | --- |
| Строка | Код построен |
| `null` | Название пустое, `ID` инфоблока не больше нуля, инфоблока нет, в настройках поля `CODE` выключена транслитерация, включен внешний сервис транслитерации или у сайтов инфоблока разные языки |

## Особенности

-  Метод строит код, но не проверяет его уникальность. Для свободного кода используйте [getUniqueMnemonicCode](get-unique-mnemonic-code.md) или [createMnemonicCode](create-mnemonic-code.md).

-  Настройки берутся из поля `CODE` инфоблока. Транслитерация должна быть включена, а внешний сервис `USE_GOOGLE` выключен значением `N`.

-  Опции из параметра перекрывают настройки инфоблока. Через опции нельзя включить саму транслитерацию и внешний сервис, их значения проверяются до объединения с опциями.

-  Язык транслитерации метод определяет по сайтам инфоблока. Если сайты инфоблока на разных языках, передайте `LANGUAGE_ID` в опциях, иначе метод вернет `null`.

## Примеры

Пример создает временный инфоблок с включенной транслитерацией и строит код из названия.

```php
<?php
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$iblockId = 0;

try
{
    $iblock = new CIBlock();
    $iblockId = $iblock->Add([
        'IBLOCK_TYPE_ID' => 'news',
        'SITE_ID' => 's1',
        'CODE' => 'demo_translit',
        'NAME' => 'Демонстрационный инфоблок',
        'WORKFLOW' => 'N',
        'FIELDS' => [
            'CODE' => [
                'DEFAULT_VALUE' => [
                    'TRANSLITERATION' => 'Y',
                    'TRANS_LEN' => 100,
                    'TRANS_CASE' => 'L',
                    'TRANS_SPACE' => '_',
                    'TRANS_OTHER' => '_',
                    'TRANS_EAT' => 'Y',
                    'USE_GOOGLE' => 'N',
                ],
            ],
        ],
    ]);

    if (!$iblockId)
    {
        throw new RuntimeException($iblock->getLastError());
    }

    $element = new CIBlockElement();

    echo 'Код: ', var_export($element->generateMnemonicCode('Штаны Полосатый Рейс', $iblockId), true), PHP_EOL;
    echo 'Пустое название: ', var_export($element->generateMnemonicCode('', $iblockId), true), PHP_EOL;
    echo 'Короткий код: ', var_export($element->generateMnemonicCode('Новый элемент', $iblockId, [
        'TRANS_LEN' => 8,
    ]), true), PHP_EOL;
}
finally
{
    if ($iblockId)
    {
        CIBlock::Delete($iblockId);
    }
}
```

Код выведет:

```text
Код: 'shtany_polosatyy_reys'
Пустое название: NULL
Короткий код: 'novyy_el'
```

## Смотрите также

- [Построить уникальный символьный код](create-mnemonic-code.md)
- [Получить свободный символьный код](get-unique-mnemonic-code.md)
- [Символьные коды](../../../modules/iblocks/overview.md#symbolic-codes)
