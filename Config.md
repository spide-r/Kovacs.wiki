# Overview
These configuration commands are used to edit key features of the bot. Commands that must be run by sudo users are marked with a `*`.

## ShowConfig
Shows the full config with all settings and lists.

## Sync
    .sync
Makes `MOS` and `DOS` lists identical. 

## SetAuditChannel *
    .setAuditChannel #channel
Designates the channel for sending bot audit logs.

## SetMutedRole *
    .setMutedRole @role
Designates the role to give to users when they get muted.

## SetFallbackName *
    .setFallbackName fallback user
Sets the fallback name to the given string. (Must be between 32 and 2 characters in length)

## SetDuplicateThreshold *
    .dupeThresh 5
Sets the amount of duplicate messages that a user is allowed to send before they are punished.

## SetInviteName *
   .setInviteName invite username
Sets the invite name to the given string. (Must be between 32 and 2 characters in length)
If `inviteName` is set to `kick` or `ban`, instead of changing the name (in the event of a username trigger), or just silently deleting the message, the user is punished respectively.

## AutoMod 
    .am
Lists all AutoMod features and shows whether they are enabled or disabled.

## AutoMod Enable *
    .am enable invites janitor
Enables the specified automod features.

## AutoMod Disable *
    .am disable invites janitor
Disables the specified automod features.