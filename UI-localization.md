# Technical details
Translations files are located in [lang](https://github.com/artem78/AutoScreenshot/tree/master/lang) dir. Each language in separate ini-file with language code (ex.: ru.ini, en.ini). Used format is simple key=value. File must contains `[translation]` section. File example:
```ini
[translation]
Language=Язык
OutputDirectory=Папка для сохранения
SelectOutputDirectory=Выберите папку для сохранения
OpenDirectory=Открыть папку
```

Files must be encoded in Unicode (UCS2-LE with BOM). Line endings is CR+LF (Windows style). Quotes over values is not needed. Example:
```ini
OpenDirectory="Открыть папку" ;Wrong !!!
OpenDirectory=Открыть папку ;Good
```

Files may contains comments with semicolon (`;`). Examples:
```ini
;It is a comment
Language=Язык
OutputDirectory=Папка для сохранения ;It is also a comment
```

It\`s allowed to use line breaks and tabs (`\r`, `\n`, `\t`).
```ini
StingID=This is an example\r\nof multiline\r\nstring with\r\n\ttabulation
```

This message will looks as:
```
This is an example
of multiline
string with
	tabulation
```