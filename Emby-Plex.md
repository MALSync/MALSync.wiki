The Emby and Plex implementations are not that straigt forward as the other pages. Please read carefully.

# Plex
url: app.plex.tv
### Requirements
- Works only with the admin account. Must have the permission to download videos.
- The library name has to contain the word anime, this is needed to make sure it does not try to sync western movies.

### How to get it to work?
MAL-Sync needs to retrive your current api-token. You only have to open any video and click on the red more option button.
It revert to normal if everything is done and you are ready to go. With some files you have to click on download to open a selction of download options.

[How to use it with a custom domain?](/MALSync/MALSync/wiki/Custom-Domains)

# Emby
url: app.emby.media
### Requirements
- The series needs to have the genre `Anime` or it wont recognize it. If it has not add it by hand.

### How to get it to work?
MAL-Sync needs to retrieve your current api-token. Just open an page with an Anime overview page and a popup explaining how to get it should po pup.

[How to use it with a custom domain?](/MALSync/MALSync/wiki/Custom-Domains)

# jellyfin  

### Requirements
- [You have to add your custom domain](/MALSync/MALSync/wiki/Custom-Domains)
- The series needs to have the genre `Anime` or it wont recognize it. If it has not add it by hand.

# Komga  

### Requirements
- [You have to add your custom domain](/MALSync/MALSync/wiki/Custom-Domains)
- By default "books" are recognized as chapters. If you want "books" to be recognized as volumes then you have to tag that manga in komga as 'Volume' or 'Volumes'

