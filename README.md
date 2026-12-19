<p align="center">
  <img src=".github/assets/banner.png" alt="LucidCore, a plugin for Emby: search anything, request what's missing. Search, Seerr requests, home rows, a faster Emby, request sorting and messages" width="100%">
</p>

<p align="center">
  <a href="https://lucidcore.tv">Website</a> ·
  <a href="docs/README.md">Docs</a> ·
  <a href="https://lucidcore.tv/pricing">Pricing</a> ·
  <a href="https://github.com/Chesyre/LucidCore/releases/latest">Download</a> ·
  <a href="CHANGELOG.md">Changelog</a>
</p>

# LucidCore

**LucidCore is a plugin for Emby Server.** It adds six features to every official Emby app, on TV, phone and web, with nothing to install in the apps:

- **[LucidSearch](#lucidsearch)**: finds any title by any of its names, even with a typo
- **[Requests with Seerr](#requests-with-seerr)**: people request what you don’t have, right from Emby search
- **[LucidTop](#lucidtop)**: home rows for each person, from recommendations to their own requests
- **[LucidCache](#lucidcache)**: home screens and posters load faster, and the server works less
- **[LucidFlow](#lucidflow)**: an AI sends each Seerr request to the right server
- **[LucidPush](#lucidpush)**: messages on screen, from your rules or your own scripts

**Free plan**, with a free license key and no email needed:

- LucidSearch, LucidPush and Seerr requests, unlimited
- 2 standard LucidTop row kinds
- 5 LucidFlow sorts / month
- 1 Emby server, unlimited users and devices

## LucidSearch

**Find your titles in more languages, at lightning speed**

<p align="center">
  <img src="docs/images/lucidsearch-alt.webp" width="800" alt="Emby search finding the French film BAC Nord from its English title, The Stronghold">
</p>

“jjk”, “sen to chihiro” or “肖申克的救赎”: every name a title has, in the languages you pick, with a free TMDB key · [Docs](docs/lucidsearch.md)

## Requests with Seerr

**Request what you don’t have and manage Seerr requests, without leaving the Emby app**

<p align="center">
  <img src="docs/images/seerr-requestables.webp" width="800" alt="Emby search results on the Requestables tab, with titles the server doesn't have yet">
</p>
<p align="center">
  <img src="docs/images/seerr-title-pending.webp" width="754" alt="A title after the heart: a badge on the poster and the request waiting for approval">
</p>

Press the heart to request a title: a badge on its poster then says where it stands · [Docs](docs/seerr-integration.md)

## LucidTop

**Recommendations for each person, with TMDB integration**

<p align="center">
  <img src="docs/images/lucidtop-home.webp" width="800" alt="An Emby home screen with LucidTop rows: Recommended for You, Because You Watched, trending, popular and more">
</p>

Watch history, seasonal picks, trending titles to watch or to request, and each person’s requests. Recommendations and the other Plus rows come with the Plus plan · [Docs](docs/lucidtop.md)

## LucidCache

**A faster Emby for everyone** · with the Pro plan

Resume positions, home screen rows and images, each part with its own switch · [Docs](docs/lucidcache.md)

## LucidFlow

**Requests sorted by AI to the right server**

<p align="center">
  <img src="docs/images/lucidflow-servers.webp" width="800" alt="LucidFlow's Servers page in the LucidCore settings, with a description for each server">
</p>

Describe each server in a sentence: LucidFlow reads it to pick where each request goes · [Docs](docs/lucidflow.md)

## LucidPush

**On-screen messages, controllable by API and rules**

<p align="center">
  <img src="docs/images/lucidpush-message.webp" width="800" alt="A LucidPush message over the Emby home screen">
</p>

When something happens on your server, at a set time, or when your own scripts ask · [Docs](docs/lucidpush.md)

## Install

<img src="docs/images/plugin-menu.webp" width="220" align="right" alt="The LucidCore settings menu in Emby">

Emby Server 4.10 or newer, on Windows, Linux or Docker. No Emby Premiere needed

1. Download [LucidCore.dll](https://github.com/Chesyre/LucidCore/releases/latest/download/LucidCore.dll) and put it in Emby’s plugins folder
2. Restart Emby
3. In **Dashboard › Plugins › LucidCore › Overview**, paste your key from [lucidcore.tv](https://lucidcore.tv) and select **Verify License**
4. Switch on the features you want, then restart Emby

Everything is then set in one page in Emby, one section per feature. The [install guide](docs/installation.md) gives the plugins folder for Windows, Linux and Docker

Paid plans add rows, sorts, automatic updates, LucidCache and servers: see [Pricing](https://lucidcore.tv/pricing)

<br clear="right">

## Your library

- **Emby’s database stays clean:** no title, metadata or table added or changed, and your media files are never touched. LucidCore keeps its data in its own files
- **Your data stays home:** lucidcore.tv never receives your watch history or the list of your library. Seerr and LucidFlow use only what their docs explain
- LucidCore doesn’t provide films or shows: use it with content you have the right to use

## Help

- [Troubleshooting](docs/troubleshooting.md): the most common problems, feature by feature
- [FAQ](https://lucidcore.tv/faq): compatibility, plans, privacy
- A bug or an idea? [Open an issue](https://github.com/Chesyre/LucidCore/issues/new/choose). Never paste your license key in an issue
- Your account, a payment or anything private: [contact form](https://lucidcore.tv/contact)

If LucidCore makes your Emby better, a star on this repo helps other Emby admins find it

<sub>Independent plugin. Not affiliated with Emby</sub>
