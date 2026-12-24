<!-- Copied from https://lucidcore.tv/wiki/troubleshooting by the site's docs export: change the site, not this file. -->

# Troubleshooting

Start with the logs, then find your problem below

## Read the logs first

In **Dashboard › Logs**, open the latest server log and search for `Lucid`. At startup, each feature says whether it’s connected to Emby, or why it’s off. Other lines name the feature and usually say what went wrong. Paste those lines when you ask for help

## LucidCore doesn’t appear in Emby

- The file must be `LucidCore.dll`, directly in the plugins folder, not in a subfolder or a zip. See the [usual locations](installation.md#2-put-it-in-embys-plugins-folder)
- Restart the Emby server itself, not just the web page
- You need Emby Server 4.10 or newer
- On Linux and Docker, the file must belong to the same user as the other plugins

## License and plan

<details>
<summary>My key isn’t accepted</summary>

Copy it again with the Copy button on your [account page](https://lucidcore.tv/dashboard), then select **Verify License**

</details>

<details>
<summary>The plugin says “max servers limit reached”</summary>

Every server place is taken. Remove a server you no longer use on your [account page](https://lucidcore.tv/dashboard), then select Verify License again. If a smaller plan starts at your next renewal, a server it doesn’t cover is refused too

</details>

<details>
<summary>My plan change hasn’t appeared yet</summary>

Your [account page](https://lucidcore.tv/dashboard) shows when a plan starts. Once it has, select Verify License in the plugin. No restart needed

</details>

## Search

<details>
<summary>A title is missing from the results</summary>

Check Emby shows it. Right after installing, wait for LucidSearch to finish reading your library. Still missing? Run **Rebuild Search Database** in **Scheduled Tasks › LucidSearch**

</details>

<details>
<summary>Search feels slow</summary>

A slow Seerr can delay the Requestable results. Switch Seerr off for a moment: if search is fast then, look at your Seerr server

</details>

## Requests with Seerr

<details>
<summary>The Requestable category doesn’t appear</summary>

- Open the Seerr address in a browser on the Emby server to check it’s reachable
- Test the address and API key in Overview, then the account in Seerr › Requests
- Check Seerr is on and your license key is verified

</details>

<details>
<summary>The request went through under the wrong name</summary>

That person’s Emby account isn’t linked to a Seerr user, so EmbyBot made it. Import or link their Emby account in Seerr

</details>

<details>
<summary>Requests are approved straight away, and LucidFlow never sorts them</summary>

The Seerr account behind them is an administrator or has Auto-Approve. Turn Auto-Approve off in that user’s permissions in Seerr. The account entered in LucidCore must not be an administrator either

</details>

## Home screen rows

<details>
<summary>The new rows don’t appear</summary>

- Check LucidTop is on under Overview → Features and your plan includes the row, then restart Emby
- Run **Generate Recommendations** and **TMDB Sections** once in **Scheduled Tasks › LucidTop**
- For trending rows, use the short TMDB API Key, not the long token

</details>

## LucidPush messages

<details>
<summary>Nobody sees my message</summary>

- Check LucidPush is on under Overview → Features, Emby was restarted, and the message is on
- The app must be open, unless the message has Keep it for people not connected
- With Wait until playback ends, it shows once the person stops watching
- “Item added”, “Scheduled time” and “API” messages need recipients: everyone or people you pick
- Check the message hasn’t reached its limits
- Use Send test to me to check it on your own screen

</details>

## LucidFlow

See the questions on the [LucidFlow page](https://lucidcore.tv/wiki/lucidflow#faq): most problems come from the webhook settings in Seerr

## Clean reinstall

1. Stop Emby
2. Delete LucidCore.dll from the plugins folder
3. Put a fresh download in its place and start Emby

> [!NOTE]
> Your LucidCore settings are kept. Your library is never affected

## Still stuck?

Tell us what you tried, your Emby version, and paste the LucidCore lines from the log

**[Contact form](https://lucidcore.tv/contact)**
