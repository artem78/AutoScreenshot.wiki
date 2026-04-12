# Overview

You can create translation for your language by make copy of existing file (english or other). See the information below about data structure.

# Specification

Translation files located in [lang](https://github.com/artem78/AutoScreenshot/tree/master/lang) dir. Each language in separate ini-file. In general filename may be any, but I recommend to use two-letter [ISO 639-1 code](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) (for example: ru.ini, en.ini, uk.ini). Used format is simple key=value. File must contains 2 sections: `info` and `translation`. `info` contains information about this language and it\`s author. `translations` contains localized strings themselve. Complete file example:
```ini
[info]
LangCode=ru
LangName=Russian
LangNativeName=Русский
AlternativeFor=be,uk
Author=John Doe

[translation]
Language=Язык
OutputDirectory=Папка для сохранения
SelectOutputDirectory=Выберите папку для сохранения
OpenDirectory=Открыть папку
```

Fields in `info` section:
- `LangCode` — [ISO 639-1](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) language code (2 letters) **(mandatory)**
- `LangName` — Language name in English **(mandatory)** 
- `LangNativeName` — Local language name *(not mandatory, but desirable)*
- `AlternativeFor` — List of ISO 639-1 codes separated by comma. Program tries to use strings from this language for incomplete translations (or from English as fallback). Also it used at program first run when there is no configuration file yet and program try to get system language. If there is no localization for system language found, but it mentioned in `AlternativeFor` field in any other language, alternative language will be used. (In the file example above, russian language (ru) will be used as alternative for belorussian (be) and ukrainian (uk)) *(not mandatory)*
- `Author` — Translator(s) name, will be shown in About window *(not mandatory)*

Not mandatory fields may be skipped or contains empty values.

Files must be encoded in UTF-8 without BOM *(up to 1.8 release Unicode was used)*. Line endings is CR+LF (Windows style). Quotes over values is not needed. Example:
```ini
OpenDirectory="Открыть папку"     ;Wrong !!!
OpenDirectory=Открыть папку       ;Good
```

Files may contains comments started from new line and begining with semicolon `;`. Examples:
```ini
;It is a comment
Language=Язык
OutputDirectory=Папка для сохранения
```

It\`s allowed to use line breaks and tabs (`\r`, `\n`, `\t`).
```ini
StringID=This is an example\r\nof multiline\r\nstring with\r\n\ttabulation
```

This string will looks as:
```
This is an example
of multiline
string with
	tabulation
```

# Key names in "Hotkeys" dialogs

![](https://i.ibb.co/bj8h4PT8/2026-04-10-14-31-54.png)

All key names may be translated if necessary. You should add to lang/*.ini file strings like
```
Key<IDENTIFIER>=Key name
```

Where `<IDENTIFIER>` — Alt/Ctrl/Shift or value from [this table](https://gist.github.com/artem78/fa5a72b570130e5ef78d14d6b4943d05#file-laz_key_ids-md) (second column)

Sample:
```ini
; === Key names ===
KeyAlt=Альт
KeyCtrl=Контрл
KeyShift=Шифт

KeyDel=Удалить
KeyLeft=Стрелка влево
KeyRight=Стрелка вправо
KeyUp=Стрелка вверх
KeyDown=Стрелка вниз

KeyNumPlus=+ (цифр. клавиша)
KeyNum3=3 (цифр. клавиша)
```

There is no need to translate ALL possible keys. If any key has no translation, default value will be used automatically.

See this as example - https://github.com/artem78/AutoScreenshot/blob/44e08f9eab5985e640da717834afae4dd0389f5d/lang/it.ini#L108-L165