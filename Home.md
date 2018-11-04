
## Installation
Depending on whether you're running from a pre-compiled download or building from source, you'll have to follow the [Build](https://github.com/countervandalism/CVNBot#build) procedure first. If you built from source, the bot directory is in `src/CVNBot/bin/Debug`. Be sure to copy `CVNBot.exe.config` and  `CVNBot-sample.ini` from `src` as well.

1. Extract the files to a directory on your computer named after the bot (ie. `/home/cvn/bots/MyRCbot`)
1. Copy `CVNBot-sample.ini` to `CVNBot.ini`
1. Edit `CVNBot.ini`: Set at least `botnick`, `botpass` (NickServ login) and `restartarg` (mono + full path to the .exe file)
1. For personal use, chmod the files 644 (except the .exe file 755, and the ini file 600). For organisation use (e.g. Countervandalism Network), chmod the files 664 (except the .exe 775, and the ini file 660). For organisation use, also make sure the files are all owned by the correct group (e.g. `cvn.cvnservice`)
1. You can now start the start the bot by running `mono CVNBot.exe` from the `MyRCbot` directory.<br/>The bot will join the specified `feedchannel` on `chat.freenode.net` (by default: `#cvn-sandbox`).

## Upgrade
* [Build](https://github.com/countervandalism/CVNBot#build) from source.
* Enter `src/CVNBot/bin/Debug`.
* Copy `CVNBot.exe.config` to `src/CVNBot/bin/Debug`.
* Remove `src/CVNBot/bin/Debug/Projects.xml` (to avoid overwriting the existing one later)
* For personal use, chmod the files 644 (except the .exe file 755). For organisation use (e.g. Countervandalism Network), chmod the files 664 (except the .exe 775), and make sure all files are owned by the correct group (e.g. `chgrp cvn.cvnservice *`)
* Make sure the bot is not running (`Botname quit` on IRC).
* Copy all files to the target bot directory.
* Restart the bot (or let it restart automatically if using [stillalive](https://github.com/countervandalism/stillalive)).