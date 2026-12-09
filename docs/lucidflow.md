<!-- Copied from https://lucidcore.tv/wiki/lucidflow by the site's docs export: change the site, not this file. -->

# LucidFlow

When Seerr has several movie or series servers, LucidFlow picks which one each request goes to, from a sentence you write about each server

## Is it for you?

Only if Seerr has more than one movie server or more than one series server, for example one for anime and one for other shows. With one of each, Seerr already gets it right

LucidFlow only picks which server a request goes to in Seerr. It never handles the films or shows. It sorts requests from the Seerr website too, so it works without LucidSearch or requests from Emby

## What happens to a request

1. Someone requests a title in Seerr, and it waits for approval
2. LucidFlow picks the server whose description fits best
3. The request is updated in Seerr with that server, and approved if you allowed it for that server

If no server clearly fits, the request is left for you to handle

Requests Seerr approves at once (from an administrator or an account with Auto-Approve) skip LucidFlow and go to Seerr’s default server

When sorts run out, new requests wait in Seerr for your approval, unless extra sorts are left (Credits, on your account page)

## Set it up

1. Fill in your Seerr address and API key under **Seerr** in **LucidCore › Overview**. If requests with Seerr already work, skip this
2. In **LucidCore › LucidFlow › Servers**, select **Update list from Seerr**
3. Open each server and fill in **What goes here**. Choose **Approve by itself** if you want, or switch off a server LucidFlow shouldn’t use
4. In **Overview**, switch on **LucidFlow** under Features and restart Emby
5. In **LucidCore › LucidFlow › Connect Seerr**, follow the steps: in Seerr’s webhook settings, turn on **Enable Agent**, copy the webhook URL, Authorization Header and JSON payload, tick **Request Pending Approval** and save
6. Press Seerr’s **Test** button, then **Refresh** in Connect Seerr: Seerr’s last call should update

![LucidFlow's Servers page in the LucidCore settings, with a description for each server](images/lucidflow-servers.webp)
*One description per server: LucidFlow sends each request to the one that fits*

> [!NOTE]
> **Heads up**
>
> If Seerr runs in Docker, `localhost` means the container itself: use the Emby server’s IP address in the Webhook URL
>
> Older setups used the license key as the Authorization value. It still works for now, but switch to the dedicated secret: it’s safer

![LucidFlow › Connect Seerr](images/lucidflow-connect.webp)
*Connect Seerr: the address and secret to give Seerr*

## Writing good descriptions

Up to 600 characters. Say what goes to this server and what doesn’t. LucidFlow sees the title, story, genres, keywords, studios, languages, countries and age rating. Servers without a description are skipped. Adapt these examples:

- **Series, Anime**: “Japanese anime only. A title goes here when its original language is Japanese (ja) and it is animated: genre Animation, or keywords such as anime, based on manga, shounen, seinen or isekai. Typical studios: Toei Animation, MAPPA, ufotable, Kyoto Animation, Sunrise, Madhouse, Bones, Wit Studio, Studio Ghibli. Not here: Western, Chinese or Korean animation (Pixar, Disney, DreamWorks, donghua), and live-action Japanese films or dramas, even when based on a manga”
- **Movies, Children’s movies**: “Children’s and family titles. Look for Family or Kids genres, a children’s age rating such as G, TV-Y, TV-Y7 or TV-G, or animation made for children. Clues include studios such as Pixar, Walt Disney Animation and Nickelodeon, or keywords like children, fairy tale or based on children’s book. Not here: Japanese anime (original language ja), adult animation such as South Park or Rick and Morty, and horror or thrillers, even when animated”
- **Movies, Documentaries**: “Documentaries only. A title goes here when its genres include Documentary: nature and wildlife, history, science, true crime, sport, biographies of real people. Keywords that help: documentary, nature documentary, true crime, biography. Typical studios and networks: National Geographic, BBC Earth, Discovery. Not here: dramas based on a true story (genre Drama, History or War without Documentary), reality shows and competitions, and recorded concerts or stand-up specials”
- **Movies, Live shows**: “Live shows only: stand-up comedy specials, concerts and concert films, recorded musicals and plays, opera, ballet and circus. A title goes here when its keywords include stand-up comedy, stand-up special, concert, concert film, live performance, musical, theatre or opera, or when it is a comedy special named after its performer. Not here: films about musicians (biopics such as Bohemian Rhapsody), film musicals with actors (La La Land), and documentaries about an artist’s life”
- **Movies, Other**: “Default server: everything that does not clearly match another server’s description, whatever its genre, language or studio. A title goes here when no other server fits, so that every request still gets a server. Keep this description general and write the precise rules in the other servers’ descriptions”

## History

**History** shows the last 50 requests: where each one went and why

## What is sent, and where

For each sort, LucidFlow sends the public details of the title and your server descriptions to lucidcore.tv, where an AI chooses the server. Nothing about your users, their viewing or your library is sent. Your license key and server ID are sent to count sorts. More in the [FAQ](https://lucidcore.tv/faq#privacy)
