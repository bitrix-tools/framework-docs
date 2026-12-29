---
title: Создать символьный код с проверкой CIBlockSection::createMnemonicCode
description: 'Метод CIBlockSection::createMnemonicCode создает символьный код раздела и при включенной уникальности добавляет суффикс к занятому коду. Принимает массив с NAME, IBLOCK_ID и ID.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Метод `CIBlockSection::createMnemonicCode` создает символьный код раздела с проверкой занятости. Если код уже занят, добавляет суффикс.

Сигнатура метода в классе `CIBlockSection`:

```php
public function createMnemonicCode(
    array $section,
    array $options = []
): ?string
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| section\* | `array` | Задает поля раздела. Обязательны `NAME` и `IBLOCK_ID`, поле `ID` исключает текущий раздел из проверки занятости |
| options | `array` | Задает переопределения настроек. Ключи совпадают с [ключами generateMnemonicCode](generate-mnemonic-code.md#options), дополнительно поддерживаются `CHECK_UNIQUE` и `CHECK_SIMILAR` |

### Дополнительные ключи options {#unique-options}

| Ключ | Описание |
| --- | --- |
| `CHECK_UNIQUE` | Значение `Y` включает проверку занятости, даже если в настройках поля `SECTION_CODE` она выключена |
| `CHECK_SIMILAR` | Значение `Y` возвращает `null`, если новый код занят другим разделом, а код текущего раздела начинается с этого же кода. Работает, только когда в массиве раздела передан `ID` |

## Возвращаемое значение

Метод возвращает строку с символьным кодом.

Если код занят и проверка включена, метод добавляет к коду `_1`, `_2` и так далее до первого свободного значения.

Метод возвращает `null`, если название или идентификатор инфоблока не заданы, если [generateMnemonicCode](generate-mnemonic-code.md) вернул `null` или если сработала проверка похожих кодов.

## Особенности

- Проверка занятости работает, когда включена настройка `UNIQUE` поля `SECTION_CODE` или передан ключ `'CHECK_UNIQUE' => 'Y'`.

- Ключ `CHECK_SIMILAR` срабатывает, только если новый код занят другим разделом, а код текущего раздела начинается с этой же строки. Коды с таким началом метод ищет в том же инфоблоке. Для этой проверки в массиве раздела нужен `ID`: без него текущий раздел в выборку не попадает и проверка не сработает.

- Поле `ID` в массиве раздела нужно при изменении существующего раздела. Без него собственный код раздела считается занятым и получит суффикс.

- Метод не записывает код в раздел. Значение передают в поле `CODE` метода [Add](add.md) или [Update](update.md).

- Если транслитерация у инфоблока выключена, метод вернет `null`.

## Примеры

Пример создает временный инфоблок с включенной уникальностью кодов. Первый раздел получает код без суффикса, второй с тем же названием — код с суффиксом.

```php
<?php
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$iblock = new CIBlock();
$iblockId = (int)$iblock->Add([
    'NAME' => 'Демонстрационный инфоблок',
    'CODE' => 'demo_sections_create_mnemonic',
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
                'UNIQUE' => 'Y',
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

    $sectionId = $section->Add([
        'NAME' => 'Летние кроссовки',
        'IBLOCK_ID' => $iblockId,
        'CODE' => $section->createMnemonicCode([
            'NAME' => 'Летние кроссовки',
            'IBLOCK_ID' => $iblockId,
        ]),
    ]);

    $row = CIBlockSection::GetList(
        [],
        ['ID' => $sectionId, 'CHECK_PERMISSIONS' => 'N']
    )->Fetch();
    echo 'Код первого раздела: ', $row['CODE'], PHP_EOL;

    echo 'Код второго раздела: ', $section->createMnemonicCode([
        'NAME' => 'Летние кроссовки',
        'IBLOCK_ID' => $iblockId,
    ]), PHP_EOL;
}
finally
{
    CIBlock::Delete($iblockId);
}
```

Код выведет:

```text
Код первого раздела: letnie-krossovki
Код второго раздела: letnie-krossovki_1
```

## Смотрите также

- [Сгенерировать символьный код](generate-mnemonic-code.md)
- [Проверить символьный код на занятость](is-exists-mnemonic-code.md)
