Your standard mod commands. These accept multiple members as arguments

## Prune

The prune command is useful for both low level mods and high level mods/admins, but having the ability to quickly bulk delete messages can be malicious in the wrong hands, this is my take on this feature.

To prevent accidental/malicious message deletion, any command runner not in the sudo list __must__ specify users.
It doesn't prevent all malicious deletion, but having to specify members and/or id's should help to make sure moderators delete the right messages from the right people.

#### How this works
    .p userID @user userID2 @user2 @user3 30
The command scans the previous N messages (N being the final number provided in the command).
If it finds messages sent by the mentioned users / ids, it queues them up for deletion.
The final number can be replaced with `max` or `all` and equal `100` for convenience sake.
Sudo users can use the command as shown above, but with an indiscriminate prune function. For example: 

    .p 13
    .p max

## ManageNicks
    .nick @user1 @user2 dehoist/normalize/clean
    .nick dehoist/normalize/clean
This is a command that can only be used by sudo users. If given no members it loops through the entire member list. The command edits names at one user per second. Once the username is cleaned, if the resulting username is an empty string, it uses the fallback name.

### Options
#### Dehoist
Removes all hoist characters. 

#### Normalize 
Removes all unmentionable characters. 

#### Clean
Dehoists and normalizes.

## Ban
    .ban @user @user2 userID123456789 reason delete N
Responds with the bans that were carried out + any bans that did not happen for whatever reason. N is an integer. The `delete N` at the end is the history of messages in days which will be deleted when the users are banned. (Optional) 
## Unban
    .unban userID1 userID2
Only takes user id's

## Mute
    .mute @user1 @user2 reason here
Adds the configured muted role to the users mentioned.

## UnMute
    .unmute @user1 @user2 reason
ditto above, except it removes instead of adds, obviously.