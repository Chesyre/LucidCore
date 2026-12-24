# Changelog

What changed in each version of LucidCore. The plugin file of each version is on the [Releases](https://github.com/Chesyre/LucidCore/releases) page.

## 2.0.2 - 2026-12-25

### LucidPush

- New Settings tab: your API key and, with Plus, who gets Emby's own restart and shutdown messages
- Bug fixes and improvements

### LucidTop

- My Requests can show only the titles already on the server, and can be sorted by date added

### Seerr

- A requestable title's page shows its TMDB rating and trailer
- Better support for Emby for Apple TV

### General

- Works with the Emby 4.11 betas
- Plugin updates show in Emby's Alerts
- Bug fixes, settings and help updates

## 2.0.1 - 2026-12-19

### LucidCache

- Home screens come from the cache more often
- Bug fixes and improvements

### LucidPush

- Messages can wait until the person stops watching, or until they next open an app
- New Request approved message
- Scheduled messages go out on time, at the interval you choose
- Bug fixes and improvements

### LucidTop

- Popular can show the newest titles first and leave out the ones already in Trending
- Filters work on every row, and the editor only offers the ones a row can use
- Recommended for You and Because You Watched change once a night
- Bug fixes

### LucidFlow

- Bug fixes

### LucidSearch and Seerr

- A title is always found by the name Emby shows
- Bug fixes

### General

- Better support for Emby for Android TV and Apple TV
- More reliable automatic updates
- Settings and help updates

## 2.0.0 - 2026-12-09

### Plans

- Simpler, more generous plans: Seerr requests are now unlimited on every plan, and Free and Plus get more LucidTop rows. See [Pricing](https://lucidcore.tv/pricing)
- A credit spent once the month’s LucidFlow sorts run out now adds 50 sorts

### LucidTop

- LucidTop rows are now real Emby home screen rows: each person adds, moves and sets them in Emby’s own home screen editor, or you do it for them in the new Home screens editor. Your 1.4 rows move over by themselves
- Rows follow the libraries, filters and display settings chosen in Emby’s editor
- Ready-made home screens for each plan to start from, and presets of your own
- New rows: Popular Anime and For the Family, and with Plus: Because You Watched, Watch History, Events through the year, Trending to Request and Recommended to Request
- Events comes with Valentine’s Day, summer holidays, Halloween and Christmas, and you can add your own
- Trending, Popular and Top Rated show movies, series or both in one row
- Rebuilt recommendations, more relevant on small and large libraries alike

### LucidCache, new

A faster Emby, with Pro and above. Each part has its own switch:

- Resume positions are saved to Emby’s database once a minute instead of about every 10 seconds, so pages stay quick while people watch
- Home screen rows are kept until something in them changes
- Posters of new titles, home screen rows and the most opened titles are made ahead of time

### Seerr requests

- Two new LucidPush messages tell the person who asked when their request is available or declined. The first is on from the start

### LucidFlow

- Connect Seerr shows when Seerr last called, so a broken webhook is easy to spot

### LucidPush

- Every message shows its ID, to send it through the API
- Opening an app counts once per device: no more double message with Emby for Android

### LucidSearch

- Titles written in Thai, Japanese and other scripts with marks are now found

### Settings and more

- A new settings page: one section per feature, a search to find any setting, and help beside the settings that need it
- What still needs setting up shows at the top, with a link to the right place
- Quieter logs, with more detail in Emby’s debug mode

## 1.4.1 - 2026-11-20

### LucidSearch

- Faster search, especially while typing.
- A title no longer shows up because of its studio.
- Lighter search index.
- The index is rebuilt once after the update; Emby's own search answers while it rebuilds.

### Seerr

- Requestable titles are also found by their original title, however they're typed.
- More complete Requestable results.

## 1.4.0 - 2026-11-13

### LucidSearch

- Music, books, photos, playlists and everything else LucidSearch doesn't cover now come from Emby's own search and appear with LucidSearch's results. A kind switched off in the settings stays hidden.
- Results that best match the search come first, whatever their kind. The priority of each kind now only decides between results that match equally well.
- More relevant results, especially on very large libraries.
- Searching inside one library is much faster.
- Libraries set to "Exclude from search" in Emby are now left out of LucidSearch's results too.
- After the update, LucidSearch fetches alternative titles again once, in the background.

### General

- Copies of titles made by other plugins, such as Home Screen Companion's top lists, no longer show up in place of the real title in search, LucidTop rows, Recommended for you and notifications.

## 1.3.1 - 2026-10-24

### Seerr requests

- The first sync brings in every request already made on the Seerr website, with its name and poster, in one go.
- The 15-minute sync now reads only what can still change, which is much lighter on a large Seerr.
- The Seerr cleanup task now runs once a week and rechecks everything with Seerr.

### LucidTop

- Max items is no longer limited to 100.

### General

- The progress bar of LucidCore's scheduled tasks moves as the work goes.

## 1.3.0 - 2026-10-16

### Seerr requests

- Request status now follows Seerr: approvals, declines and new arrivals show up, for older requests too.
- New Refresh Seerr Request Status scheduled task: it checks Seerr every 15 minutes. Change how often in Scheduled Tasks.
- New Declined and Failed status, with their own icons and texts in the Seerr tab. Only the person who asked sees them.
- A declined title can be requested again.
- A movie and a series with the same TMDB number no longer share a status.

### LucidTop

- New My Requests row: each person's Seerr requests, newest first, with where each one stands, including those made on the Seerr website. It updates on screen when a request changes.

## 1.2.3 - 2026-10-13

### LucidSearch

- Emby starts faster: the search index loads in the background, and Emby answers searches until it’s ready.
- The search index is saved more safely, including when Emby stops, so recent changes survive a restart.
- Result kinds turned off in the settings are no longer indexed. Turning one back on rebuilds the index.
- Fewer calls to TMDB when your library updates.

### Seerr requests

- Requestable titles show up the first time you search for them.
- Requestable title pages open much faster, and apps keep their posters in cache.
- The message after a request goes only to the person who made it.
- Requestable title pages no longer list unrelated extras or show an error when the heart is removed.

### LucidTop

- Recommended for you now takes actors, directors, writers and producers into account.
- Rows show watched marks, favourites and unwatched episode counts like Emby’s own rows, and refresh after you watch something.
- A row keeps its titles when an update fails.

### LucidFlow

- Seerr now shows a clear error when the webhook secret is wrong.

## 1.2.2 - 2026-10-12

- Settings page text updates.

## 1.2.1 - 2026-10-06

### Seerr requests

- On the page of a title people can request, your message now comes first, in bold, with the title’s own description below it.

### LucidTop

- Recommended for you leaves out everything a person has already started, even a series stopped after one episode. A title they start leaves their row straight away and the next one takes its place.
- A series now counts more for each season the person finished.
