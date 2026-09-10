Since v1.11 logging can be enabled. This may be usefull if you have any problem and want to [get help](https://github.com/artem78/AutoScreenshot/issues/new?template=bug_report.md).

To start logging just enable it in the main menu and restart the program.

![alt](https://i.ibb.co/Q3fPWt8X/2026-09-10-11-57-02.png)

Or just add to your `config.ini` file line `Logging=1` to `[main]` section.

```ini
[main]
....
Logging=1
```

You can found both `config.ini` and `log.txt` files in:
- **Portable version** - the same directory where executable located
- **Installed version**
  - **On Windows** - `C:/Users/<UserName>/AppData/Local/AutoScreenshot/`
  - **On Linux** - `/home/<UserName>/.config/AutoScreenshot/`