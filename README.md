# Playlist Maker for All in One Immersion

A web page that turns your own songs into a playlist for the World of Warcraft add-on
[All in One Immersion](https://www.curseforge.com/wow/addons/all-in-one-immersion).

**Use it here: https://irishman83.github.io/aioi-playlist-maker/** (Chrome or Edge on a computer)

Drop your songs in `Interface\AddOns\AllInOneImmersion\Music\Playlist`, open the page and choose that
folder. It numbers the songs (1.mp3, 2.mp3 ...) the way WoW needs, turns wav, flac, m4a, ogg and opus
into mp3, and writes `Playlist.lua` so the add-on's music player shows the songs' real names. Your
own files are kept in `Playlist\Your songs`. Everything happens in your browser: nothing is uploaded.

mp3 encoding by [lamejs](https://github.com/zhuker/lamejs), LGPL (see `lamejs-LICENSE.txt`).
