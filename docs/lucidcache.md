<!-- Copied from https://lucidcore.tv/wiki/lucidcache by the site's docs export: change the site, not this file. -->

# LucidCache (Pro)

A faster Emby: home screens open sooner, posters show up right away and your server works less while people watch

## What it does

LucidCache comes with **Pro** and the plans above it: see [Pricing](https://lucidcore.tv/pricing). It runs on your server only: nothing changes in the apps. Each part has its own switch

- **Resume positions**:

  **Emby** Writes the position to its database about every 10 seconds for each person watching. Reading waits during each write, so pages open slower

  **LucidCache** Keeps the position in memory, where apps see it at once, and writes it every 60 seconds by default: 6 times fewer writes. Stopping, marking as played and favorites are saved at once

- **Home screen rows**:

  **Emby** Builds every row again from its database each time a home screen opens. On a large library, a row can take a few seconds

  **LucidCache** Keeps each person’s rows, such as Continue watching and the LucidTop rows, and serves them in a few milliseconds. A row is built again as soon as something in it changes

- **Images**:

  **Emby** Makes an image the first time an app asks for it at a given size, then keeps a copy. Two apps asking at the same moment make it twice, and each copy is deleted after 30 days

  **LucidCache** Makes each image once for all the apps asking, and makes the posters of new titles, home screen rows and the most opened titles ahead of time, so they show up right away

## Set it up

1. Under **Overview → Features**, switch on **LucidCache** and restart Emby
2. Every part starts on. In **LucidCore › LucidCache**, switch off the ones you don’t want: it takes effect at once

![The LucidCache section of the LucidCore settings in Emby](images/lucidcache-settings.webp)
*LucidCache: one switch per part*

The **Since Emby started** box shows what LucidCache has saved your server so far
