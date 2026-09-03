

# Newest Updates
```diff
+ Fixed music node not refreshing/auto reconnecting

- # Premium
+ Added more premium options such as
+ ,changepvmimage (attachment) changes the voice master top right embed image to custom image.
+ ,24/7 (,24/7 (voice channel id) makes the bot join that vc for ever unless vc is deleted.
+ ,transcriptcolor (hex 1, hex 2) changes the treanscripts colour
+ ,changebio (Changes the bots bio)
+ ,bioreset (resets bots bio)

- # Improvements
+ Logs are now cached for 2 weeks before deletion.
+ Music node works 24/7 without any issues
```


# Old Updates

# **General**
- Autorole commands
- Default embed color (`embed <hex>`)
- Added translate
- Added donate
- Added inviteinfo
- Added boosters / boosters lost
- Added roles
- Added reactionhistory / reactionsnipe / editsnipe
- added so you can only block discord invites with ,antiinvite
- added ,a <for ,afk>
- Fixed giveaways not addding
- Added the api for website
- Added Shards (search ur discord sever id to see what shard your on and the ping of the shard)
- Added bitcoin, ethereum, ripple, monero, solana
- Added roblox
- Fixed Logs *(wasn't sending, embed was fully broken — fixed)*
- Added antilink
- Added antispam
- Added jail
- Added nuke
- Added purge
- Added music commands
- Added warn
- Added ban
- Added unban
- Added timeout
- Added untimeout
- Fixed Logs logs
- Added AntiNuke
- Added emotes (kiss, hug, etc.)
- Added avatar
- Added botinfo
- Added cs / s
- Added invites (shows all server invites)
- Added serverinfo
- Added voicemaster
- Added giveaways
- Added giveaway blacklist
- Added tickets (ticket)
- Added prefix / prefix self / prefix set / prefix remove
- Added boosterrole (color, list, remove, link, limit, icon, award, base, rename, dominant, random, cleanup, filter, share, etc.)
- Added levels (messagemode, leaderboard, setrate, sync, reset, unlock, lock, remove, cleanup, message, config, list, stackroles, ignore, messages, add, roles, update)
- Added setxp / removexp / setlevel
- Added log (add, remove, color, color list, ignore, ignore list)
- Added counter (add, remove, list, set)
- Added Better api connection (So the api doesnt bug out no more)
- Added Dropdown menus for Server, Utitilty, Automation, Protection, tickets, and config
- Added Componetsv2-Normal embed types (embed editor)
- Added hangman, quote, Dice, Marry, Divorce, Support, 
- Added softban, Roleinfo, member count, nick (nickname), blackjack
- Added verifycation (website and command)
- Added Join age and account age
- Added Grammer and summerize
- Added Remind ME
- Added Profiles (,profile <user> shows badges, etc)
- Added ,PP 
- Added ,filter <word> adds to automod
- Added ,firstmessage <word> if a channel gets nuked/create it will display First or the word you set it as 
- Added more features to the Dashboard

---

# All Commands

## Moderation
- autonuke <time|stop|remaining>
- add <@user>
- antiinvite <setup|disable|whitelist|unwhitelist>
- antilink <setup|disable|whitelist>
- antispam <setup|disable|whitelist>
- autorole <enable|disable|set>
- autoresponder <add|remove|update|list|variables|role>
- ban <@user> [reason]
- close
- delete
- emoji <steal|stealmany|removemany|list>
- giveaway <duration> <winners> <prize>
- giveaway reroll <messageId>
- giveawayblacklist <@user>
- giveawayunblacklist <@user>
- jail <@user> [reason]
- jailrole <@role>
- kick <@user> [reason]
- lock [#channel]
- unlock [#channel]
- invoke <timeout|ban|unjail|warn> <message|dm> <text|view>
- logs <add|remove|list>
- nuke
- panel
- purge <1-1000>
- remove <@user>
- role <@user> <@role>
- ticket <addcategory|removecategory|ticketlogs|transcriptlogs|pingrole|blacklist|unblacklist|rename|list>
- timeout <@user> <duration> [reason]
- untimeout <@user> [reason]
- transcript
- unban <userId> [reason]
- unjail <@user>
- vanity <set|award|message|image|pinguser|view>
- warn <@user> [reason]
- warn list <@user>
- warn remove <@user> <id>
- warnings <@user>
- embed create {...}

---

## Anti-Nuke
- antinuke
- antinuke enable
- antinuke disable
- antinuke action <ban|kick|removeRoles>
- antinuke threshold <action> <limit>
- antinuke whitelist <@user>
- antinuke logchannel <#channel>

---

## Community
- 8ball <question>
- alias <add|remove|reset|list|removeall|view>
- avatar [@user]
- badge <tag|channel|role|message|sync>
- bitcoin
- botinvite <bot id>
- bots
- blacktea
- boosters
- boosters lost
- botinfo
- calculator <expression>
- choose <choice1> <choice2> ...
- clearnames
- clearsnipe
- counter <set|remove|reset>
- donate
- editsnipe [index]
- embedcolor 
- ethereum
- ethereumgas
- help
- inrole <role>
- inviteinfo <code>
- invites [@user]
- language [lang]
- guildnames
- github <user>
- levels [@user]
- levels messagemode <channel|dm|none>
- levels leaderboard
- levels leaderboard rename <title>
- levels setrate <multiplier>
- levels sync
- levels reset
- levels unlock
- levels lock
- levels remove <rank>
- levels cleanup
- levels message <text>
- levels message view
- levels config
- levels list
- levels stackroles <on|off>
- levels ignore <#channel|@role>
- levels messages <on|off>
- levels add <@role> <rank>
- levels roles
- levels update <@role> <rank>
- levelsenable
- levelsdisable
- litecoin
- logs <add|remove|list>
- monero
- members
- names [@user]
- ocr
- ownerinfo
- poll <seconds> <question>
- prefix
- prefix set <prefix>
- prefix reset
- reactionhistory <message link>
- reactionsnipe
- remindme <time> <text>
- removexp <@user> <amount>
- roblox <username>
- roles
- rps <rock|paper|scissors>
- serverinfo
- setlevel <@user> <level>
- setxp <@user> <amount>
- ship <@user1> <@user2>
- snipe [index]
- solana
- timezone [set|remove] [timezone]
- translate [lang] <text>
- userinfo [@user]
- updates
- vcpermit <@user>
- voicemaster <setup|interface|lock|unlock|limit|rename|claim|reject|unreject>
- voicestats [@user]
- webhook <create|list|send|edit|delete|lock|unlock>
- welcome <enable|disable|image|text>
- goodbye <enable|disable|image|text>
- stickymessage <add|remove|list|view>
- customize <banner|bio|avatar>

---

## Fun / Social
- afk [reason]
- angry [@user]
- baka [@user]
- bite [@user]
- cry [@user]
- cuddle [@user]
- dance
- facepalm
- feed [@user]
- handhold [@user]
- handshake [@user]
- highfive [@user]
- hug [@user]
- kiss [@user]
- laugh
- pat [@user]
- peck [@user]
- poke [@user]
- pout
- punch [@user]
- slap [@user]
- stare [@user]
- thumbsup
- tickle [@user]
- wave
- wink
- yeet [@user]

---

## Misc
- rate <something>
- pp [@user]
- antighost ping

---

## Vanity
- vanity set <text> <@role>
- vanity award <channelId>
- vanity message <text>
- vanity image <bot|server>
- vanity pinguser <enable|disable>
- vanity view

---

## Crypto
- bitcoin
- ethereum
- litecoin
- monero
- solana
- ethereumgas

---

## Booster Roles
- boosterrole create <color> [name]
- boosterrole delete
- boosterrole color <hex>
- boosterrole name <name>
- boosterrole info

---

## Logs
- logs add <#channel> <type>
- logs remove <type>
- logs list

---

## Counters
- counter set <#channel>
- counter remove
- counter reset

---

## Tickets
- panel
- ticket addcategory <categoryId> <name>
- ticket removecategory <categoryId>
- ticket ticketlogs <#channel>
- ticket transcriptlogs <#channel>
- ticket pingrole <@role>
- ticket blacklist <@user>
- ticket unblacklist <@user>
- ticket rename <name>
- ticket list
- add <@user>
- remove <@user>
- close
- delete
- transcript
