# Logging
Keep track of moderation actions and other events on your server.

## Setup
1. Use `/mod settings` and open the `Logging` settings.
2. Choose a **log channel** for each category. You can also set a separate channel for single events.
3. Turn individual events on or off.

You can also manage all log settings in the [Dashboard](https://cookieapp.me).

!!! note "Moderator Actions"
    Moderator actions such as warnings or notes are always logged.

## Log Events
The events are divided into the following categories:

- **Moderation:** Bans, kicks and timeouts.
- **Messages:** Edited and deleted messages.
- **Members:** Changes to names and roles, and voice activity.
- **Join/Leave:** Members who join or leave the server.
- **Server:** Changes to roles, channels and threads.

## Exceptions
- Use the blacklist in `/mod settings` to exclude channels from specific log events.
- Exclude **roles** to get no log message when a user receives or loses them.

## Advanced Options
- Show the **raw message content** without Markdown formatting in the message log.
- Show the **roles** of a user when they leave the server.
