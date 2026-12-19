<!-- Copied from https://lucidcore.tv/wiki/lucidtop by the site's docs export: change the site, not this file. -->

# LucidTop

New rows for the Emby home screen: recommendations for each person, their watch history, seasonal picks, trending and top rated titles, and each person’s Seerr requests

## The rows you can add

![A whole Emby home screen with LucidTop rows: Recommended for You, Because You Watched, trending, popular and more](images/lucidtop-home.webp)
*A home screen with LucidTop rows, from Recommended for You to Watch History*

Rows marked **Plus** come with Plus and the plans above it: see [Pricing](https://lucidcore.tv/pricing). Apart from My Requests and the two rows to request, rows only show titles you own

- **Recommended for You** (Plus): Titles this person hasn’t started and is likely to enjoy, starting with the next film of a saga they watched
- **Because You Watched** (Plus): Titles like the last one this person finished, named after it: “Because You Watched Inception”. Its next film comes first
- **Watch History** (Plus): What this person finished, newest first
- **Recently Watched on Server**: What people on your server watched lately, without saying who. Check everyone is fine with that before adding it
- **Events** (Plus): A row for the time of year: Valentine’s Day, summer holidays, Halloween, Christmas. Hidden between events
- **Trending This Week, Trending Today, Popular, Top Rated, Popular Anime, For the Family**: TMDB’s lists, with the titles you own
- **Trending to Request** (Plus): Trending titles you don’t have yet, each one ready to request. Needs requests with Seerr. Hidden for accounts with a parental rating limit
- **Recommended to Request** (Plus): Titles you don’t have yet, picked from what this person finished, from their first title on, each one ready to request. Needs a TMDB key and requests with Seerr. Hidden for accounts with a parental rating limit
- **My Requests**: What this person requested, from Emby or the Seerr website, and where each request stands. Needs [requests with Seerr](seerr-integration.md). Each person sees only their own

## Set it up

1. Paste a free TMDB key in **Overview** (steps on the [LucidSearch page](lucidsearch.md#add-alternative-titles); one key serves both). Only the trending, popular, top rated, anime and family rows, Events, Because You Watched and Recommended to Request need it
2. In **LucidCore › LucidTop › Settings**, set the **Language** of the lists as a two-letter code, such as `zh` or `en`
3. In **LucidTop › Rows**, turn on the rows you want to offer. Your plan sets how many kinds you can offer (see [Pricing](https://lucidcore.tv/pricing)); a kind counts once wherever it appears
4. Under **Overview → Features**, switch on **LucidTop** and restart Emby
5. Put the rows on home screens: see [On the home screen](#on-the-home-screen)
6. Rows fill overnight. To see them now, run **Generate Recommendations**, **TMDB Sections** and **Users Recently Watched** once in **Dashboard › Scheduled Tasks › LucidTop**

![LucidTop › Rows](images/lucidtop-rows-catalogue.webp)
*LucidTop › Rows: the rows people can add*

![The LucidTop › Settings card](images/lucidtop-settings.webp)
*LucidTop › Settings: the language of the TMDB lists*

## On the home screen

The rows are normal Emby rows: each person can add, move and style them like any other

### Add a row yourself

1. In Emby, go to **Home screen › Add › Dynamic Media** and choose Movies, Shows or both in **Type**
2. Enter the row’s command in **Custom title**, optionally followed by a title: `lucidtop:trending 热门` shows “热门”. Without a title, LucidTop names the row
3. Save. Sort by and Sort order are ignored: each row keeps its own order

![Emby's home screen section editor: Dynamic Media, Movies and Shows, and the command lucidtop:recommended in Custom title](images/lucidtop-section-editor.webp)
*In Emby: a Dynamic Media row with the command in Custom title*

### Set up home screens for others

**LucidTop › Home screens** shows any account’s home screen with a preview. Add, remove, rename or move rows, then apply to that account or to everyone. Applying to everyone replaces what people arranged themselves. **Presets** loads the Free, Plus or Pro layout, and **Save as preset** keeps yours for later

![LucidTop's Home screens page in the LucidCore settings, with an account's rows and the preview of its home screen](images/lucidtop-homescreens.webp)
*Home screens: pick an account, change its rows, check the preview, apply*

A row with nothing to show stays hidden. If you uninstall LucidCore, these rows become ordinary Dynamic Media rows titled with the command: remove them in Emby

## Commands

Type one in **Custom title** of a Dynamic Media row, as shown in [On the home screen](#on-the-home-screen). Each row’s command is in **LucidTop › Rows**: open the row and press **Copy**. You can change it there, and rows with an old command still work

![A row opened in LucidTop › Rows, with its command and the Copy button](images/lucidtop-row-command.webp)
*LucidTop › Rows: open a row to copy its command*

## Row settings

- **Name on the home screen**: The default title above the row, in any language
- **Titles in the row** (20 or 30): How many titles the row shows
- **Newest first** (Off): Popular only: the most recent of its popular titles first
- **Leave out Trending titles** (Off): Popular only: without the titles Trending This Week and Trending Today show
- **Pages of results to check** (10): Raise it on a small library if TMDB rows stay short
- **Events**: Change everything in each event: name, dates, movies or series, the TMDB keywords and genres that pick its titles or leave them out, and which titles show first (newest, oldest, most popular or random, drawn again each time the rows refresh). Add event creates your own. Two events switched on can't share a day

## Recommendations

LucidTop learns from what each person finished, favorited or gave up on, and suggests titles they haven’t started. The next film of a saga they watched comes first, and part of the row follows their latest titles. Someone with little history sees popular titles until it knows them better

![The Recommendations card of LucidTop › Settings](images/lucidtop-recommendations.webp)
*Recommendations: the accounts that get them*

## Good to know

> [!NOTE]
> - Recommended for You and Because You Watched rebuild daily at 4 am, TMDB rows every 6 hours, Recently watched daily at 6 am and My requests every 15 minutes
> - Disabled accounts, and users who can’t see any library, don’t get the extra rows
> - Rows show in every official Emby app
