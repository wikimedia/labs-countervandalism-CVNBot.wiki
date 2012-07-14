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

### List commands

### Control commands

<span id="configuration"></span>
## Configuration