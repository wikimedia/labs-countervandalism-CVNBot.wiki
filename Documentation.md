**CVNBot** (previously known as **SWMTBot**) is an irc bot written in [C#](https://en.wikipedia.org/wiki/C_Sharp_(programming_language)) designed for use in networked or multiwiki channels. Features include dynamic loading and unloading of wikis and channels, a central configuration file and database, global lists, auto-broadcast of global changes to all other instances, and detection of page blanking and replacement using automated MediaWiki summaries. Although the thresholds and events can be configured per-bot, per-channel event configuration is not possible.

## Lists
All global lists are automatically synchronised across the bots in the network (through the broadcast channel). Local lists are stored in the local database only. There is a global article watchlist for all wikis, and one for each one; you can add/delete/show items on the global list by leaving out the "`p=`" parameter (see the command lists below for more information).

### Global
* Bad new usernames (BNU)
* Bad new article titles (BNA)
* Bad edit summaries (BES)
* User whitelist (WL)
* User blacklist (BL)
* User greylist (GL)
* Global article watchlist (CVP)

### Local
* Lists of admins (AL)
* Lists of bots (BOTS)
* Article watchlists (CVP)

<span id="commands"></span>
## Commands
Only voiced users (aka `+`) can use these commands, with the exception of control commands which are restricted to operators only (aka `@`).

### Info commands
<table>
<thead>
 <tr>
  <th>Command</th>
  <th>Description</th>
  <th>Example</th>
 </tr>
</thead>
<tbody>
 <tr>
  <th>status</th>
  <td>When the last message was received from the source.</td>
  <td><code>SampleBot status</code></td>
 </tr>
 <tr>
  <th>config<br/>settings<br/>version</th>
  <td>Version of the bot and the currently loaded configuration (2 lines).</td>
  <td><code>SampleBot config</code></td>
 </tr>
 <tr>
  <th>bleep&nbsp;<em>wikiname</em></th>
  <td>Finds out which bot monitors a particular project. You can issue this command to any networked bot to receive the same results.</td>
  <td><code>SampleBot bleep en.wikipedia</code></td>
 </tr>
 <tr>
  <th>count</th>
  <td>Finds out how many wikis each bot monitors, and each bot's version. You can issue this command to any networked bot to receive the same results.</td>
  <td><code>SampleBot count</code></td>
 </tr>
 <tr>
  <th>list</th>
  <td>Returns a list of all currently monitored wikis.</td>
  <td><code>SampleBot list</code></td>
 </tr>
 <tr>
  <th>help</th>
  <td>Link to this documentation page.</td>
  <td><code>SampleBot help</code></td>
 </tr>
</tbody>
</table>

### List commands
<table>
<thead>
 <tr>
  <th>Command</th>
  <th>Description</th>
  <th>Example</th>
 </tr>
</thead>
<tbody>
 <tr>
  <th>bl&nbsp;<em>action</em>&nbsp;<em>user</em> <em>[x=duration]</em>&nbsp;<em>[r=reason]</em></th>
  <td>Add (<code>add</code>), delete (<code>del</code>), or show (<code>show</code>) an item on the global blacklist.</td>
  <td><code>SampleBot bl add 80.10.20.123</code><br/><code>SampleBot bl del MrVandal</code><br/><code>SampleBot bl add MrVandal r=Vandal on nl.wikipedia</code></td>
 </tr>
 <tr>
  <th>gl&nbsp;del&nbsp;<em>user</em></th>
  <td>Delete an item from the (global) greylist.</td>
  <td><code>SampleBot gl del MrVandal</code></td>
 </tr>
 <tr>
  <th>wl&nbsp;<em>action</em>&nbsp;<em>user</em> <em>[x=duration]</em>&nbsp;<em>[r=reason]</em></th>
  <td>Add, delete, or show an item on the global whitelist.</td>
  <td><em>Same as <code>bl</code></em></td>
 <tr>
  <th>al&nbsp;<em>action</em>&nbsp;<em>user</em>&nbsp;<em>p=wikiname</em> <em>[x=duration]</em>&nbsp;<em>[r=reason]</em></th>
  <td>Add, delete, or show an item on the admin list for a particular wiki.</td>
  <td><code>SampleBot al add MrGood p=en.wikipedia</code></td>
 </tr>
 <tr>
  <th>bots&nbsp;<em>action</em>&nbsp;<em>user</em>&nbsp;<em>p=wikiname</em> <em>[x=duration]</em>&nbsp;<em>[r=reason]</em></th>
  <td>Add, delete, or show an item on the bot list for a particular wiki.</td>
  <td><em>Same as <code>al</code></em></td>
 </tr>
</tbody>
</table>
#### Duration ####
The duration is measured in number of hours. `x=24` will make the entry active for 24 hours (1 day). In all list commands a duration value of `0` is used to indicate that the entry should be active indefinitely (until it is changed or removed). Otherwise the entry will expire (removed from the database) after the set duration.

The default duration is `0` for all lists, except for blacklist where the entries expire after a duration of 744 hours by default (31 days). 

### Control commands
<table>
<thead>
 <tr>
  <th>Command</th>
  <th>Description</th>
  <th>Example</th>
 </tr>
</thead>
<tbody>
 <tr>
  <th>quit</th>
  <td>Quits the bot.</td>
  <td><code>SampleBot quit</code></td>
 </tr>
 <tr>
  <th>restart</th>
  <td>Restarts the bot.</td>
  <td><code>SampleBot restart</code></td>
 </tr>
 <tr>
  <th>load&nbsp;<em>wikiname</em>&nbsp;<em>[interwiki]</em></th>
  <td>Add a wiki to the monitor.</td>
  <td><code>SampleBot load en.wikipedia</code><br/><code>SampleBot load meta.wikimedia m:</code><br/><code>SampleBot load nl.wikimedia nl:chapter:</code><br/><code>SampleBot&nbsp;load&nbsp;sv.wikiquote&nbsp;q:sv:</code></td>
 </tr>
 <tr>
  <th>drop&nbsp;<em>wikiname</em></th>
  <td>Removes a wiki from the monitor.</td>
  <td><code>SampleBot drop en.wikipedia</code></td>
 </tr>
 <tr>
  <th>msgs</th>
  <td>Rebuilds message cache from the Console.msgs file. Only necessary when the file has changed. This automatically hapends on restart, so only use it if the messages file has changed while the bot is running without, and want the bot to start using the new version without restarting it.</td>
  <td><code>SampleBot msgs</code></td>
 </tr>
 <tr>
  <th>reload&nbsp;<em>wikiname</em></th>
  <td>Rebuilds wiki cache from the wiki over HTTP. Use this if any of the log entry message templates have changed (either by MediaWiki software update or due to a local override by the wiki administrators).</td>
  <td><code>SampleBot reload en.wikipedia</code></td>
 </tr>
 <tr>
  <th>batchreload</th>
  <td></td>
  <td><code>SampleBot batchreload</code></td>
 </tr>
 <tr>
  <th>getadmins&nbsp;<em>wikiname</em></th>
  <td></td>
  <td><code>SampleBot getadmins en.wikipedia</code></td>
 </tr>
 <tr>
  <th>getbots&nbsp;<em>wikiname</em></th>
  <td></td>
  <td><code>SampleBot getbots en.wikipedia</code></td>
 </tr>
 <tr>
  <th>batchgetusers</th>
  <td></td>
  <td><code>SampleBot batchgetusers</code></td>
 </tr>
 <tr>
</tbody>
</table>

<span id="configuration"></span>
## Configuration

<span id="install"></span>
## Installation
Depending on whether you're running from a pre-compiled download or building from source, you'll have to follow the [Build](https://github.com/countervandalism/CVNBot#build) procedure first. If you built from source, the bot directory is in `src/CVNBot/bin/Debug`. Be sure to copy `CVNBot.exe.config` and  `CVNBot-sample.ini` from `src` as well.

1. Extract the files to a directory on your computer named after the bot (ie. `/home/cvn/bots/MyRCbot`)
1. Copy `CVNBot-sample.ini` to `CVNBot.ini`
1. Edit `CVNBot.ini`: Set at least `botnick`, `botpass` (NickServ login) and `restartarg` (mono + full path to the .exe file)
1. For personal use, chmod the files 644 (except the .exe file 755, and the ini file 600). For organisation use (e.g. Countervandalism Network), chmod the files 664 (except the .exe 775, and the ini file 660). For organisation use, also make sure the files are all owned by the correct group (e.g. `cvn.cvnservice`)
1. You can now start the start the bot by running `mono CVNBot.exe` from the `MyRCbot` directory.<br/>The bot will join the specified `feedchannel` on `irc.freenode.org` (by default: `#cvn-sandbox`).

## Upgrade
* [Build](https://github.com/countervandalism/CVNBot#build) from source.
* Enter `src/CVNBot/bin/Debug`.
* Copy `CVNBot.exe.config` to `src/CVNBot/bin/Debug`.
* Remove `src/CVNBot/bin/Debug/Projects.xml` (to avoid overwriting the existing one later)
* For personal use, chmod the files 644 (except the .exe file 755). For organisation use (e.g. Countervandalism Network), chmod the files 664 (except the .exe 775), and make sure all files are owned by the correct group (e.g. `chgrp cvn.cvnservice *`)
* Make sure the bot is not running (`Botname quit` on IRC).
* Copy all files to the target bot directory.
* Restart the bot (or let it restart automatically if using [stillalive](https://github.com/countervandalism/stillalive)).