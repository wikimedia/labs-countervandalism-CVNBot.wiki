
## Installation

1. Compile the code and build the executable for `Release` configuration (not `Debug`), by running the following command:

   `msbuild src/CVNBot.sln /p:Configuration=Release`

    This command creates files in the output directory at `src/CVNBot/bin/Release`. (See also [Build](https://github.com/countervandalism/CVNBot#build).)
1.  Create a directory for your bot, and move the contents of `src/CVNBot/bin/Release` to it.
1. Edit `CVNBot.ini`: Set at least `botnick`, `botpass` (NickServ login) and `restartarg` (mono + full path to the .exe file)
1. For personal use, chmod the files 644 (except the .exe file 755, and the ini file 600). For organisation use (e.g. Countervandalism Network), chmod the files 664 (except the .exe 775, and the ini file 660). For organisation use, also make sure the files are all owned by the correct group (e.g. `cvn.cvnservice`)
1. You can now start the start the bot by running `mono CVNBot.exe` from the `MyRCbot` directory.<br/>The bot will join the specified `feedchannel` on `chat.freenode.net` (by default: `#cvn-sandbox`).

## Upgrade
* [Build](https://github.com/countervandalism/CVNBot#build) from source.
* Enter `src/CVNBot/bin/Release`.
* Remove `src/CVNBot/bin/Release/Projects.xml` (to avoid overwriting the existing one later)
* For personal use, chmod the files 644 (except the .exe file 755). For organisation use (e.g. Countervandalism Network), chmod the files 664 (except the .exe 775), and make sure all files are owned by the correct group (e.g. `chgrp cvn.cvnservice *`)
* Make sure the bot is not running (`Botname quit` on IRC).
* Copy all remaining files in `src/CVNBot/bin/Release` to your existing bot directory.
* Restart the bot (or let it restart automatically if using [stillalive](https://github.com/countervandalism/stillalive)).