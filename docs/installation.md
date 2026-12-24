<!-- Copied from https://lucidcore.tv/wiki/installation by the site's docs export: change the site, not this file. -->

# Install LucidCore

About five minutes. You need access to Emby’s files and an Emby administrator account

## Before you start

- Emby Server 4.10 or newer, on Windows, Linux or Docker. Check compatibility
- Nothing to install in the Emby apps
- A license key. It’s free and needs no email. Emby must reach lucidcore.tv to check it

## 1. Download the plugin

**[Download LucidCore.dll](https://github.com/Chesyre/LucidCore/releases/latest/download/LucidCore.dll)**

<details>
<summary>Need an older version?</summary>

Use one only if the latest causes a problem: older versions may not work with recent Emby releases

[Every version](https://lucidcore.tv/wiki/installation#download) is listed on lucidcore.tv.

</details>

## 2. Put it in Emby’s plugins folder

Copy the file straight into the plugins folder, not into a subfolder. To update, replace the old file

- **Windows**: `%AppData%\Emby-Server\programdata\plugins`
- **Linux**: `/var/lib/emby/plugins`
- **Docker**: `/config/plugins` inside the container, so the `plugins` folder in the folder you mapped to `/config`

## 3. Restart Emby

Restart the Emby server itself, not just the web page. LucidCore then appears in **Dashboard › Plugins**

## 4. Add your license key

1. Sign in on this site and copy your key from your [account page](https://lucidcore.tv/dashboard)
2. In Emby, open **Dashboard › Plugins › LucidCore › Overview**
3. Paste it in **License key** and select **Verify License**. The status shows your plan

![The License card of the Overview section](images/overview-license.webp)
*Overview: paste your key, then Verify License*

## 5. Switch features on

Still in Overview, switch on what you want under **Features**, then restart Emby. Then set up each feature in its own section:

![The Features card of the Overview section](images/overview-features.webp)
*Overview: each feature and where it stands*

- [LucidSearch](lucidsearch.md): works straight away
- [LucidPush](lucidpush.md): create your first message
- [Requests with Seerr](seerr-integration.md): connect your Seerr server
- [LucidTop](lucidtop.md): choose your home screen rows
- [LucidFlow](lucidflow.md): describe your servers in Seerr
- [LucidCache](lucidcache.md): works straight away

Want to support the plugin? A star on [GitHub](https://github.com/Chesyre/LucidCore) helps

## Your license and your servers

Each Emby server that verifies your key takes one place (see [Pricing](https://lucidcore.tv/pricing)). Users and devices are unlimited. To free a place, for example after moving Emby to a new machine, remove the old server on your [account page](https://lucidcore.tv/dashboard). *max servers limit reached* means every place is taken

## Updates

LucidCore checks for a new version every day. Depending on your plan:

- **Automatic updates** (Plus): it installs itself and shows in Emby’s Alerts. Restart Emby to switch to it
- **Manual updates:** Emby tells you. Download the new file here and replace the old one

> [!NOTE]
> **After a big Emby update**
>
> If a feature stops working after an Emby update, get the latest LucidCore, restart, and if it still fails [contact us](https://lucidcore.tv/contact) with your Emby version

## Uninstalling

1. Stop Emby
2. Delete LucidCore.dll from the plugins folder
3. Start Emby. Your library is untouched

To remove everything, also delete the `LucidCore` folders in Emby’s program data (settings and search database)
