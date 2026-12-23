# Changelog

## v1.0.0

Stellar Disc S is here to stay, as an app of its own.

### Added
- Once a day it looks on GitHub for a newer version, and can get and install it. *Settings → System* does it right away
- Titles in Simplified and Traditional Chinese, Arabic, Persian, Urdu, Hebrew and Thai
- Swiping back on the first page shows what is behind the app, from Android 14 on
- A launch screen in the app's own dark

### Removed
- Nothing

### Changed
- Backups and moving to a new phone bring the settings of v0.9.0 too: the large card, Uplink's options and videos
- The clock and signs at the top are dark on the ink theme's paper
- Going back on the first page leaves the app open in the background, also when nothing plays
- Reports after a crash go to this app's own page
- Needs Perigree v0.36.0

## v0.9.0

The match: what the first Stellar Disc could do and this one couldn't.

### Added
- Music videos play right in Now Playing, in place of the disc. A tap makes them large, and *♪ AUDIO ONLY* shows the
  disc instead
- The large card on the front page shows what you like: top pick, most played, a playlist, a rare listen, a forgotten
  gem, a fresh arrival, a random song, an hourly or time-of-day pick, a song from a playlist, or nothing
- Moving to a new phone over Wi-Fi: music, videos, playlists, favourites, plays, lyrics and settings. The new phone
  chooses what comes along, and sees whether it fits
- *Undo* after taking songs out of the queue or a playlist, deleting a playlist, or removing a favourite
- The volume, with a finger along the right edge of the player
- Uplink: Wi-Fi only, your own options for yt-dlp (with a guard, and a strict list), nightly updates, solver scripts,
  signing in with a `cookies.txt`, files without cover and tags, and the engine that spools up and cools down
- Lyrics that are inside a song's file
- Mixes by genre, and deleting several songs at once
- Podcasts and long mixes go on where you left them
- Radio near you, and logos for your own stations
- Assistants can play songs by name, and other apps can ask Uplink for something. Unless you allow more, you
  tap *TRANSMIT* yourself
- Sharing what you listen to with Hub Connect S, if you turn that on
- A welcome tour, what's new, and a report for GitHub if the app closed by itself

### Removed
- Nothing

### Changed
- The search finds playlists, artists and albums too
- Swap can send music videos
- Needs Perigree v0.35.0

## v0.8.1

### Added
- After restoring a backup, *Settings → Archive* lists the songs that weren't found

### Removed
- Nothing

### Changed
- Restoring a backup finds music videos too, and those from your playlists and favourites count as music
- Restoring the same backup again completes your playlists instead of adding them twice
- Backups say which songs are videos
- On computers, songs are no longer taken for videos

## v0.8.0

### Added
- Videos: a tab in the library with every video on your phone, newest first. Tap to watch, hold for more
- A player for them: two taps skip 10 seconds or pause, a finger up or down changes brightness and volume, subtitles,
  whole or filled screen, a small window, and the next video or the one before
- Videos in Uplink as MP4 or MKV, up to 4K, with subtitles. Autopilot does it with one tap on *Video*
- Live feeds: hear or watch a link without saving it, and keep it if you like it
- Videos as music: those from Uplink join your songs and shuffles, and any other video or folder if you say so.
  *Watch* in Now Playing goes on with the picture where the sound is, and back

### Removed
- Nothing

### Changed
- *Gestures & tips* has the gestures for videos
- Needs Perigree v0.34.0

## v0.7.0

### Added
- *Edit info & cover* in a song's menu: title, artist, album, and a cover from any picture. The file stays as it is,
  but the notification shows yours too
- Backups: playlists, favourites, plays, lyrics, changed info, stations, settings and your own backdrop in one file.
  Those of the first Stellar Disc can be restored too, and the other way around
- Import of `.m3u` playlists
- Listening stats: plays, hours, when you listen, and your top songs and artists

### Removed
- Nothing

### Changed
- Longer messages are shown in full
- Needs Perigree v0.33.0

## v0.6.0

### Added
- All backdrops of the original for the player: 8 drawn ones, 13 photos, and one of your own
- The ink theme: paper or charcoal, in red, blue or pure ink, with comic lettering
- A settings page with visuals, audio, Uplink, archive and system
- Pure black, stars that stand still, and starting with the library
- One song fading into the next, for 2 to 8 seconds
- Going on by itself when Bluetooth headphones or a car connect
- Gestures & tips, and credits

### Removed
- The small settings sheet, because everything in it is on the new page

### Changed
- The FX rack goes back to the settings if you came from there
- Needs Perigree v0.32.0

## v0.5.3

### Added
- Nothing

### Removed
- Nothing

### Changed
- Changing between AAC and MP3 stations is as quick as between two of the same kind
- Stations begin a little sooner
- A station's title can't get stuck on the one before
- Needs Perigree v0.31.1

## v0.5.2

### Added
- AAC radio stations play

### Removed
- Nothing

### Changed
- MP3 stations that took a minute to begin should begin within several seconds
- If a station hangs up, it's tuned in again by itself
- A station that refuses you shows the code it answered with
- Needs Perigree v0.31.0

## v0.5.1

### Added
- If the phone closes the app by itself, the app says why when you open it again. The settings can copy it

### Removed
- Nothing

### Changed
- A radio station that can't be reached says so, and why, instead of tuning in for good. Slow ones get a minute and more
- Stations with an old `http` address are tried with `https` too
- The list of Icecast shows stations of many providers, and others every day
- Tapping another station while one is still tuning in doesn't hold up the app anymore
- Needs Perigree v0.30.0

## v0.5.0

### Added
- FX rack, in the settings and under the speed button: an equalizer with ten presets, bass, surround, loudness,
  reverb, balance, speed and pitch. Save your own sounds and come back to them. Everything stays after a restart
- Volume leveling, which evens out loud and quiet songs
- A widget in three sizes, with the cover, a heart, and buttons for the song before, play and the next one. They work
  without opening the app, even if it isn't running, and again after the phone was restarted

### Removed
- Nothing

### Changed
- The speed is kept when you close the app
- The notification shows the name of a radio station, and not its address
- Needs Perigree v0.29.0

## v0.4.0

### Added
- Radio: stations from Radio Browser, SomaFM and Icecast, by name, genre and country, with their pictures and what's on.
  Keep favourites, add stream links of your own, and find the last ones again
- Swap: give a playlist and its songs to another device with Stellar Disc S, without the internet. Scan a QR code or type
  the code; the one who shares has to allow it. You see first what is new, what you may have and what you have, and it
  goes on after a broken connection
- Share a playlist as a list of links, as text or a QR code, and get such a list with Uplink. The original understands it
- Save a playlist as an `.m3u` file

### Removed
- Nothing

### Changed
- The buttons on the front page slide sideways, because there are four now
- A song with the same file name as another one gets a name of its own
- Needs Perigree v0.28.0

## v0.3.0

### Added
- Uplink: songs from links, one at a time or whole playlists, with Autopilot or every dial. Share a link to the app
  from anywhere, choose a playlist for it, and play it on arrival
- Uplink leaves out songs that are in your library already, also when they came from somewhere else
- YouTube sign-in for when it's needed, and updating yt-dlp from inside the app
- Lyrics: they go along with the song, and touching a line jumps there. Find them online, search by hand, paste them
  or take them from a file. Swipe up on the disc to open them
- Real sound bars and automatic lyrics, in the settings. Both are off at first

### Removed
- Nothing

### Changed
- The app is larger, because Python, FFmpeg and yt-dlp are in it now

## v0.2.0

### Added
- Your own playlists, on the front page and in the library: make, rename, pin and delete them
- "Save as playlist" for albums, artists, folders, mixes and the lists that make themselves
- Mixes from your listening: time of day, On repeat, Most listened to, Forgotten in time, Least listened to,
  Never played, Second chances, Fresh arrivals, and a deep dive into your most played artist
- Select: pick several songs, then play, shuffle, queue, favourite or add them to a playlist
- Hide a folder, from the folder or from a song, and bring it back in the settings

### Removed
- Nothing

### Changed
- The menu of a song scrolls, and has your playlists in it
- "1 track" instead of "1 tracks"

## v0.1.2

### Added
- Nothing

### Removed
- Nothing

### Changed
- Changing songs no longer freezes the picture: the next song gets ready in the background
- The queue is saved when nothing moves
- Needs Perigree v0.27.0

## v0.1.1

### Added
- Music goes on when you swipe the app away while it plays

### Removed
- Nothing

### Changed
- Scrolling, swiping and Now Playing are much smoother
- Covers load in the background, and a star is on the disc until its cover is there
- Picks and listening history are worked out when nothing else moves
- The app no longer closes when Android makes a new screen for it
- Needs Perigree v0.26.0

## v0.1.0

### Added
- The first stage of Stellar Disc in Perigree: front page, library, Now Playing, mini player, queue,
  random rotation, shuffle, repeat, favourites, pinned songs, sleep timer, speed, and nine color themes
- Buttons in the notification and on the locked screen, with a heart and shuffle
- Japanese and Korean letters, and many Chinese ones
- Versions for Windows and Linux from the same code

### Removed
- Nothing

### Changed
- Nothing
