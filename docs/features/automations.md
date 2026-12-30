# Automations

## Setup
1. Use `/automations` to get started.
2. Choose a trigger that will activate the automation.
3. Select the action that will be executed when the trigger is activated.

![Automations](https://cdn.cookieapp.me/docs/automations/automations.png){ width="250" }
/// caption
Manage automatic actions based on triggers.
///

## Triggers
Triggers are events that activate an automation. Some examples include:

- User joins the server
- Message is sent
- User receives/loses a role
- Reaction added

## Actions
Actions are tasks that are executed when an automation is triggered. Some examples include:

- Give roles
- Remove roles
- Send message
- Publish message
- Add reaction
- Create thread
- Delete messages without media

## Popular Use Cases

### 🔰 Reaction Roles
Choose the `Reaction added` trigger and the `Give roles` action to create a reaction role automation.

### 🛡️ Auto Reaction
Choose the `Message is sent` trigger and the `Add reaction` action to automatically react to messages in a specific channel.

### 📢 Auto Publisher
Choose the `Message is sent` trigger and the `Publish message` action to automatically publish messages in an announcement channel.

### 🧵 Auto Thread
Choose the `Message is sent` trigger and the `Create thread` action to open a thread for every new message in the selected channels. You can set the thread name (with the variables `{user}` and `{date}`) and after how long of inactivity the thread is closed.

### 🖼️ Media-Only Channels
Choose the `Message is sent` trigger and the `Delete messages without media` action to delete messages without media in the selected channels. You can allow `Files only` or `Files and links`, which includes GIFs.

!!! note
    These two actions ignore messages from bots unless you enable `Include bots`.
