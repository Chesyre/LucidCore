<!-- Copied from https://lucidcore.tv/wiki/seerr-integration by the site's docs export: change the site, not this file. -->

# Requests with Seerr

Let people request titles you don’t have, right from Emby search. Requests go to Seerr and follow your approval rules

## What people do

1. They search in Emby. Titles you don’t have appear under **Requestables**, in the last row on Android TV and Apple TV
2. They open one, with its TMDB rating and trailer, and press the heart. A series request includes all seasons
3. The request lands in Seerr under their name

![Emby search results on the Requestables tab, with titles the server doesn't have yet](images/seerr-requestables.webp)
*Search, Requestables tab: what the server doesn’t have yet*

![The page of a title to request in Emby, with its rating, the Trailer button and the heart button](images/seerr-title.webp)
*Press the heart to request it*

![The same title after the heart: a badge on the poster and the request waiting for approval](images/seerr-title-pending.webp)
*Requested: the poster and the page say where it stands*

Posters then show where the request stands:

- **Pending**
- **Processing**: Not in your library yet
- **Partially available**: Some episodes are there
- **Available**: It’s in your library
- **Declined**: It can be requested again
- **Failed**: Seerr couldn’t pass it on to your movie or series server. Retry it in Seerr

Declined and Failed show only to the person who asked, on the title’s page and in their [My Requests](lucidtop.md#the-rows-you-can-add) row

The [Trending to Request](lucidtop.md#the-rows-you-can-add) row puts popular titles you don’t have on the home screen, ready to request, and a [LucidPush message](lucidpush.md#when-a-message-can-be-sent) tells people when what they asked for is approved or arrives

LucidCore doesn’t provide films or shows: use it with content you have the right to use

## Before you start

- A Seerr server your Emby server can reach, and an admin account on it
- LucidSearch switched on. Requestable titles appear through LucidSearch, so without it nothing shows in Emby

## Set it up

1. In Seerr, create a local user for LucidCore, for example **EmbyBot**, with the **Request** permission. Don’t make it an administrator, and leave **Auto-Approve** off
2. Copy the API key from **Seerr › Settings › General**
3. In Emby, under **Seerr** in **LucidCore › Overview**, enter the Seerr address as Emby sees it (for example `http://192.168.1.20:5055`) and the API key, then select **Test**
4. In **LucidCore › Seerr › Requests**, enter EmbyBot’s email and password, then select **Test** and follow any warning
5. In **Overview**, switch on **LucidSearch** and **Seerr** under Features, then restart Emby

![The Seerr card of the Overview section](images/seerr-connection.webp)
*Overview: the Seerr address and API key*

![The Account part of Seerr › Requests](images/seerr-account.webp)
*Seerr › Requests: the ordinary account requests are made with*

### Why an ordinary Seerr account?

Seerr treats a request sent with the API key alone as made by its administrator and approves it at once. You would lose the approval step, and LucidFlow couldn’t choose a server. A request from an ordinary account waits for approval: you approve it, or LucidFlow picks its server and approves it if you allowed that

If an Emby user is linked to a Seerr user (Seerr does this when it imports your Emby users), their requests use that account and its permissions. Otherwise EmbyBot makes them. An account with Auto-Approve gets its requests approved at once, and LucidFlow never sees them

## Request counts

Requests from Emby have no monthly limit. Your account page shows how many were made this month: for that, Emby tells lucidcore.tv each time one is sent, with your license key and server ID only

## Settings

![Seerr › Posters with its badge preview](images/seerr-posters.webp)
*Seerr › Posters: the badge and its preview*

- **Titles shown (Requests)** (10): How many titles to request appear in search (1 to 50)
- **Hide titles without a poster** (Off)
- **Poster quality** (90): From 10 to 100. Lower loads faster on slow connections
- **Show the badge on posters (Posters)** (On): You can change its corner, size and opacity
- **Your own icons folder** (Optional): A folder with `pending.png`, `processing.png`, `partially_available.png`, `available.png`, `declined.png` and `failed.png`
- **Wording**: Edit the text people see for each status and after a request. Back to default restores it

![Seerr › Wording](images/seerr-wording.webp)
*Seerr › Wording: what people read at each step*

## Good to know

> [!NOTE]
> - Titles already requested or available show their status, so nobody asks twice
> - Statuses update from Seerr every 15 minutes; change it in **Dashboard › Scheduled Tasks › Seerr**
> - A slow Seerr can delay Requestable titles a little, and show fewer of them
> - The rating and trailer come from TMDB through Seerr: a title without them shows neither. Emby for Android TV shows the rating as a line under the request message
