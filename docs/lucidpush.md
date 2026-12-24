<!-- Copied from https://lucidcore.tv/wiki/lucidpush by the site's docs export: change the site, not this file. -->

# LucidPush

Show a message in the Emby apps people have open: when something happens on your server, at a set time, or when your own scripts ask

## Ideas to start with

![A LucidPush message over the Emby home screen](images/lucidpush-message.webp)
*A message in the Emby app, sent when a new season arrives*

- **Welcome new people**: When: user logs in. Send to: the user involved. Max per person: 1. “Welcome {User.Name}. Search works even with typos”
- **Announce new films**: When: item added to library. Only when: item type is Movie. Send to: everyone. Max per day: 1
- **Warn before maintenance**: When: scheduled time, Saturday at 22:00. Send to: everyone. “The server restarts in 10 minutes”
- **Tell everyone the server is back**: Your backup or update script calls the API when it’s done: “Back online”

## Create a message

1. In **LucidCore › Overview › Features**, switch on **LucidPush** and restart Emby
2. In **LucidPush**, select **New message**
3. Choose when it’s sent and who gets it, and write the title and text
4. **Send test to me** shows it on your screen, even before saving, without checking its conditions. Then save

![LucidPush › Messages](images/lucidpush-messages.webp)
*LucidPush › Messages: each message, when it goes out and how often*

**History** lists what was sent and to whom

## When a message can be sent

- **User logs in**
- **App connects**: An Emby app opens or wakes up, even if the person stayed signed in. Use “Min. minutes between two” to send it less often
- **Playback starts**
- **Item added to library**: A new title arrives. Titles added together send one message
- **Request approved**: Seerr approves someone’s request. The message goes to their open app, or waits until they open one. A ready-made rule is there, switched off
- **Request available**: A title someone requested with Seerr arrives. The message goes to their open app, or waits until they open one. A ready-made rule is there, switched off
- **Request declined**: Seerr declines someone’s request. The message goes to their open app, or waits until they open one. A ready-made rule is there, switched off
- **Scheduled time**: At a time and on days you pick
- **API**: A script asks for it. See below

## Only in some cases

Add conditions on the person (name, administrator, permissions), the device or app (at home or away), the title (type, genre, year, rating, watched) or the time. Choose whether **all** or **any** must match. A detail the event doesn’t have, such as a title without a year, never matches

## Personal touches

Details in curly brackets are filled in: `{User.Name}`, `{Item.Name}`, `{Device.Name}`, `{Time.Date}` and more. The editor only offers the ones the trigger has. It stays until closed, or shows as a brief notice for a few seconds. Some apps show only the text

## Limits

- **Wait until playback ends** (On): Playback starts never waits
- **Keep it for people not connected** (Off, on for request messages): A newer message from the same rule replaces it
- **Keep it for** (Blank = until shown): In days, how long a waiting message is stored before it is deleted unshown. Shown with Keep it for people not connected
- **Max per person (total)** (Blank = no limit): Set 1 for a one-time message. Only messages shown count
- **Max per day (whole server)** (Blank = no limit)
- **Min. minutes between two (per person)** (Blank = none)
- **Delete this rule after** (Blank = never): In days, for temporary announcements. Its waiting messages go too

## Emby’s own messages (Plus)

Emby shows Server restarting, Server shutting down and Restart needed in every open app. In **LucidPush › Settings**, choose who sees each one: **Everyone**, as Emby does, **Administrators only** or **Nobody**

![LucidPush › Settings](images/lucidpush-settings.webp)
*LucidPush › Settings: the key other apps use and Emby’s messages*

## Control it by API

The key in **LucidPush › Settings** is for scripts. With it you can send a message right away (`/LucidPush/Notify`), run a saved message set to “API” (`/LucidPush/Fire`), and manage messages

```
curl -X POST "http://YOUR-EMBY:8096/LucidPush/Notify" \
  -H "X-LucidPush-Key: YOUR-KEY" \
  -H "Content-Type: application/json" \
  -d '{"title":"Back online","body":"The server is up again"}'
```

```
curl -X POST "http://YOUR-EMBY:8096/LucidPush/Fire" \
  -H "X-LucidPush-Key: YOUR-KEY" \
  -H "Content-Type: application/json" \
  -d '{"id":"RULE-ID"}'
```

Add `userIds` to send to chosen people only. The Messages list shows each message’s ID, and the plugin’s Help section lists every address

> [!NOTE]
> **Keep the key private**
>
> Anyone with the key can manage your messages. If it leaks, make a new one in Settings

## Good to know

> [!NOTE]
> - Messages show in Emby apps open at that moment. They aren’t phone notifications or emails. They wait for someone not connected only with Keep it for people not connected
> - The three request messages are ready-made and listed apart: switch them on or off, they can’t be deleted
> - “Item added”, “Scheduled time” and “API” have no person involved: send them to everyone or to people you pick. Device conditions don’t work with them
