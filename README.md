# Stellar Disc S

[Stellar Disc](https://github.com/courier-iot/Stellar-Disc-Player), rebuilt in
[Perigree](https://github.com/courier-iot/Perigree). It's an app of its own and installs next to the
original.

**What it does now (v1.0.0)**

- Front page with regular picks from your listening, a large card that shows what you choose, lists that make themselves, and pinned songs
- Uplink: paste or share a link from YouTube, SoundCloud, Bandcamp and 1,000+ other sites, and the song lands in
  your library, with its cover, and in a playlist if you like. It knows playlists, leaves out what you already have,
  and goes on where it stopped when the app was closed
- Videos: watch those on your phone and get new ones with Uplink, as MP4 or MKV with subtitles. They count as music
  if you like, and play right in Now Playing, large, or as sound only
- Newer versions: it tells you, and installs them if you like
- Titles in most languages, also those from right to left
- Moving to a new phone: music, videos, playlists and settings over Wi-Fi, as much as fits
- Your own yt-dlp options, with a guard against those that could do harm
- Songs by name from assistants, and downloads that other apps ask for
- Live feeds: hear or watch a link without saving it
- Radio: stations from Radio Browser, SomaFM and Icecast by name, genre or country, your own stream links, and
  favourites. It shows what's on when the station says so
- Swap: give a playlist with its songs to another phone or computer that has Stellar Disc S, over the same Wi-Fi or a
  hotspot, with a QR code or a typed one. Or share it as a list of links, or as an `.m3u` file
- FX rack: an equalizer with ten presets, bass, surround, loudness, reverb, balance, speed, pitch and volume
  leveling, and your own sounds to save and come back to
- 22 backdrops for the player, drawn, photos or your own, nine colors, and an ink theme on paper or charcoal
- Change title, artist, album and cover of a song without touching its file
- Backups that the first Stellar Disc understands too, and playlists from `.m3u` files
- Listening stats
- Songs that fade into each other, and playing by itself when Bluetooth connects
- A widget in three sizes. Its buttons work without opening the app, even if it isn't running
- Lyrics that go along with the song: found online, searched by hand, pasted, from an `.lrc` file or from the song itself
- Bars and a disc that move with the real sound, if you turn that on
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

- Videos on computers
- Swap with the original Stellar Disc: only lists of links work between the two

## Build it

GitHub Actions builds the app and releases it when `version.txt` has a new version. It needs your signing
key as the secrets `SIGNING_KEYSTORE_BASE64`, `SIGNING_STORE_PASSWORD`, `SIGNING_KEY_ALIAS` and
`SIGNING_KEY_PASSWORD`, the same as Stellar Disc. *Apply signing key* in Stellar AutoHub fills them in.

Every build also makes versions for Windows and Linux. They're under *Artifacts* of the run, not in the release.

On computers, Uplink uses the yt-dlp and FFmpeg that are installed there.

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
| `app/scenes.peri` | the backdrops of the player, and paper |
| `app/config.peri` | the pieces of the settings, credits and tips |
| `app/renew.peri` | newer versions of the app |
| `app/rtl.peri` | Arabic and Hebrew letters |
| `app/hero.peri` | the large card, Undo, and newer settings |
| `app/move.peri` | moving to a new phone |
| `app/guard.peri` | which yt-dlp options are allowed |
| `app/asked.peri` | "play this" from assistants and other apps |
| `app/tour.peri` | the welcome tour, what's new, and the turbine |
| `app/backup.peri` | backups, `.m3u` files and statistics |
| `app/tunes.peri` | the library, its groups and your taste |
| `app/lyrics.peri` | finding lyrics and reading the times in them |
| `app/uplink.peri` | getting songs from links with yt-dlp, behind a wall |
| `app/radio.peri` | finding stations, and reading stream links |
| `app/swap.peri` | giving songs to another device; its messages are explained at the top |
| `app/rack.peri` | the FX rack: presets, sliders and panels |
| `app/face.peri` | the widget |
| `app/icons.peri` | the icons as curves |
| `tools/uplink_tools.sh` | gets Python, FFmpeg and yt-dlp for the phone app |
| `pack/` | fonts, pictures for the backdrops, and the licenses of what others made |

## License

GPL-3.0, like Stellar Disc. The fonts (Roboto, JetBrains Mono, Bangers, Noto Sans JP and KR, DejaVu), the photos and Google's
Material icons have their own licenses, which are in `pack/licenses`.
