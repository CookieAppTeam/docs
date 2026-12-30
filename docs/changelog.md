---
hide:
  - toc
---

# Changelog
Here you can find new features and improvements in each version of Cookie.

!!! info
    We fix bugs with every release, but they are not listed here. Join our 
    [Support Server](https://cookieapp.me/support) for more details about bug reports and fixes.


## 2026.12.1

### 💻 Dashboard
- You can now start **giveaways** in the dashboard, including a sponsor and requirements.
- The overview page now shows the **voice minutes** and the **Premium status** of your server.
- Permissions for the ticket history, the ticket settings and each log can now be set separately.
- New pages are marked in the sidebar, and the news menu shows what has changed.

### 📝 [Logging](mod/logging.md)
- **Mod logs** can now be configured in the **dashboard**, including log channels, events, extra options and excluded channels.

### 🖼️ [Server Banner](features/banner.md)
- Redesigned **banner backgrounds** and a new `Cookie Planet` background.
- Banners in text channels now have a higher resolution.

### 🤗 [Image Editing](images.md#image-editing)
- New animated effects `dab` and `pat`.
- The `wall` effect now fills the whole image.

### 🎫 Ticket System
- New tickets now take over **message permissions** from their Discord category, such as attaching files or adding reactions.
- The ticket limit can be removed, and open and closed tickets can now use the same Discord category.
- `/ticket settings` now links to the ticket history in the dashboard.

### ⚙️ Automations & Settings
- The trigger and action of an existing automation can now be changed in `/automations`.
- The server leaderboard can now also be limited to server members in `/settings > Advanced`.
- `/team` now shows the permissions for single dashboard pages.

### 🔊 TempVoice & Welcome Messages
- The TempVoice panel can now be sent to announcement channels, voice channels and public threads.
- Welcome messages can now be sent to announcement channels.
- Existing welcome texts can now be edited in `/welcome`.

### 📅 [Year in Review](user_features.md#year-in-review)
- Completely new design with two styles to choose from.
- New charts for your months, active days and top commands.
- The images now have a higher resolution.

### 🖌️ Miscellaneous
- New design for `/daily`, `/steal` and `/cookie_party`.


## 2026.12.0

### 🎨 New Feature: [Image Editing](images.md#image-editing)
- Use `/image` to edit images, GIFs and avatars with effects such as memes, deepfry or laser eyes.
- Right-click a message and select `Apps > Edit image`, or write `@Cookie deepfry @user` in the chat.

### 🎫 Ticket System
- Added **ticket reviews**: Users can rate the support with 1–5 stars after their ticket has been closed.
    - Set a review channel in `/ticket settings` and disable reviews for single categories if needed.
    - `/mod user` shows the average rating of a moderator.

### ⚙️ Automations
- New `Create thread` action, which opens a thread for every new message.
- New `Delete messages without media` action to create media-only channels.

### 🎉 Giveaways
- DMs to giveaway creators and sponsors can now be disabled in `/settings`.

### 📝 Logging
- The message log can now show **raw message content** without Markdown formatting.

### 🤗 Fun
- `/hug`, `/punch` and `/cuddle` now count how often you have done it to a user.
- `/fortnite` now shows the result of all votes.

### 🎲 Games
- Hangman now shows the letters that are left, translates the category and keeps the language in which
  the game was started.

### 🖌️ Miscellaneous
- Colors can now be selected with a **color picker**.
- New design for the cookie jar.


## 2026.10.0

### 📝 Applications
- Improved design of `/application` settings, they are now much easier to navigate.
- Application message automatically updates on edit.
- DM messages can now be edited with `/messages`.
- Added a cooldown setting when an application was rejected.
- Roles can now be automatically assigned when an application is accepted.
- Improved log threads to work more reliably and show more information about the application.

### 🚬 Moderation Blacklist
- Improved blacklist in `/mod settings` and separated blacklist for moderation and logs.
- You can now exclude channels from triggering specific log events.

### 🔊 TempVoice
- When a TempVoice channel is created, the settings message is now automatically sent in the channel chat.

### 🎫 Ticket System
- Added setting to enable or disable user DMs `/ticket settings > Advanced`.

### 🎲 Games
- Added new design for hangman games.


## 2026.6.1

### ⚙️ Automations
- New `Reaction Added` Trigger, which executes actions when a user reacts to a message.
- New `Send Message` Action.
- Multiple channels and roles can now be selected for each automation.
- Improved settings design for `/automations`.

### 🚬 Moderation
- Added commands `/warn`, `/timeout`, `/kick` and `/ban` for **quick access** to moderation actions.
    - Previously, mod actions could only be accessed via the right-click menu or the user info menu.
- When using `/clear`, the `text` parameter will now search **embeds** and **components** as well, not just the message content.

### 🚩 User Reports
- Added `/report` command that server members can use to report users.
- User reports can now be **deleted**.

### 👥 Team
- You can now manage **dashboard access** within Discord using `/team`.

### 📝 Miscellaneous
- All role changes now show a **reason** in the **audit log**, which makes it easier to see why Cookie changed a role.


## 2026.6.0

### 💻 Dashboard Design
- New dashboard **overview page** with general settings and improved stats.
- The **sidebar** is now more organized.
- Several bug fixes and performance improvements.

### ⚙️ Dashboard Features
- Jump to the corresponding **documentation page** or server leaderboard directly from the dashboard settings.
- When logging in from a certain page, you will now be **redirected** to that page after login. This is useful for private ticket transcripts or leaderboards.
- Toggle features on or off directly in the sidebar.
- The **language** can now be changed on any dashboard page.
- Added missing settings to various systems, such as tickets, leveling and welcome messages.

### 🔒 Dashboard Permissions
- Manage read and write **permissions** for a user or role for each dashboard page separately!
- You can now make the **server leaderboard** private and only visible to server members.

### 📝 New Dashboard Pages
- Discord Feature Overview
- Applications
- Automations
- Birthday Settings
- TempVoice Settings
- Tag Rewards
- Permissions


## 2026.5.0

### 📝 New Feature: [Applications](features/applications.md)
- Use `/application` to create job openings that users can apply for.

### 👥 New Feature: [Team Management](mod/team.md)
- Use `/team` to manage your server's team roles and their permissions.

### 🚬 New Feature: [User Reports](mod/reports.md)
- Users can now report other users for misbehavior in the server.
- Use `/mod settings` to configure user reports.

### ⚙️ New Feature: [Automations](features/automations.md)
- Use `/automations` to create custom automations for your server.
- Execute actions based on triggers such as user joins, reactions, and more.

### ✅ Verification
- You can now choose multiple verification roles.
- Added the option to enable verification for suspicious users only.
- You can now choose criteria for suspicious users, such as account or username.
- Added the option to enable log messages and automatic roles for suspicious users.

### 📝 Logging
- New log events: `Channel Created`, `Channel Deleted`, `Channel Updated`.
- Clarified where log messages for mod actions (such as warns) are sent.

### 🎫 Ticket System
- You can now rename ticket channels using the moderator tools inside a ticket.
- Ticket moderator statistics are now displayed in `/mod user` instead of `/ticket stats`.

### 📊 Stats
- With `/settings > Advanced`, you can now choose to show invalid voice minutes for `/stats`.


## 2026.4.1

### 🎨 New Design
- `/rank` now sends an image instead of an embed.
- New design for `/info`, `/profile` and many more messages.
- The **server banner** design has been adjusted to fit on mobile devices as well.

### ⚙️ Settings
- `/settings` is now more organized and easier to navigate.
- A cooldown has been added to the error log channel to prevent spam in case of multiple errors.
- You can now create more **ticket categories** without Cookie Premium.

### 🏷️ Server Tag Rewards
- Use `/settings` to reward users that use your **server tag** with a role!

### 🔊 TempVoice
- Cookie will create TempVoice channels in case of a permission error and display missing permissions.

### 🎲 Counting Game
- Cookie will now display the correct number when the message with the latest count is deleted.


## 2026.4.0

### 🚬 [Moderation](mod/index.md)
Cookie now has a complete moderation system!

- Use `/mod settings` to configure logging, auto-moderation, and much more.
- Use `/mod user` to view user information and perform moderation actions.
- Right-click on a user and select `Apps > Cookie` to perform quick moderation actions.
- Added `/clear` and `/delete_post` commands for bulk deleting messages and forum posts.

## 2026.3.1

### 🎫 Ticket System
- New design and structure for `/ticket settings`.
- `/ticket setup` was removed in favor of `/ticket settings`.
- Improved ticket limit settings.

### ✏️ New Message Design
- New design for `/give`, `/orders`, `/birthday`, `/stats` and `/level settings`.
- Many messages have been updated to use Discord's new component system.

### 💎 Premium
- `/premium api` was merged into `/premium info`.


## 2026.3.0

### 🔊 Voice Streak
- When using `/stats user`, you can now view your longest voice session in the selected time period.

### ⚙️ Settings
- You can now use the user language (if available) instead of the server language to support multiple languages.

### 🎲 Games
- You can now play Tic-tac-toe against Cookie.
- New design for Tic-tac-toe, WordGuesser and Rock Paper Scissors.

### 🍪 Vote Reward
- You can earn a role on the Support Server by voting for Cookie on top.gg.


## 2026.2.2

### ✍🏼 Changelog
- This changelog has been added to the documentation.


## 2026.2.1

### 🎉 Giveaway
- Added a default value for the giveaway time.
- Improved `/giveaway manage` by adding a button to jump to the giveaway message.
- Ordered giveaways in `/giveaway manage` by their end time and show the end time in the giveaway selection.

### 🍪 Economy
- Added interest for `/safe` deposits with weekly payouts.
- Added a new design for `/safe`.
- Improved withdrawal and deposits for `/safe`.

### 🎲 Counting Game
- The counting game now supports number emojis, e.g., 1️⃣, 2️⃣ or 3️⃣.

### ✏️ Join Message
- Updated message when Cookie joins a new server to include a link to the documentation.


## 2026.2.0
This update makes Cookie's commands and settings **more organized**!

### 🎉 Giveaways
- You can now use `/giveaway manage` to view participants, redraw winners, or end giveaways.
- New design for giveaway messages.

### 🍪 Economy  
- Some random items can now be used with `/inventory`.
- Sell your items directly in the inventory, no longer with `/sell`.
- `/achievements` now shows the exact progress value.

### 📈 Level System  
- All level settings have been consolidated under `/level settings`.
- Settings for XP amount and XP cooldown have been added.
- You can now decide whether all voice minutes or only valid voice minutes are counted.
- Voice XP for individual members can now be adjusted manually.

### 🎫 Tickets  
- You can now manually adjust the **order** of ticket categories.
- You can now manage all ticket categories with `/ticket categories`.
- The ticket blacklist settings have been consolidated under `/ticket blacklist`.
- New design for ticket moderator settings with `/ticket moderators`.

### ✏️ Message Editor  
- With `/messages`, you can now move components between containers and the main message.
- You can now convert existing embeds from Cookie into the new Discord components (`Right-click > Apps > Edit Message`).

### ⚙️ Settings  
- With `/settings`, you can now access the settings of other systems.
- All **TempVoice** settings have been consolidated under `/tempvoice`.

### 🎲 Counting Game  
- The reaction to incorrect counting messages can now be disabled.
- Actions for incorrect counting messages can now be completely disabled.


## 2026.1.2

### 🎂 Birthday
- You can now set your **server timezone** in `/settings`.
- Birthday messages are sent at **midnight** in the selected timezone.

### 🎫 Ticket System
- You no longer need to set a **log channel** if you don't want to.
- The **category** for open and closed tickets can now be the same.
- The **settings design** has been improved.

### ✏️ Message Editor
- With `/messages`, even more ticket messages can now be customized.
- A note has been added to `/embed`, recommending the new message editor for better customization options.

### ✅ Reminder
- With `/reminder list`, you can now view completed reminders.
- The **design** of the reminder list has been improved.
- Reminders are now displayed invisibly when Cookie is not on the server.
- You can now create **more** reminders without Cookie Premium.

### ✨ Miscellaneous
- Giveaways can now be ended **early**.
- The settings design for welcome messages in `/welcome` has been improved.
- Polls have been removed.
- The default message color in `/settings` can now also be removed to support Discord's new component system.
- The Counting Game now pins an info message showing the active modes.


## 2026.1.1

### 💻 Cookie Documentation
- We've updated and completely redesigned Cookie's [documentation](https://docs.cookieapp.me) website.
- The documentation's [**code**](https://github.com/CookieAppTeam/docs) is now **public**.


## 2026.1.0

### ✏️ Customize Cookie Messages
📝 With `/messages`, you can now easily **personalize** Cookie's messages!

- Create custom **message designs**, e.g., for the ticket system.
- Edit messages **directly**, without tedious templates.


## 2025.12.1

### 🗓️ Year In Review 2025
- You can now view your personal 2025 year-in-review with `/year-in-review`.
- The year-in-review now includes channel names within the images.
- You'll now find a few Christmas items in the `/premium shop` for a limited time 🎄


## 2025.12.0

### ✏️ Message Editor
- With `/messages` you can now create and send any messages using the new Discord components.

### 🎲 New Game: Counting
- With `/game counting` you can let your server members count as high as possible in a channel.
- The game supports regular numbers, Roman numerals, mathematical expressions, and binary numbers.

### ❌ Level Reset
- You can now reset your server's level data with `/level settings`.

### 💻 Tickets
- Ticket categories can now be disabled without deleting them.
- In the ticket statistics, all tickets that a moderator had access to now count toward the average claim time.

### ⚙️ Miscellaneous
- With `/settings` you can now disable annoying reminders from members on your server.
- The `/help` command has been tidied up a bit.
- Auto-reactions can now be added in news channels as well.


## 2025.11.2

### 💰 Free Cookie Premium Trial

This week is **Black Friday** 🎉 You can now try **Cookie Premium** free for **30 days**.

- Use `/premium info` to start the free trial 💎
- You don't need a payment method.


## 2025.11.1

### 🍪 Economy
- All participants are now shown during **Cookie Parties**.
- The limit for `/give` and `/cookie_party` has been increased.
- For high **daily streaks**, you now earn milestones and bonus cookies every 50 days.
- You'll now receive more cookies as a gift on your **birthday**.

### 🎫 Tickets
- With `/ticket category edit`, you can now set a **custom notice text** for each ticket category, 
which is displayed before a ticket is opened.


## 2025.11.0

### 📈 Leaderboard
- With `/leaderboard`, you can now see **your own** placement, even if you're not at the top!
- You can now access your server's leaderboard directly from the server dashboard.
- From server statistics and leaderboards, you can now jump straight to global statistics.

### 💻 Dashboard
- You can now manage voice level roles and combined level roles directly in the dashboard.
- Error messages in the ticket settings are now clearer.
- A button has been added to refresh Discord data such as roles and channels.


## 2025.10.1

### ✏️ Custom Bot
- With `/custom_bot`, you can now customize Cookie's **name**, **avatar**, 
and **profile description** and **banner** to make it unique for your server.

### 🖼️ Server Banner
- The banner settings have a brand-new look and are now all available under `/banner`.

### 🐞 Bug Reports
- Easily report any issues with Cookie using `/bug`.

### 📝 What's New?
- Commands like `/help` now show you the latest Cookie updates.


## 2025.10.0

### 🎉 Giveaways
- Creators and sponsors now receive a DM when the giveaway ends.

### ⚙️ Settings
- In `/settings`, the default embed color and the error log channel can now be set.
