---
title: FileInput — поле выбора файлов
description: 'Класс Bitrix\Main\UI\FileInput строит поле выбора файлов для формы: показывает сохраненные файлы и принимает новые.'
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\UI`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `FileInput` строит поле выбора файлов для формы административного раздела. Поле показывает уже сохраненные файлы, принимает новые перетаскиванием и передает их данные в форму.

Настройки поля принимает [конструктор](construct.md) или метод [createInstance](create-instance.md), HTML возвращает метод [show](show.md).

Класс не сохраняет файлы. Сохраните их методом `CFile::SaveFile` в коде, который обрабатывает форму.

Для формы в публичной части используйте компонент `bitrix:main.file.input`. Он описан в статье [Загрузка файлов Uploader](../../../../ui/uploader.md#show-upload-field).

Подробнее о поле и обработке формы — в статье [Поле выбора файлов FileInput](../../../../ui/file-input.md).

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает поле по массиву настроек | |
| [createInstance](create-instance.md) | Создает поле и возвращает объект для цепочки вызовов | |
| [show](show.md) | Возвращает HTML поля с уже сохраненными файлами | |

## Константы {#constants}

Константы задают разрешенные файлы в настройке `allowUpload`.

| Константа | Значение | Описание |
| --- | --- | --- |
| `FileInput::UPLOAD_ANY_FILES` | `A` | Любые файлы |
| `FileInput::UPLOAD_IMAGES` | `I` | Только изображения |
| `FileInput::UPLOAD_EXTENTION_LIST` | `F` | Только файлы с расширением из `allowUploadExt` |

## Смотрите также

- [Поле выбора файлов FileInput](../../../../ui/file-input.md)
- [Uploader](../uploader/uploader/index.md)
- [FileInputUtility](../file-input-utility/index.md)
