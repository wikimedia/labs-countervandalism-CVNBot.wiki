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
 </tr>
</thead>
<tbody>
 <tr>
  <th>status</th>
  <td>When the last message was received from the source.<br/>
  <code>SampleBot status</code></td>
 </tr>
 <tr>
  <th>config<br/>settings<br/>version</th>
  <td>Version of the bot and the currently loaded configuration (2 lines).<br/><code>SampleBot config</code></td>
 </tr>
 <tr>
  <th>bleep <em>wikiname</em></th>
  <td>Finds out which bot monitors a particular project. You can issue this command to any networked bot to receive the same results.<br/>
  <code>SampleBot bleep en.wikipedia</code></td>
 </tr>
 <tr>
  <th>count</th>
  <td>Finds out how many wikis each bot monitors, and each bot's version. You can issue this command to any networked bot to receive the same results.<br/>
  <code>SampleBot count</code></td>
 </tr>
 <tr>
  <th>list</th>
  <td>Returns a list of all currently monitored wikis.<br/>
  <code>SampleBot list</code></td>
 </tr>
 <tr>
  <th>help</th>
  <td>Link to this documentation page.<br/>
  <code>SampleBot help</code></td>
 </tr>
</tbody>
</table>

### List commands
<table>
<thead>
 <tr>
  <th>Command</th>
  <th>Description</th>
 </tr>
</thead>
<tbody>
 <tr>
  <th>bl <em>action</em> <em>user</em> <em>[x=duration]</em> <em>[r=reason]</em></th>
  <td>Add (<code>add</code>), delete (<code>del</code>), or show (<code>show</code>) an item on the global blacklist.<br/>
  <code>SampleBot bl add 80.10.20.123</code><br/>
  <code>SampleBot bl del MrVandal</code><br/>
  <code>SampleBot bl add MrVandal r=Vandal on nl.wikipedia</code></td>
 </tr>
 <tr>
  <th>gl del <em>user</em></th>
  <td>Delete an item from the (global) greylist.<br/>
  <code>SampleBot gl del MrVandal</code></td>
 </tr>
 <tr>
  <th>wl <em>action</em> <em>user</em> <em>[x=duration]</em> <em>[r=reason]</em></th>
  <td>Add, delete, or show an item on the global whitelist.<br/>
  <em>Same as <code>bl</code></em></td>
 <tr>
  <th>al <em>action</em> <em>user</em> <em>p=wikiname</em> <em>[x=duration]</em> <em>[r=reason]</em></th>
  <td>Add, delete, or show an item on the admin list for a particular wiki.<br/>
  <code>SampleBot al add MrGood p=en.wikipedia</code></td>
 </tr>
 <tr>
  <th>bots <em>action</em> <em>user</em> <em>p=wikiname</em> <em>[x=duration]</em> <em>[r=reason]</em></th>
  <td>Add, delete, or show an item on the bot list for a particular wiki.<br/>
  <em>Same as <code>al</code></em></td>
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
 </tr>
</thead>
<tbody>
 <tr>
  <th>quit</th>
  <td>Quits the bot.<br/>
  <code>SampleBot quit</code></td>
 </tr>
 <tr>
  <th>restart</th>
  <td>Restarts the bot.<br/>
  <code>SampleBot restart</code></td>
 </tr>
 <tr>
  <th>load <em>wikiname</em> <em>[interwiki]</em></th>
  <td>Add a wiki to the monitor.<br/>
  <code>SampleBot load en.wikipedia</code><br/><code>SampleBot load meta.wikimedia m:</code><br/><code>SampleBot load nl.wikimedia nl:chapter:</code><br/><code>SampleBot load sv.wikiquote q:sv:</code></td>
 </tr>
 <tr>
  <th>drop <em>wikiname</em></th>
  <td>Stop monitoring a wiki.<br/>
  <code>SampleBot drop en.wikipedia</code></td>
 </tr>
 <tr>
  <th>purge <em>wikiname</em></th>
  <td>Removes all user list information in the database pertaining to this wiki.<br/>
  <code>SampleBot purge en.wikipedia</code></td>
 </tr>
 <tr>
  <th>msgs</th>
  <td>Rebuilds message cache from the Console.msgs file. Only necessary when the file has changed. This automatically hapends on restart, so only use it if the messages file has changed while the bot is running without, and want the bot to start using the new version without restarting it.<br/>
  <code>SampleBot msgs</code></td>
 </tr>
 <tr>
  <th>reload <em>wikiname</em></th>
  <td>Rebuilds wiki cache from the wiki over HTTP. Use this if any of the log entry message templates have changed (either by MediaWiki software update or due to a local override by the wiki administrators).<br/>
  <code>SampleBot reload en.wikipedia</code></td>
 </tr>
 <tr>
  <th>batchreload</th>
  <td><br/>
  <code>SampleBot batchreload</code></td>
 </tr>
 <tr>
  <th>getadmins <em>wikiname</em></th>
  <td><br/>
  <code>SampleBot getadmins en.wikipedia</code></td>
 </tr>
 <tr>
  <th>getbots <em>wikiname</em></th>
  <td><br/>
  <code>SampleBot getbots en.wikipedia</code></td>
 </tr>
 <tr>
  <th>batchgetusers</th>
  <td><br/>
  <code>SampleBot batchgetusers</code></td>
 </tr>
 <tr>
</tbody>
</table>

<span id="configuration"></span>
## Configuration

<span id="install"></span><span id="upgrade"></span>
## Installation
See [docs/install: Install and Upgrade](https://github.com/countervandalism/CVNBot/blob/master/docs/install.md).