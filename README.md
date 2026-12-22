# Stellar Disc S

[Stellar Disc](https://github.com/courier-iot/Stellar-Disc-Player), rebuilt in
[Perigree](https://github.com/courier-iot/Perigree). It's an app of its own and installs next to the
original. When it can do everything the original can, the S goes away.

**What it does now (v0.2.0)**

- Front page with regular picks from your listening, lists that make themselves, and pinned songs
- Your own playlists: make, rename, pin and delete them, or save any album, artist, folder or mix as one
- Mixes that make themselves from what you play, finish, skip and forget
- Pick several songs at once to play, queue, favourite or put in a playlist
- Hide folders you don't want to see, and bring them back in the settings
- Library with songs, albums, artists, folders and lists, a search, three orders and letters to jump to
- Now Playing with the spinning disc, clear view, sleep timer and speed. Swipe sideways for another song,
  down to close; tap twice to pause, and hold for the queue
- Random rotation of 150 songs, shuffle, repeat, and a queue that you can change and that is kept
- Favourites, also from the notification
- Music goes on when you swipe the app away
- All nine color themes

**What it doesn't do yet**

- Mixes by genre, sharing a playlist, and deleting several songs at once
- Radio, Uplink and Swap
- Lyrics, videos, and bars that show the real sound
- The widget, the equalizer, other backdrops, the Ink theme, changing song info, backups and statistics

## Build it

GitHub Actions builds the app and releases it when `version.txt` has a new version. It needs your signing
key as the secrets `SIGNING_KEYSTORE_BASE64`, `SIGNING_STORE_PASSWORD`, `SIGNING_KEY_ALIAS` and
`SIGNING_KEY_PASSWORD`, the same as Stellar Disc. *Apply signing key* in Stellar AutoHub fills them in.

Every build also makes versions for Windows and Linux. They're under *Artifacts* of the run, not in the release.

On your own computer:

```
cp version.txt pack/version.txt
perigree run app/main.peri --with pack --name "Stellar Disc S"
```

## What is where

| File | What is in it |
|---|---|
| `app/main.peri` | the player: what is played, what is shown, and what fingers do |
| `app/look.peri` | colors, letters, panels and planets |
| `app/space.peri` | the stars and the neon sun |
| `app/tunes.peri` | the library, its groups and your taste |
| `app/icons.peri` | the icons as curves |
| `pack/` | fonts, and the licenses of what others made |

## License

GPL-3.0, like Stellar Disc. The fonts (Roboto, JetBrains Mono, Noto Sans JP and KR, DejaVu) and Google's
Material icons have their own licenses, which are in `pack/licenses`.
