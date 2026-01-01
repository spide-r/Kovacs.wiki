# Overview

The bot has two permission types. Whitelisted and SuperUser. 

**Super Users** are given full control over the bot. In a server sense, they are Administrators and/or Senior Staff. The server owner as well as anyone with `Administrator` perms are automatically given this permission.

**Whitelisted** users are able to use the bot to perform moderation actions. They may edit a few AutoMod settings, but not all.

You may whitelist and grant sudo to users and roles.

Users who do not posses either of these permissions are subject to AutoMod scanning, and are not allowed to use any bot commands.

## Rationale
Moderation bots should only be used by the moderators. If there is no need for regular users to use the bot, then why even respond to them?

# Whitelist
    .whitelist @user1 @role1 @role2

Any mentioned roles and/or users will be allowed to use the bot commands.

Users and/or roles can be blacklisted with the following command:

     .blacklist @user @role

# Sudo
    .sudo @user1 @user2 @role

All mentioned users/roles will be given full control of the bot. Distribute this permission responsibly.

If you made a mistake or need to demote someone, use the following command.

    .rmsudo @user @role