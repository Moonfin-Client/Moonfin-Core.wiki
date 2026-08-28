# Features

The full feature list, section by section. Playback and downloads have their own pages: [Playback and Codecs](Playback-and-Codecs) and [Downloads](Downloads).

## Setup Wizard
- A first run wizard after sign in that asks how the app should look, covering the navbar position, the media bar style, the home row style, and the detail screen style
- Every choice has a live preview built from your own library artwork rather than a description
- It only asks about things it can't work out on its own, and skips anything you have already chosen
- The answers are saved as one batch at the end instead of one push per tap

## Cross-Platform Experience
- One Flutter codebase spanning phones, tablets, desktop, Android TV, Apple TV, web, and Samsung TV
- Responsive navigation tuned for touch on mobile, pointer and keyboard on desktop and web, and D-pad and remote on TV
- Reworked Siri Remote glide navigation on Apple TV
- An optional gamepad navigation mode, off by default, that lets a connected game controller move focus and select items outside of games
- Play and Resume on the item long press menu, so something can be started without opening it first
- Settings search that finds screens and individual settings, shows where each result lives, and jumps straight to it
- Platform-specific build and release scripts for Android, Android TV, iOS, Apple TV, Linux, macOS, Windows (x64 and ARM64), web, and Tizen (Samsung TV)

## Ebook & Audiobook Support
**Ebooks** - Read EPUB, MOBI, AZW/AZW3, and PDF directly in-app. Comic archives (CBZ, CBR, CB7, CBT) render with two-page spread on desktop, zoom/pan, and page caching. Reader themes include Light, Dark, and Sepia.

**Audiobooks** - Play M4B and multi-file audiobooks with chapter navigation, position bookmarks, and resume tracking. Download entire audiobooks for offline listening with the same quality presets as video.

Books and audiobooks download in their **original format** - no transcoding.

## Retro Games
- Browse and play retro game libraries hosted by the Moonbase server plugin, right inside the app
- Native libretro playback on Android, desktop, iOS, and Apple TV, with an EmulatorJS web player as a fallback
- Hardware gamepad, keyboard, on-screen touch, and Siri remote input, plus save states that sync across devices
- Controller remapping with a capture screen that reads your actual controller, on Android and desktop
- Arcade support through FBNeo, with the server matching ROMs against pinned FBNeo and MAME data files
- See [Retro Games](Retro-Games) for setup, cores, and platform support

## Casting and Session Control
- Native Google Cast, DLNA, and AirPlay integration paths
- Playback controls with track selection, delay adjustments, and picture-in-picture support
- Queue/next-up behavior that works across local and remote playback states

## Messages From Your Server Admin
- Messages your admin sends through Moonbase arrive in a messages window rather than a dialog that blocks the app
- An unread badge on the navigation, with a Mark all as read action
- Markdown is supported, and the order your admin set is kept
- Links inside a message are held to web addresses before they reach the system launcher
- The messages button is off by default and turned on under navigation settings

## Integrated Admin Panel
- Built-in admin dashboard screens directly in the client
- Server operations views for settings, users, libraries, logs, devices, and analytics
- An Identify dialog for admins to match items to the correct metadata
- Reduced context switching when managing a server from a mobile or desktop client

## Browsing Libraries
- A local search field finds items inside a library without leaving it
- Quick Return jumps back to the top, through the back button on a controller or a floating button on desktop and mobile
- Group By options for Movie and TV libraries, including Decade, Genre, and Parental Rating
- Libraries can scroll horizontally instead of as a grid
- Sorts for Date Added, Date Episode Added, Premiere Date, Rating, Runtime, Critic Rating, Community Rating, Last Played, Play Count, Artist, Track Number, Genre, and Folders First, with each library only offering the ones its items can answer
- Filters for In Progress, Unreleased, Trailers, Extras, Theme Songs, Theme Videos, picture quality, DVD, Blu-ray and ISO sources, year ranges, audio language, and subtitle language, plus a Clear Filters button

## Multi-Server Unified Library
- Connect to multiple Jellyfin and/or Emby servers simultaneously under one UI
- Unified library view merges content from all servers - browse, search, and play without switching
- Libraries display as "Library Name (Server Name)" when multiple servers are active
- Aggregated Continue Watching, Next Up, and Latest rows pull from every connected server
- Toggle unified mode on or off per preference. It works independently per server type

## Playlists
- Every playlist type shows up, including music, audiobook, book, photo, and mixed playlists
- Group by Type option with per-type filters in the library display settings
- Chapter markers work when playing from a playlist
- Playlists can resume where you left off and show watched state on their tracks

## Featured Media Bar
- Rotating featured hero content on the home screen with rich backdrop presentation
- Six layouts to choose from: Moonfin, MakD, Bookshelf, Gallery, Banner, and Aya
- Aya is a rounded hero with the title logo, an ambient background taken from the artwork, expanding focus, and slide transitions
- Can feature your Collections or trending and library content, with optional in-bar trailer previews
- Includes quick-glance metadata like ratings, genres, runtime, and overview

## Themes and Theme Store
- OLED Mode renders true black backgrounds for deeper blacks and richer artwork on OLED screens
- A full theming system with a built-in Theme Store to register, browse, and manage themes
- An in-browser theme editor for building and previewing themes, with sync back to the server plugin
- Navbar icon color cycling and a range of bundled themes, including Neon Pulse

## Cinema Mode and Segment Skipping
- Cinema Mode pre-rolls and intros play before content and are excluded from progress reporting, for both movies and TV episodes
- Media segment handling for intros and credits, with skip intro and skip credits controls
- Skip buttons can hide themselves automatically instead of sitting on screen for the whole segment
- A skip action can be set per media segment type rather than one setting covering all of them
- SponsorBlock integration to skip sponsor and promo segments during trailer playback

## Discovery with Seerr
- Seerr lives inside the normal media details screen, with request status, request actions, and Seerr rows alongside everything else
- Titles that are not in your library open the same details screen, showing the Cast and Seerr tabs
- Continuing TV series can be requested again as new seasons arrive, and seasons you already have are marked
- Optional Seerr discovery rows on the home screen, including Trending, Popular, Upcoming, Recently Added, and Requests
- Browse by Genres, Studios, and Networks, with request status overlays and media type badges
- HD and 4K requests can be made independently
- Your requests show as a poster grid on desktop and TV, with a progress bar for anything still downloading that reports real byte counts and how much is left
- Seerr navigation and settings hide automatically when a Seerr instance is not configured

## SyncPlay
- Group watch support with synchronized playback across participants
- SyncPlay entry points are available in app navigation and settings-driven controls
- Built for shared viewing sessions while preserving local playback controls

## Personal Ratings
- Rate an item as a like or dislike, out of five stars, or as a score out of ten, and the style you pick is what the rest of the app speaks
- Your rating shows in the ratings row on the detail screen alongside the other sources
- Libraries can be sorted by My Rating, which the Moonbase plugin serves since neither server has that sort of its own
- Libraries can be filtered by liked or disliked
- A rating set while offline is queued and synced when you reconnect
- Works on Emby servers as well as Jellyfin

## Ratings Integration (MDBList + TMDB)
- Optional MDBList ratings support with multiple rating sources shown in item details, including Roger Ebert
- Episode ratings are routed through TMDB where available
- Rating display can be customized through settings, with a reset button to restore the defaults

## Trickplay and Media Segment Controls
- Trickplay previews while scrubbing, shown as a single thumbnail, a filmstrip of the frames either side of where you are, or full screen
- Preview size, distance from the seekbar, and whether the preview slides along with your scrub position are all configurable, with a live preview in settings you can drag
- Frames are prefetched so scrubbing stops waiting on the network
- Works on Emby servers as well as Jellyfin, using the preview images the server already generates
- Media segment handling for intros, credits, and other detected segments, with a skip action set per segment type
- Playback controls remain consistent across streaming and offline scenarios

## Live TV & DVR
- Built-in Live TV browsing and playback screens
- Embedded CEA-608/708 closed captions display during Live TV on all platforms
- Electronic Program Guide (EPG) style scheduling views
- DVR recordings and schedule management interfaces integrated in-app

## In-App Trailer Previews
- Trailer playback support directly in-app from item detail contexts
- Uses resilient trailer source resolution for better playback reliability
- Lets users preview content without leaving the Moonfin experience

## Player Time Labels
- Six configurable slots around the progress bar, above and below it on the left, center, and right
- Each slot shows time elapsed, time remaining, the wall clock time the item ends at, or nothing
- Separate layouts for the video and music players

## Advanced Playback Controls
- Fine-grained subtitle and audio delay adjustment during playback
- Pre-playback track selection and ongoing track control support
- Show, hide, and reorder player OSD buttons and details screen action buttons per device type, synced across devices
- Includes features like still-watching flow support and next-up handling

## Home Row Customization
- Reorder and toggle home sections (for example, Continue Watching, Next Up, Latest)
- A Max Days in Next Up setting controls how far back Next Up reaches
- Home row preferences are compatible with plugin-backed sync workflows
- A customization profile reset button restores the defaults
- Lets users tailor discovery layout to their personal viewing habits

## Parental Controls & PIN
- PIN code configuration support for sensitive settings/actions
- Parental controls include configurable content/rating restrictions
- Works alongside account and preference-level customization paths

## Diagnostics
- Crash reports are captured on the device and uploaded to your own server, never anywhere else
- Reports are written at capture time so a hard kill loses nothing, and they are held until a server that accepts them is reachable
- A switch in Diagnostics settings stops reports ever leaving the device, while capture itself stays local
- Playback diagnostics name who declined direct play, the device's video codec capabilities, and the subtitle track mapping

## Automatic Update Checks
- Built-in app update checks with configurable cadence behavior
- Surfaces update availability in-app to reduce manual version tracking
- Designed to keep clients current across supported platforms
