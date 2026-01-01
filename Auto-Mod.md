# Rundown
The automod features are created to "set it & forget it". There are no warns or strikes. Moderation actions are instant and final. Punish first, then undo the punishment or escalate it later.

# Rationale
The bot is acting on the impression that users who are using blacklisted words, know fully that those words are not allowed (assuming the server has good rules). 
Why go through the trouble of warning someone when they already know that their actions are wrong? Hence, the "On Sight" lists.


# On Sight
There are three lists that the bot maintains: Ban-On-Sight (BOS), Mute-On-Sight (MOS), and Delete-On-Sight (DOS). Whenever the bot detects one of the words in any list (either in a message sent, a nickname / username change. or a message edit), the bot punishes the user appropriately. `BOS` and `MOS` scan messages and usernames / nicks. However, `DOS` only manages messages sent.

`BOS`always takes priority over `MOS`. If the user is not banned, then `MOS` takes over, and then the message is checked by `DOS` if it needs to be deleted.

### Triggers
* Message Send
* Message Update
* User Join
* User Update Nickname
* User Update Username

**Warning:** The `User Update Username` trigger loops through all guilds to search for the user, and scans the name in each server. Issues may arise if permissions are different across servers.

### DOS and MOS
You may want to delete a message and then mute the user. `DOS` and `MOS` can be combines and synced with the `sync` command, which bypasses the tedium of ensuring that both lists contain the same words. Automatic syncing may be considered in the future.

### Scanning Exceptions
Users privileged to use the bot as well as other bot accounts are not scanned by __any__ of the "On Sight" lists.

### On Adding and Removing Words
Each on-sight command accepts one or more words in the command. If you wanted to add / remove a bunch of words all at once, you can send them by spacing them with commas, or just plain spaces.

## Ban On Sight
Only the bot owner + any additional co-owners are able to edit the ban on sight features.
There is a confirmation dialogue when you add new entries to ensure that you are okay with instantly banning users with the words in their username or messages.

    .bos very nasty words here

You can remove from the list by using `rmbos` instead of `bos` in your command.

## Mute On Sight
If the muted role is not set in the bot, the mute will fail. Please set the muted role with `.setMutedRole @roleHere`

Anyone privileged to use the bot can edit the `MOS` list.

## Delete On Sight
The message deleted will be logged in the audit channel.

Anyone privileged to use the bot can edit the `DOS` list.

## Whitelisting Channels
Channels can be whitelisted and ignored by the On-Sight automod by using the `whitelistChannel` command

    .wlChannel #moderators #verified-members

You may also remove whitelisted channels with the `blacklistChannel` command.

    .blChannel #verified-members

**Warning!**

Ensure that the members who have access to the whitelisted channel are verified or trusted in some way. If you whitelist a public facing channel bad stuff might happen!


# Dehoist
Every time someone joins, or changes their username/nickname, the name is scanned for any hoist characters at the beginning and at the end. It isn't necessary to remove hoist characters at the end, but it's my personal opinion that `filthyHoister` looks much better than `filthyHoister!!!!^`.

Dehoist Unicode decimal values (inclusive) are as follows:
* 33 - 64 (ascii digits and punctuation)
* 91 - 96 (ascii punctuation)
* 123 - 126 (ascii punctuation)

# Normalize
Every time someone joins, or changes their username/nickname, the name is scanned for any unmentionable characters (on latin based keyboard) and converted to a similar character. The conversion will happen if the username/nick is a Unicode string similar `𝓽𝓸 𝓽𝓱𝓲𝓼`, which is unfortunately all too common on discord. 

This bot was primarily made to manage English based servers, so edits will have to be made to accommodate other scripts like Arabic or Cyrillic.

## Special Behavior
If the username has been cleaned and/or dehoisted and the resulting string is empty, Kovacs will resort to a fallback string specified in the `fallbackName` section of the config.

# Janitor
Whenever a user leaves the server, Kovacs will scan through the invite list and delete any invites created by the user. This is helpful if you wish to clean up after someone is banned, stop a raid by a person, or tie up any loose ends. 

Bot Accounts are not exempt from this feature.

# Invites
Any message that contains an invite is automatically deleted. If someone changes their nickname to an invite and/or their username is a discord invite, the nickname is set to the name specified in the `inviteName` portion of the config.

## Whitelisting
Invites can be whitelisted and ignored by the Anti-Invite automod by using the `whitelistinvite` command

    .wlInvite https://discord.gg/discord-testers

You may also remove whitelisted invites with the `blacklistInvite` command.

    .blInvite https://discord.gg/discord-testers

### Special Behavior
If the `inviteName` entry is set to `kick` or `ban`, instead of changing the name (in the event of a username trigger), or just silently deleting the message, the user is punished respectively. 

# Duplicates
Anytime a user sends N duplicate messages in a single minute, they are automatically given the muted role specified in the config.  N is defined in the `duplicateThreshold` section of the config. 

This feature could lead into more advanced raid protection, but that is not a problem that I wish to tackle right now.
