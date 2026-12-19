<!-- Copied from https://lucidcore.tv/wiki/lucidsearch by the site's docs export: change the site, not this file. -->

# LucidSearch

Search that finds films and shows by any of their names, in the languages you pick, even with a typo

## What people notice

![Emby search finding the French film BAC Nord from its English title, The Stronghold](images/lucidsearch-alt.webp)
*Typed with its English title, found under the title your library uses*

- **Other titles work.** With a TMDB key, LucidSearch adds each title’s original name, translations and fan aliases: “肖申克的救赎”, “sen to chihiro” or “jjk” finds it. Your Emby metadata is never changed
- **Typos are forgiven.** “avengrs” finds The Avengers
- **Accents are optional.** “pokemon” finds Pokémon
- **Results appear as you type**, and stay fast on very large libraries
- **You choose what shows.** Turn off episodes, for example, or push movies and shows to the top

![Emby search finding Inception from the typo inceptoin](images/lucidsearch-typo.webp)
*A typo, and the right film anyway*

## Turn it on

In **Dashboard › Plugins › LucidCore › Overview**, switch on **LucidSearch** under Features and restart Emby. On a big library, the first reading takes a few minutes, and some titles may be missing until it’s done

## Add alternative titles

1. Create a free account on themoviedb.org, then in your account settings open **API** and request a key for personal use
2. Copy the **API Key**: the short one, not the long “API Read Access Token”
3. Paste it under **TMDB** in **LucidCore › Overview**
4. In **LucidCore › LucidSearch**, turn on **Search by titles from TMDB**
5. In **Other languages**, list the languages people type in, as two-letter codes: `zh, en, es, ja`. Your server’s language is always included, and `en` also brings fan aliases like “aot”
6. Select **Apply to all titles**. On a big library it takes a while. New releases are refreshed every week after that

![The Other titles from TMDB card of LucidSearch](images/lucidsearch-tmdb-titles.webp)
*LucidSearch: the languages whose titles are added*

## Settings

In **LucidCore › LucidSearch**. If results look wrong or incomplete, select **Rebuild search**

![The What shows in results card of LucidSearch](images/lucidsearch-results-settings.webp)
*What shows in results, and in which order*

- **Movies, TV shows, Episodes, Seasons, People, Collections, Studios** (All on): Which kinds of results appear
- **Weight (1 to 10)**: Between equally good matches, higher numbers come first. Movies and shows start at 6, people at 4, the rest at 2
- **Results per type** (10): How many results of each kind (1 to 500)
- **Hide matches below (%)** (0 %): Hides weak matches. 0 shows everything
- **Check the library when Emby starts, Follow library changes** (On): Keep search in step with your library

## Scheduled tasks

- **Rebuild Search Database** (When needed): Reads the whole library again, if results look wrong
- **Refresh TMDB Metadata** (Sundays, 3 am): Updates titles released in the last 30 days or coming soon
- **Force Refresh TMDB Metadata** (When needed): Applies a new TMDB key or new languages to the whole library

## Good to know

> [!NOTE]
> - Music, books, playlists and filtered searches (favorites only, for example) still use Emby’s own search
> - With [Seerr requests](seerr-integration.md) on, search also shows titles people can request
> - It works in every official Emby app, with nothing to install
