# Overview
This is meant to be a public-ish (meaning moderator-only)  implementation of the discord user notes system. To make things easy on myself, there is a limit of 25 notes per user (so that the discord rich embed doesn't have to paginate). There is a limit of 2000 characters per note, but the notes overview concats it to 200 characters for brevity.

## Notes
    .notes @user or userID
Shows the user notes, if notes are present.

If needed, you can view the full note taken by a moderator. Simply provide the moderator id / mention __after__ the user id.

    .notes userID moderatorID

## Notes Set
    .notes set @user or userID
Asks you to provide the note. It will tie your user and id to the corresponding note.

## Notes Delete
    .notes delete @user or userID
Removes your note on the user.

## Notes Wipe *
    .notes wipe @user or userID
Removes all notes from a user.