---
title: Сгенерировать символьный код CIBlockSection::generateMnemonicCode
description: 'Метод CIBlockSection::generateMnemonicCode создает символьный код раздела по названию и настройкам поля SECTION_CODE. Уникальность не проверяет, при выключенной транслитерации возвращает null.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Метод `CIBlockSection::generateMnemonicCode` создает символьный код раздела из названия. Использует настройки поля `SECTION_CODE` инфоблока. Уникальность кода не проверяет.

Сигнатура метода в классе `CIBlockSection`:

```php
public function generateMnemonicCode(
    string $name,
    int $iblockId,
    array $options = []
): ?string
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Задает название, из которого строится код |
| iblockId\* | `int` | Задает идентификатор инфоблока, из настроек которого берутся правила |
| options | `array` | Задает переопределения настроек. По умолчанию — пустой массив |

### Ключи параметра options {#options}

| Ключ | Описание |
| --- | --- |
| `LANGUAGE_ID` | Задает язык транслитерации. Нужен, когда сайты инфоблока используют разные языки |
| `TRANS_LEN` | Задает максимальную длину кода |
| `TRANS_CASE` | Задает регистр, `L` — нижний, `U` — верхний |
| `TRANS_SPACE` | Задает замену пробелов |
| `TRANS_OTHER` | Задает замену остальных символов |
| `TRANS_EAT` | Значение `Y` удаляет повторяющиеся замены |

## Возвращаемое значение

Метод возвращает строку с символьным кодом.

Метод возвращает `null`, если название пустое, идентификатор инфоблока не положительный, инфоблок не найден, транслитерация выключена, включен внешний сервис транслитерации или не удалось определить язык инфоблока.

## Особенности

- Уникальность кода не проверяется. Одинаковые названия дают одинаковые коды, для проверки занятости используют [isExistsMnemonicCode](is-exists-mnemonic-code.md), а готовый свободный код дает [createMnemonicCode](create-mnemonic-code.md).

- Транслитерация работает только при включенной настройке `TRANSLITERATION` и выключенном внешнем сервисе, то есть при `USE_GOOGLE` равном `N`. В остальных случаях метод возвращает `null`.

- Язык транслитерации метод берет из сайтов инфоблока. Если сайты инфоблока используют разные языки, язык не определен и метод возвращает `null`. В этом случае передайте `LANGUAGE_ID` в параметре `options`.

- Значения из `options` перекрывают настройки поля `SECTION_CODE` инфоблока, кроме `TRANSLITERATION` и `USE_GOOGLE`. Эти две настройки метод проверяет до слияния с `options`, поэтому через `options` транслитерацию не включить и внешний сервис не переключить.

- Метод не записывает код в раздел. Значение передают в поле `CODE` метода [Add](add.md) или [Update](update.md).

## Примеры

Пример создает временный инфоблок с включенной транслитерацией и строит код из названия. Для пустого названия метод возвращает `null`.

```php
<?php
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$iblock = new CIBlock();
$iblockId = (int)$iblock->Add([
    'NAME' => 'Демонстрационный инфоблок',
    'CODE' => 'demo_sections_mnemonic',
    'IBLOCK_TYPE_ID' => 'news',
    'SITE_ID' => 's1',
    'WORKFLOW' => 'N',
    'FIELDS' => [
        'SECTION_CODE' => [
            'DEFAULT_VALUE' => [
                'TRANSLITERATION' => 'Y',
                'TRANS_LEN' => 100,
                'TRANS_CASE' => 'L',
                'TRANS_SPACE' => '-',
                'TRANS_OTHER' => '-',
                'TRANS_EAT' => 'Y',
                'USE_GOOGLE' => 'N',
                'UNIQUE' => 'N',
            ],
        ],
    ],
]);

if ($iblockId <= 0)
{
    throw new RuntimeException('Не удалось создать инфоблок: ' . $iblock->getLastError());
}

try
{
    $section = new CIBlockSection();

    echo $section->generateMnemonicCode('Летние кроссовки', $iblockId), PHP_EOL;

    var_dump($section->generateMnemonicCode('', $iblockId));
}
finally
{
    CIBlock::Delete($iblockId);
}
```

Код выведет:

```text
letnie-krossovki
NULL
```

## Смотрите также

- [Создать символьный код с проверкой уникальности](create-mnemonic-code.md)
- [Проверить символьный код на занятость](is-exists-mnemonic-code.md)
