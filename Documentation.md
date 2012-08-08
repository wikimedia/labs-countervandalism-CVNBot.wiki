**CVNBot** (previously known as **SWMTBot**) is an irc bot written in [C#](//en.wikipedia.org/wiki/C_Sharp_(programming_language) designed for use in networked or multiwiki channels. Features include dynamic loading and unloading of wikis and channels, a central configuration file and database, global lists, auto-broadcast of global changes to all other instances, and detection of page blanking and replacement using automated MediaWiki summaries. Although the thresholds and events can be configured per-bot, per-channel event configuration is not possible.

## Lists
All global lists are automatically synchronized across the bots in the network (through the broadcast channel). Local lists are stored in the local database only. There is a global article watchlist for all wikis, and one for each one; you can add/delete/show items on the global list by leaving out the "`p=`" parameter (see the command lists below for more information).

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

## Commands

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
  <th>count</th>
  <td>Finds out how many wikis each bot monitors, and each bot's version. You can issue this command to any networked bot to receive the same results</td>
  <td><code>SampleBot count</code></td>
 </tr>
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
  <th>help</th>
  <td>Link to this documentation page.</td>
  <td><code>SampleBot help</code></td>
 </tr>
</tbody>
</table>

### List commands

### Control commands

<span id="configuration"></span>
## Configuration