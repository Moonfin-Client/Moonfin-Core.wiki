# Features

The full feature list, section by section. Playback and downloads have their own pages: [Playback and Codecs](Playback-and-Codecs) and [Downloads](Downloads).

## Setup Wizard

A first-run wizard after sign-in asks how the app should look: where the navigation goes, the style of that bar, the media bar style, the home row style, and which of the ten detail screen styles to use. It ends with a pick from the four built-in themes and a short tour.

- Every choice shows a live preview built from your own library artwork rather than a description
- The last step has an optional Playback languages section under the themes, for the audio language, preferring the default audio track, the subtitle language and the subtitle mode. Only what you change is saved
- When the server doesn't have Moonbase, the last step also has **Add Moonbase to your server**, which lists what it adds. Jellyfin admins can install it and restart the server right from there, and everyone else gets a link to the install guide
- It only asks about things it can't work out on its own, and skips anything you have already chosen
- The answers are saved as one batch at the end instead of one push per tap
- Settings > About > Run setup again brings it back with every question

## Cross-Platform Experience

One Flutter codebase spans phones, tablets, desktop, Android TV, Fire TV, Apple TV, and web.

- Navigation tuned for touch on mobile, pointer and keyboard on desktop and web, and D-pad and remote on TV
- Reworked Siri Remote glide navigation on Apple TV, with a Touchpad swipe sensitivity setting
- On Apple TV, **Allow Clickpad Seeking** under Playback > Player picks when Left, Right and swipes on the clickpad seek: Always, When controls are showing, or Only while paused. Otherwise the first one brings up the controls
- A bottom bar on phones and tablets in three styles. Dock is a floating pill with labels, Split gives Search its own button and shrinks to the active tab while you scroll, and Strip is an edge to edge bar the content fades into. Up to three tabs can be pinned between Home and You, and the You tab opens a hub with everything else. It's the default navigation on phones and tablets, except in the web app
- A top bar in three styles and a sidebar in three styles, under Appearance > Navigation Bar. **Top Bar Style** has Classic, Tabline, which is plain text tabs with a line under the active one, and Atlas, where a tab opens a panel with shortcuts and artwork. **Sidebar Style** has Classic, Reel, a wheel that turns through the destinations, and Mosaic, a panel of tiles with library artwork
- **Surprise Me**, a navigation button that asks a few quick questions, like movie or show, genre and how much time you have, and picks something from your library. **Not this one** picks again, and when nothing fits it drops an answer and says so
- **App Icon**, under Appearance, has twelve icons to pick from on iPhone, iPad, Apple TV, Android and Android TV
- Your own profile picture. Upload or remove one from the account menu on phones and computers, or pick from a set of 185 people and animals, which works on TVs too and needs Moonbase 3.2. Plex keeps profile pictures on plex.tv, so it isn't there
- Home Screen widgets on iPhone and iPad for Continue Watching, Next Up, Recently Added and Favorites, and a Continue Watching widget for the Lock Screen. They update when the app runs
- UI Scaling from Small up to Great-Grandparents, the largest size, for anyone who wants bigger text and buttons
- An Apple TV Top Shelf that shows your latest media or a Moonfin banner, and clears when you sign out
- A keyboard shortcut list on computers under Settings > About > Keyboard shortcuts. Pressing ? or F1 on any screen, including over a playing video, shows the keys that work there
- An optional gamepad navigation mode, off by default except on Apple TV, so a connected controller can move focus and select items outside of games
- Play, Resume and Restart on the item long-press menu, so something can start without opening it first
- Settings search that finds screens and individual settings, shows where each result lives, and jumps straight to it
- Settings grouped into Account, General, Appearance, Playback, Storage, Integrations and About. On TV and desktop Settings fills the screen, with the categories in a pill beside the search box
- A live preview in Settings of the screen each setting changes: Home, the details page, the player, libraries, the Calendar and the TV search keyboard. Focusing or hovering a choice shows it before it's saved. TV and desktop show the preview beside the list, and phones show it above the list, with an eye button to hide it
- Four keyboard styles on TV under Settings > General > Keyboard Style: Native, the TV's own keyboard, Classic, Glass, and Docked, the default, which fills the bottom of the screen. A key inside the keyboard switches style on the spot
- Settings that sync through Moonbase catch up when you come back to the app, not only when it starts
- Platform-specific build and release scripts for Android, Android TV, iOS, Apple TV, Linux, macOS, Windows (x64 and ARM64), and web

## Plex

Moonfin signs in to Plex Media Server as well as Jellyfin and Emby.

- Add Server > **Sign in with Plex**, with a code to enter at plex.tv/link, a QR code on TV, or your Plex password. Typing a Plex server's address opens Plex sign-in too
- Plex Home users each sign in with their own access to the server
- Every address the server lists is tried each time Moonfin starts, local first and relays last, so the connection follows you between home and away
- Home, libraries, search, collections and playlists, Live TV and DVR, and playback that direct plays or goes through Plex's transcoder
- Your playlists show up as a library of their own, and Folder View lists the real folders on the server
- Casting to Chromecast
- Downloads are always the original file
- With Moonbase for Plex, the companion service that runs next to Plex Media Server, Settings Sync, MDBList and TMDB ratings, themes, server messages, notifications, Seerr, Smart Search, poster labels, the Calendar with reminders, Watch Parties, similar titles, IMDb, TMDB and custom list rows, the seasonal row, anime markers and retro games work too. Audiobook bookmarks and notes and personal ratings need Jellyfin or Emby, and the admin panel, SyncPlay and Quick Connect aren't available on Plex
- Moonfin finds Moonbase for Plex on its own at the Plex server's address, on port 32500. If it runs somewhere else, set Settings > Account > Settings Sync > **Moonbase Address**
- Seerr signs each viewer in with their own Plex account through Moonbase for Plex, as long as Seerr uses Plex sign-in

## Silo

Moonfin signs in to Silo through Silo's own API, with its household profiles, its requests and its Watch Party.

- Add Server > **Server Address** with Silo's address, which is port 8090 with Silo's Docker Compose setup or 8080 without Docker. If you enter Silo's Jellyfin-compatible address instead, Moonfin offers to connect to Silo directly, or **Keep Jellyfin** adds it as a Jellyfin server. Silo servers on your network show up under Discovered Servers, except on web
- Sign in with a password, or with **Sign in with a code**, which shows an 8-digit code and a QR code that opens Silo's approval page with the code filled in. **Approve a sign-in**, in the account menu and the phone's bottom bar hub, lets a signed-in device approve another one
- Household profiles open Who's watching with Silo's avatars, and each profile keeps its own progress, favorites and limits. Locked profiles ask for their PIN, and unticking **Remember PIN on this device** makes that profile ask every time the app starts or you switch to it
- Home, libraries, search, collections and playback, with Silo deciding between direct play, remux and transcode. Skip intro, credits and recap, trickplay, chapters and theme music work on every player and over Chromecast, AirPlay and DLNA, and Silo's own curated rows can be added under Home Screen > Rows
- Downloads in original quality or the qualities Silo converts to, with artwork and subtitles, and progress that syncs back once you're online
- Ratings, personal collections and their order, and Hide from Continue Watching and Next Up are saved on Silo itself, so every device follows them
- Requests, your watchlist and the admin request queue use Silo's own requests, with no Seerr needed. A request that failed can be removed
- Report an issue from a title's details page, and follow your reports on the Requests page's Issues tab
- **Sync to audio** in the subtitle menu has the server listen to the audio and move the subtitles to match
- Moonbase for Silo is optional. With it, settings sync, admin defaults, server messages, themes, and MDBList and TMDB ratings and reviews work like they do on Jellyfin. Install it from Plugins > Catalog in Silo's admin pages
- Messages, pause and stop from Silo's dashboard work while you're watching. When an admin ends your playback, the player closes and says why instead of playing on from its buffer
- Live TV, music, playlists, SyncPlay, remote control, the admin panel, retro games, books, audiobooks, 4K requests, anime markers and custom rows aren't available on Silo

## Detail Screen Styles

Ten layouts for the page a title or person opens on, picked in the setup wizard or under Appearance > Details Page > Details Screen Style. Frost is the default on TV and desktop, and Modern on phones and tablets.

- **Classic**: the original layout, with everything centered in one stack
- **Modern**: a responsive cinematic layout with tabs
- **Spotlight**: a hero over a full-bleed rotating backdrop, with Play and a few actions up front and the rest behind More Actions. Summary cards take the place of tabs and open pop-up grids. Person pages lead with a filmography still and keep library titles and Seerr titles on separate cards
- **Nouveau**: full screen, with every section stacked down the page instead of behind tabs
- **Minimalist**: artwork, one play button and the episodes. Collections open in it too. Anything it doesn't cover, such as a person or an album, opens in Spotlight
- **Stage**: the poster up front, with Play under it and the details beside it
- **Premiere**: the title centered over a full-screen backdrop, with the buttons and ratings under it and every other section further down the page
- **Quick Look**: a drawer over the screen you were on, or a sheet on phones, with Play and the basics. **Open full page** takes you to Modern
- **Frost**: the title in a glass window over its blurred art, with tabs under the buttons for Overview, Episodes, Cast & Crew, Extras, More Like This and Details. The Details tab includes the file name
- **Marquee**: lit tabs over the title, a ticket to play, and each part of the page behind its own tab. It covers people, albums, books and playlists too

Every style but Classic and Marquee shows playlists in Modern, and Nouveau also opens albums, artists, books and audiobooks there. Stage, Premiere, Quick Look and Frost cover movies, shows, seasons, episodes, videos and collections, and open people, albums and books in Modern. A collection shows its cast and crew and a Remove from Collection menu, and a big one loads 50 titles at a time. If you never picked a style, TV and desktop moved from Modern to Frost in 3.1.0.

Every style shares a few things:

- A Metadata Row you can reorder and trim, synced through Moonbase, including upcoming episode air dates from Sonarr with TMDB as a fallback. **Show Full Date** shows the full release date instead of the year
- Action Buttons on Screen sets how many buttons show before the rest fold into More Actions
- Sections hides parts of the page, such as chapters, extras, More Like This or the Seerr sections. It only lists what the current style draws, one switch hides a section in every style, and the choice is kept per kind of device and synced through Moonbase
- TMDB user reviews for movies and series after More Like This, when the Moonbase plugin has a TMDB key
- A trailer picker with thumbnails when a title has more than one trailer
- A season's tab opens the season's page, and an episode's menu has **Go to Season**. Frost has a Collections tab
- A **Server** button when a title is on more than one of your servers, to switch between the copies. The version picker shows each version's length and file size
- Show pages include the extras from your season folders
- **Toggle Media Description Visibility** hides the description on movies, shows, seasons, episodes or collections, each on its own
- **Show Original Title** shows a title's original name in place of the translated one, under it or in parentheses. Libraries have the same setting
- **Shuffle Backdrops** and **Backdrop Duration**, 5 to 30 seconds, for pages with more than one backdrop. Not on Plex
- **Minimalist Episode Details** adds each episode's description, runtime and progress to Minimalist
- **Recommendation System** picks what More Like This shows. **Hybrid** puts your server's picks first and fills the rest with Moonfin's

## Ebook & Audiobook Support

**Ebooks:** read EPUB, MOBI, AZW/AZW3, and PDF in the app. Comic archives (CBZ, CBR, CB7, CBT) render with a two-page spread on desktop, zoom and pan, and page caching. Reader themes include Light, Dark, and Sepia. The EPUB reader turns pages, with a Scroll switch for continuous scrolling, and keeps your position in sync with Jellyfin in the same format jellyfin-web uses. Comic and PDF progress syncs with your server too.

- **Books** can be searched, open footnotes in a pop-up, keep their own font with the **Book** choice, and show two pages side by side on a wide screen
- **Comics** fit by page, width or height, zoom with a TV remote, and offer **Read next issue** at the end
- **PDFs** turn one page at a time, have thumbnails to jump around with, can be searched, and open with a password when they need one

Book libraries come in three styles under Settings > Appearance > Libraries > **Book Library Style**: Classic, Bookstore (the default) and Reading Room.

**Audiobooks:** play M4B and multi-file audiobooks with chapter navigation, position bookmarks, and resume tracking. Download whole audiobooks for offline listening.

Books and audiobooks always download in their original format, with no transcoding.

## Retro Games

Browse and play retro game libraries hosted by the Moonbase server plugin, right inside the app. See [Retro Games](Retro-Games) for setup, cores, and platform support.

- Native libretro playback on Android, desktop, iOS, and Apple TV, with an EmulatorJS web player as a fallback
- Gamepad, keyboard, on-screen touch, and Siri remote input, plus save states that sync across devices
- Controller remapping with a capture screen that reads your actual controller, on Android and desktop
- Arcade support through FBNeo, with the server matching ROMs against pinned FBNeo and MAME data files
- Hardware rendering for native cores on Android, so N64 plays on Shield and Fire TV Cube class devices
- Game library rows on Home show each game's box art in its real shape, with a clean name, a description and an in-game backdrop, and open the game. They need Moonbase 3.1.1
- Emulator settings can be changed before a game launches
- Battery saves sync between devices along with save states, on the native player and EmulatorJS
- Your own RomM account can be linked when a game library is backed by RomM, so saves for RomM games carry over to and from RomM's own player
- PlayStation discs as a loose cue/bin, a `.zip` or a `.7z`, with plugin 2.5.0. `.7z` works on Emby too with Moonbase 3.1.0
- Touch controls laid out per console on phones and tablets, with analog sticks for PS1, N64 and PSP and the DS lower screen, plus a Game orientation setting for playing in portrait

## Casting and Session Control

- Native Google Cast, DLNA, and AirPlay integration. DLNA works on Android too, and can pause, seek and resume
- Remote Control for other Jellyfin apps on your server, with a D-pad, OK, Back and Home for moving around their menus, and a Search button that types into the other device from your phone's keyboard
- Other Jellyfin apps can steer Moonfin in return: pause, seek, volume, mute, audio and subtitle tracks, D-pad navigation and search on every platform, and fullscreen on desktop
- On Android phones, **Remote playback notification** under Settings > General, off by default, shows media controls in the notification shade while another device on your account plays. Tapping it opens Remote Control on that device
- Playback controls with track selection, delay adjustments, and picture-in-picture support
- Queue and next-up behavior that works across local and remote playback

## Android Auto and CarPlay

Play your music and audiobooks from the car's screen.

- **Android Auto** opens on Listen Now, with artist pages, book chapters and a Downloads tab
- **CarPlay** lays your music and books out as shelves and rows of covers, with your progress in each book

## Achievement Badges

A native view of the third-party Achievement Badges plugin for Jellyfin, under Settings > Integrations > Achievement Badges. The entry appears once the server answers, and Emby servers don't have it. Moonbase isn't involved.

- Your rank, a badge showcase, and badge pages with progress and suggested titles to watch
- Daily and weekly quests, each with one reroll
- A score bank, power-ups (XP Boost, Double Credit, Streak Freeze), and a shop for avatars and rank titles
- Stats, a leaderboard, a recap, library completion, and an activity feed
- Unlock notifications, a banner when you earn a badge, following the plugin's own per-user setting
- Friends and chat, when the plugin has friends turned on: who's online and what they're watching, friend requests, blocking, and one to one and group chats with photos and emoji. An optional Friends button in the navigation counts requests and unread messages

## Anime Markers

When your server admin turns them on in the Moonbase plugin, anime episodes and seasons carry small markers.

- Filler, Recap, Mixed, Manga Canon and Anime Canon, so you can tell which episodes move the story along
- Subbed, Dubbed or Subbed/Dubbed, going by the audio tracks in the file
- They show on episode and season cards, on the detail screen, and on the Next Up card in the player

## Messages From Your Server Admin

Messages your admin sends through Moonbase arrive in a messages window rather than a dialog that blocks the app.

- An unread badge on the navigation, with a Mark all as read action
- Markdown is supported, and the order your admin set is kept
- Links inside a message are held to web addresses before they reach the system launcher
- The messages button is off by default and turned on under navigation settings

## Notifications

Settings > Integrations > **Notifications** has every alert in one place, whether or not your server has Seerr. It needs Moonbase on Jellyfin and Emby, and Moonbase for Plex 3.2 on Plex. It isn't there on Silo.

- **New Media Added** tells you about new movies and episodes. With Moonbase 3.2 you can pick the libraries, and **New Episodes** can cover all shows or only the ones you watch
- **Recordings** tells you when a recording you scheduled finishes or fails, on Jellyfin and Emby with Moonbase 3.2
- **Request Updates** and **Issue Updates** when Seerr is set up, plus **New Request Notifications** for people who manage requests
- **Quiet Hours** holds phone notifications and sends one summary when they end. It needs Moonbase 3.2
- **Party alerts** for watch parties you can join
- **Notification History** keeps what you were sent. It needs Moonbase 3.2
- **Send Test Notification** checks that alerts reach your devices
- Phones and tablets get push notifications. Computers and TVs show a banner while Moonfin is open

## Integrated Admin Panel

Manage your server without leaving the client.

- Views for settings, users, libraries, logs, devices, and analytics, grouped into Overview, Library, Playback, People and System
- A search across every admin setting, with a Save and Discard bar for unsaved edits
- It's there for admins on phones, tablets, desktop and web, on Jellyfin and on Emby 4.9 and later
- An Identify dialog for admins to match items to the correct metadata

## Browsing Libraries

- A local search field finds items inside a library without leaving it
- Quick Return jumps back to the top, through the back button on a controller or a floating button on desktop and mobile
- Group By options for Movie and TV libraries, including Decade, Genre, and Parental Rating
- Libraries can scroll horizontally instead of as a grid
- Folder View, right under Show Alphabet in a library's Sort & Filter, lists the library one folder at a time. Home Videos and libraries with no type start in it, and each device remembers the choice per library
- Music video libraries show just your videos, and can be filtered by genre
- Titles Under Posters, under Settings > Appearance > Libraries, turns off the title and details under library cards and syncs through Moonbase
- **Hide Watch Progress** and **Hide Unwatched Count**, in the same place, take the progress bar and the unwatched episode badge off library posters
- Video Library Style, in the same place, picks the header of movie, show and playlist grids: Classic, the original, Modern, with search and labeled Sort, Group and Show pills in one bar, or Docked, with everything in a side panel on TV and desktop and a floating bottom bar on phones
- Music Library Style picks Classic, Quick Access or Immersive, the default
- An A to Z scrub rail on phones to jump to a letter
- Show Libraries Individually, under Settings > Appearance > Navigation Bar, gives every library its own button instead of the Libraries menu
- Library Order sets the order of your libraries for My Media, the recently added rows and the navigation, saved to your server account so other apps follow it too
- Sort & Filter has a Clear for each category, and a search box on any list of ten or more values, so a TV remote can undo one filter without scrolling the whole panel

<details>
<summary><b>Advanced:</b> every sort and filter</summary>

- Sorts for Date Added, Date Episode Added, Premiere Date, Rating, Runtime, Critic Rating, Community Rating, Last Played, Play Count, Artist, Track Number, Genre, and Folders First. Each library only offers the sorts its items can answer.
- Filters for In Progress, Unreleased, Trailers, Extras, Theme Songs, Theme Videos, picture quality, DVD, Blu-ray and ISO sources, year ranges, audio language, and subtitle language, plus a Clear Filters button.

</details>

## Multi-Server Unified Library

Connect to multiple Jellyfin and Emby servers at the same time, under one UI.

- The unified library view merges content from all servers, so you browse, search, and play without switching
- Libraries display as "Library Name (Server Name)" when multiple servers are active
- Continue Watching, Next Up, and Latest rows pull from every connected server
- Search covers every signed-in server, with each result labeled by its server
- Unified mode can be toggled on or off, independently per server type
- **Merge Movie and TV Show Libraries**, under Appearance > Libraries with Multi-Server Libraries on, shows one Movies and one TV Shows library for all your servers, Plex and Silo included. A title several servers hold is listed once with a badge, and marking it watched or a favorite changes it on each server

## Playlists

- Every playlist type shows up, including music, audiobook, book, photo, and mixed playlists
- A Group by Type option with per-type filters in the library display settings
- Chapter markers work when playing from a playlist
- Playlists can resume where you left off and show watched state on their tracks
- A **Playback queue** button in the video player shows what's coming up in the playlist
- View Details on a playlist item's menu opens its page, and Back returns to the playlist

## Featured Media Bar

Rotating featured content on the home screen with rich backdrop presentation.

- Six layouts to choose from: Moonfin, MakD, Bookshelf, Gallery, Banner, and Aya
- Aya is a rounded hero with the title logo, an ambient background taken from the artwork, expanding focus, and slide transitions
- **Source** picks Random, Recently Added, Recently Released or New Releases, drawn from the libraries and collections you pick. New Releases covers new series, seasons, episodes and movies
- **Sort Order** keeps the source's own order, shuffles it, or sorts by date added or release date. **Followed Series First** puts series you've started or marked as favorite in front
- Watched titles stay out of the bar when **Hide Watched** is on for your Home rows
- **Overlay Color** and **Overlay Opacity** change the panel behind the text in the Moonfin and MakD styles
- Labels flag New Series, New Season, New Episodes or New Movie, and name the new episodes, or say how many seasons there are if you haven't started the show. **New Episode Window** and **New Movie Window** set how long each counts as new, and **Show Tagline** adds the movie's tagline under New Movie
- In-bar trailer previews under **Trailer Preview**, off by default
- Shows quick-glance metadata like ratings, genres, runtime, and overview, with its own Ratings settings apart from Home rows and the details page
- External Lists mixes titles from the IMDb and TMDB charts and your custom rows into the bar, or fills it with them
- Peek Home Rows shows the top half of your first row along the bottom of the bar on TV and desktop

## Themes and Theme Store

- OLED Mode darkens backgrounds and makes artwork a little richer. Vivid makes backgrounds true black, and Subtle gets close
- Four built-in themes, Moonfin, Neon Pulse, Glass and 8-Bit Hero, plus themes your server admin uploads and community themes from the Theme Store. The store shows each theme's colors before you save it, and Saved Themes lists your server's themes next to the ones you saved
- Version 2 themes can change looks, fonts, nav bars, card focus and layout as well as colors. The built-in themes use the same options, so a community theme can look like Neon Pulse in another color. See [Themes](https://github.com/Moonfin-Client/Plugin/wiki/Themes) in the Plugin wiki
- Themes can also lay out the details page, a person's page and Home's media bar piece by piece, including in the style of the Moonfin, MakD, Aya or Banner bar. **Use the Theme's Layout** under Details Page and Home Screen > Media Bar turns them on, and the layout question turns it on for you. [What each app draws](https://github.com/Moonfin-Client/Plugin/wiki/Themes#what-each-app-draws) covers what Moonfin draws on each device, and [Theme Authoring](https://github.com/Moonfin-Client/Plugin/wiki/Theme-Authoring) lists every field
- **Preview** in the theme picker and the Theme Store tries a theme without saving it. Keep picks it, and Revert or Back puts yours back
- A theme with its own layout asks before it changes yours, and **Restore my previous layout** puts back what it replaced. The copy Restore uses stays on the device and never syncs
- **Focus Border Color** has a Theme Default that follows the theme's focus color, and the details tab ring follows Focus Border Color
- If a device can't find the theme you picked, it looks on your server and in the Theme Store, and otherwise shows your last built-in theme. It never clears your pick
- A theme editor served by Moonbase and at [moonfin.io/theme-editor](https://moonfin.io/theme-editor), with Colors, Looks, Styles, Arrange and Review sections. Arrange lays out the screens, starting from any of the built-in media bars if you like. It exports version 2 themes, shows warnings as you work and previews your theme in the real Moonfin Web app on TV, desktop and phone layouts, with your own library or a sample one. See [The theme editor](https://github.com/Moonfin-Client/Plugin/wiki/Themes#the-theme-editor)
- Navbar icon color cycling
- Seasonal effects on Home: Snow, Christmas, Fireworks, Confetti, Spring Petals, Fireflies, Falling Leaves, Halloween, Valentine's Day, Easter, Pride, Lunar New Year and Diwali, with a Light, Normal or Heavy density. They pause behind the screensaver and respect the system's reduce motion setting
- Focus Follower: with Halloween, Valentine's Day, Fireworks, Christmas, Easter, Pride, Lunar New Year or Diwali on, a holiday piece like Halloween's planchette follows the focused card on TV Home and takes the mouse pointer's place on desktop Home. It's on by default and can be turned off under Settings > Appearance > Seasonal Effects

## Loading Animations and Screensaver

- A custom loading animation under Appearance > Loading Animation: the Moonfin logo, a spinner, the runner, or moon phases, in one of nine spots or bouncing around the screen, with its own size, speed and optional text
- Skeleton placeholders while content loads
- Page Transitions and Navigation Speed under Appearance, and Modern Cards Transition Speed under Appearance > Home Screen, on desktop and TV
- A screensaver on TV with grouped settings and a live preview. It shows library art filtered by content type, library, collection, genre and age rating, or a black or gradient backdrop (Moonfin, Calm, Neon Pulse, Aurora), with an optional Moonfin logo, clock or runner that has its own speed, position and size. Its settings sync through Moonbase
- **Show During Music and Audiobooks** lets the screensaver start while audio plays, so cover art doesn't sit on screen for hours
- **Let TV Sleep After**, under Appearance > Screensaver, hands the TV back after 15 minutes to 2 hours of no use. Android TV closes Moonfin so the TV's own screensaver and sleep take over, keeping the resume point of anything paused, and Apple TV hands the screen back to tvOS

## Cinema Mode and Segment Skipping

- Cinema Mode pre-rolls and intros play before movies and TV episodes, and are excluded from progress reporting
- Cinema Mode Skip Button, off by default, shows a Skip button for ten seconds on each pre-roll longer than that
- Skip intro and skip credits controls, with a skip action settable per media segment type
- Skip buttons can hide themselves automatically instead of sitting on screen for the whole segment
- SponsorBlock integration to skip sponsor and promo segments during trailer playback

## Discovery with Seerr

Seerr lives inside the normal media details screen, so requesting something new feels the same as opening something you already have.

- Titles that aren't in your library open the same details screen, showing the Cast and Seerr tabs
- Continuing TV series can be requested again as new seasons arrive, and seasons you already have are marked
- Optional Seerr discovery rows on the home screen: Trending, Popular, Upcoming, Recently Added, and Requests
- Browse by Genres, Studios, and Networks, with request status overlays and media type badges
- HD and 4K requests can be made independently
- Collection pages can list the titles you don't have yet, each with a badge that opens its request page, when Show Missing Collection Items is on
- Season tiles show their Seerr availability, when Show Seerr Availability Badges is on
- Your requests show as a poster grid on desktop and TV, with a progress bar for anything still downloading that reports real byte counts
- A download that's stuck says why, from Radarr or Sonarr itself, and admins can **Get a different release**. Before anything downloads, a request says what the arr is waiting on: **Searching indexers**, **Not found yet** with when it last searched, **Not available yet**, or the date it comes out. The full set needs Moonbase 3.1.1
- Seerr settings show whether your server can send push notifications and whether this phone or tablet is registered for them, and **Send Test Notification** sends one to check. The test needs Moonbase 3.1.1
- Seerr navigation and settings hide automatically when a Seerr instance isn't configured

## Calendar

A calendar of what's coming up in Sonarr and Radarr and what aired recently, with what's already in your library marked. It needs Moonbase 3.1.0 on Jellyfin and Emby, with Seerr linked to Sonarr or Radarr, or Moonbase for Plex with Sonarr or Radarr set in its admin page. See [Calendar](https://github.com/Moonfin-Client/Plugin/wiki/Calendar) on the Moonbase wiki.

- A **Calendar** button sits next to Seerr in the navigation. On a phone it's in the **You** menu, and it can be added as a bottom bar tab
- Two styles. **Agenda** lists each day, and on TV and desktop the screen is split in half with a preview of the selected entry. **Countdown** leads with a timer to the next thing to air, over rows of what's coming up this week and what's ready to watch
- **Full calendar** opens a month grid with the picked day's entries beside it, or below it on a phone
- Tags for series premieres, new seasons and finales, plus **In library**, and **Missing** for anything that aired but isn't on the server
- Play what's on the server, open the series or movie, or open the Seerr page of anything you don't have, with an optional **Request** button
- **Remind me** on phones and tablets sends a notification when an episode or movie lands in your library (Jellyfin, Emby and Plex)
- Filters for episodes, movies, specials, cinema, digital and physical releases, libraries and unmonitored titles, and **My shows** for the series you favorited or started
- **Spoiler safe** hides episode titles and stills for shows you're behind on
- The Upcoming rows on the home screen can end with a **See all** card that opens the month, and the end of an episode can say when the next one airs
- **Date Format**, under Settings > General > Clock, shows calendar and release dates as Locale Default, Month / Day or Day / Month

## Smart Search

Search with a plain sentence, like "90s movie about a kid pulled into a board game", and a **Smart Search** row leads the results. Your server admin turns it on in the Smart Search tab of the Moonbase plugin, see [Smart Search](https://github.com/Moonfin-Client/Plugin/wiki/Smart-Search) on the Moonbase wiki.

- It works on searches of two words or more. One word searches the normal way
- With a TMDB key and Seerr on the server, a second row adds titles you don't have yet, ready to request
- It runs on your server with a small model, so what you type never leaves it
- It works on Jellyfin, Emby and Moonbase for Plex

## Poster Labels

Labels like 4K, DV, HDR10+, Atmos or DTS on movie and episode cards, set up by your server admin in the Moonbase plugin, along with their own style, shape, colors and an optional icon or flag.

- They show across Home, libraries, favorites, search and episode lists, and update when the admin changes them
- **Poster Labels** under Settings > Appearance turns them off for you. It only shows when your server has labels for you

## Watch Parties

Watch a movie or episode with other people on your server, each on your own device, with everyone kept in step. The rooms are hosted by Moonbase 3.1.0 on Jellyfin and Emby, by Moonbase for Plex, and by Silo itself. Your server admin's side is on [Watch Parties](https://github.com/Moonfin-Client/Plugin/wiki/Watch-Parties) on the Moonbase wiki. Watch Parties are on by default, unless you'd turned SyncPlay off before.

- Start a party from the Watch Parties screen, or with **Watch with group** on a movie or episode page
- Join from the list of open rooms, the **Watch Parties** row that leads Home while parties are running, a room code, an invite link, or a party alert
- Invite people with a short code or a link. Phones and computers copy the link, and TVs show a QR code to scan with a phone. The link opens a page with **Open in Moonfin**, which takes Moonfin straight into the party
- A lobby that can vote on what to watch, with everyone shown as Ready or Joining
- When the host goes to the next episode, or it starts by itself, the whole room goes with them
- Everyone starts in their own audio language and can pick their own track
- The start waits for everyone's player, 10 seconds at most, then counts down 3, 2, 1
- Toasts that name whoever paused, resumed or skipped, a status for everyone (In sync, Catching up, Buffering or Not watching), chat and six reactions. TVs add quick replies, and a phone held upright shows the chat under the video
- The host can hand over the room, remove people, let everyone control playback and put a PIN on the room
- **Party alerts**, off by default, tell you when someone on your server starts a party you can watch, with a push notification on phones
- You only see, and can only join, parties for something you're allowed to play
- On Jellyfin, SyncPlay is still there. Its groups are listed next to watch parties, each labeled, and **Start parties with** picks which kind you start. Without the Moonbase plugin, Jellyfin uses SyncPlay alone, and Emby and Plex have no watch parties
- On Silo, the same button opens Silo's own rooms, with no Moonbase needed. You get room codes, the lobby, voting and host controls, and the host can resume from the earliest point anyone reached. With Moonbase for Silo, the host can also pick subtitles for everyone and members show their avatars. Chat, reactions, the room list and the Home row aren't on Silo
- On iPhone, iPad, Apple TV and Mac, Watch Parties work in both the **Standard** and **Native Apple style** video players

How to use it is under [Watching together](User-Guide#watching-together-watch-parties) in the User Guide.

## Personal Ratings

Rate an item as a like or dislike, out of five stars, or as a score out of ten. The style you pick is what the rest of the app speaks.

- Your rating shows in the ratings row on the detail screen alongside the other sources
- **Rating Intervals** lets stars and scores go up in whole, half or quarter steps
- Libraries can be sorted by My Rating and filtered by liked or disliked, which the Moonbase plugin serves since neither server has that sort of its own
- A rating set while offline is queued and synced when you reconnect
- Works on Emby servers as well as Jellyfin, and on Silo, where ratings save as Silo's own stars and the My Rating sort reads them. Plex doesn't have them

## Ratings Integration (MDBList + TMDB)

- Optional MDBList ratings with multiple rating sources shown in item details, including Roger Ebert
- Episode ratings routed through TMDB where available
- Rating display customizable through settings, with a reset button to restore the defaults
- **Rating Badges**, under Appearance > Details Page > Ratings, is off by default, so the details page shows ratings as plain text. Home rows and the media bar have their own switches

## Trickplay and Media Segment Controls

Trickplay previews show while scrubbing, as a single thumbnail, a filmstrip of the frames either side of where you are, or full screen.

- Preview size, distance from the seekbar, and whether the preview slides along with your scrub are all configurable, with a live preview in settings you can drag
- Frames are prefetched so scrubbing stops waiting on the network
- Pause While Scrubbing decides whether seeking pauses playback or keeps it running
- Works on Emby servers as well as Jellyfin, using the preview images the server already generates

## Live TV & DVR

- Built-in Live TV browsing and playback
- Embedded CEA-608/708 closed captions during Live TV on all platforms, picked from the subtitle menu
- An EPG-style program guide that fits more channels on screen, fades programs that have ended, marks programs that started before the visible window, and shows program artwork, episode titles and numbering
- Category filters (Movies, Series, Sports, News, Kids, Premiere, Favorites) that cover the whole lineup
- The guide opens on the channel you watched last. Rewind and Fast forward page through it on a TV remote, and so does holding Up or Down
- A quick channel changer on TV: press Up during live playback, or pick Channels next to Guide, for a strip of channel cards in guide order that wraps around
- An optional Live TV button in the navigation, off by default
- A stalled channel recovers on its own with up to three paced attempts, showing Reconnecting while it works and a Retry card if it can't. On-demand transcodes that run dry get the same limited retries
- Rewind and Jump to Live on channels whose stream keeps at least a minute of rewind window, with Media3 on Android and on iPhone, iPad, Mac and Apple TV
- A record button in the Live TV player for the program or its whole series
- Record Series asks for All Episodes, Episodes Not Already Recorded or New Episodes Only, and Series Settings changes it later
- An optional On Now section of its own in the Home rows, off by default
- DVR recordings and schedule management in-app, for accounts that are allowed to record
- When you tune to a channel that's recording, **Watch from the start** plays the program from its beginning
- With Moonbase 3.2, Recordings can show **Mine** or **Everyone**, badges say who each recording belongs to, and **Add to My Recordings** shares one someone else set up. Canceling a recording other people want warns you first. This is on Jellyfin and Emby
- A fullscreen button in the Live TV player on desktop and web

## In-App Trailer Previews

Play trailers right in the app from the detail screen, with resilient trailer source resolution for better reliability. YouTube trailers play at up to 1080p and keep their original soundtrack rather than one of YouTube's automatic dubs.

## Player Time Labels

Six configurable slots around the progress bar, above and below it on the left, center, and right. Each slot shows time elapsed, total duration, time remaining, the wall clock time the item ends at, the current time, or nothing. The video and music players have separate layouts.

## Advanced Playback Controls

- Fine-grained subtitle and audio delay adjustment during playback
- Pre-playback track selection and ongoing track control
- Show, hide, and reorder player OSD buttons and details screen action buttons per device type, synced across devices
- Still-watching flow and next-up handling
- **Quick Subtitle Toggle** turns subtitles on and off with one press, and **Subtitles on Short Rewind** shows them for a moment when you go back 30 seconds or less. Both are under Settings > Playback > Subtitles and off by default
- **Swipe to Seek** on phones and tablets, and a tap with two fingers to play or pause
- **Buffer Ahead**, under Quality & Decoding, loads up to the whole video in advance for a weak connection
- **Show Playback Stats**, in the playback information, keeps your connection and buffer on screen over the video, on Android and Apple devices
- Two subtitle tracks at once on every player, after turning on Settings > Playback > Subtitles > Secondary Subtitles
- An Episodes button in the player with season tabs for every episode of the season you're watching
- A mini player on macOS, Windows and Linux that keeps the video playing in a bar along the bottom while you browse
- Crop black bars finds letterbox bars encoded into the picture, crops them and fills the screen, on Windows, Linux and Android. Recrop Interval can scan again every 1, 5 or 10 seconds for films that change aspect ratio, and a manual recrop says whether it found black bars
- Windows plays every title in mpv's own window by default, which keeps motion smooth and sends HDR to the display untouched. Video Renderer can switch to the native window for HDR only, or to the in-app path. Linux on Wayland has the same choice, and uses the native window for HDR only by default
- Upscaling for SD, 720p and 1080p video on Apple devices, with a mode for anime, and HDR tone mapping on Apple TV and Mac. See [Playback and Codecs](Playback-and-Codecs#upscaling-and-tone-mapping-on-apple-devices)
- Transcode Audio Codecs has the server convert only the audio codecs you pick, such as DTS, while the video plays untouched
- A Passthrough output choice on Android TV between the system packer and the app's own, for receivers where passthrough is silent or glitchy, with a third option for TrueHD alone
- An audio delay you set once for every video on Android, Windows and Linux, and a **Night Mode** that evens out loud and quiet sounds
- Fifteen subtitle colors for the text, its outline and the background, with a separate style for HDR
- Bold Text, Text Stroke Width, a Text Shadow with its own intensity, offset and blur, and a choice of 10 Google Fonts for subtitles under Settings > Playback > Subtitles > Subtitle Customization. A font downloads the first time you pick it
- The subtitle delay opens at the top of the player, with a timeline of the track's lines sliding past the playhead, and the controls step aside while it's open. The native Apple player has it too
- Chapter Marks, off by default, mark where each chapter starts on the seek bar
- **Hide Controls After**, under Settings > Playback > Player, keeps the controls up for 1, 3 or 5 seconds after your last press. It's 5 seconds by default everywhere
- **Dim Controls in HDR**, in the same place, dims the controls by up to 70% while HDR plays, since white looks far brighter next to HDR video
- Playback speeds up to 5x for video and 3x for music and audiobooks. Apple devices keep video at 2x
- Volume up to 150% on Windows and Linux
- A movie or episode that loses its connection retries for about two minutes and picks up where it was, with Reconnecting on screen
- The remote's subtitle and audio buttons open those menus in the video player, and a second press closes them
- Holding Left or Right on a TV remote seeks in steps that grow from the skip length to 30, 60 and 180 seconds, and stops when you let go or after 10 seconds
- Holding Space on a keyboard plays at 2x until you let go, like a press and hold on touch
- **Show Description on Pause**, under Playback > Player, shows the title's description as soon as you pause, up to 8 lines, the same on every platform
- A **Picture-in-picture** button in the web player pops the video out into the browser's floating window

## Home Row Customization

- Reorder and toggle home sections, for example Continue Watching, Next Up, and Latest
- **Row Type**, under Appearance > Home Screen, picks Classic, Modern or Carousel, which puts a large details panel under each row's posters. Carousel is the default on TV. The choice under **All rows** covers every row, and any row can pick its own style and image type instead of following it
- A Max days in Next Up setting controls how far back Next Up reaches
- A seasonal row of holiday movies from your library, with Seerr suggestions when Seerr is set up, for New Year's, Valentine's Day, Easter, Pride, Halloween, Thanksgiving, Christmas, Lunar New Year and Diwali. Each holiday can be switched off, the country follows the device unless you pick one, Show All Year keeps a row up outside the holiday dates with a different holiday each day, and it needs the Moonbase plugin
- Home rows and the media bar each have their own Ratings section, apart from the details page
- A Default Action for Continue Watching and Next Up can make selecting a card start playing right away
- Home Screen Backdrop picks Off, Full Screen, Corner or Top on TV and desktop
- **Hide Watch Progress** and **Hide Unwatched Count**, under Appearance > Home Screen, take the progress bar and the unwatched episode badge off Home row posters
- **Hide Watched**, under Home Screen > Row Options > Recently Added and Released, takes watched titles out of Recently Added and Recently Released. It starts from your server's own "Hide played in latest" setting and keeps it in step
- IMDb, TMDB, Watching on MDBList, seasonal and Upcoming rows have no on and off switches of their own. They're listed under Rows whenever your server can fill them. The Upcoming Movies and Upcoming Series rows need Moonbase 3.1.0 or Moonbase for Plex
- MDBList, JustWatch and TMDB rows show what's popular, including what's trending on Netflix, Prime Video, Disney+ and other streaming services. The Rows editor groups outside lists by source. The JustWatch and TMDB rows need Moonbase 3.1.1
- **Modern cards on My Media row** is off by default, so My Media shows landscape thumbnails unless you turn it on
- Home row preferences sync through the plugin
- A reset button restores the defaults

## Parental Controls & PIN

- PIN code protection for sensitive settings and actions. With the Moonbase plugin, a sign-in PIN follows you to your other devices, and the device keeps a copy for when the server can't be reached
- Blocked ratings, under Settings > Account > Parental Controls, work as a ceiling: blocking a rating blocks everything stronger too, and ratings Moonfin can't rank sit in their own list and only block themselves
- Blocked titles are hidden everywhere, including search, suggestions, favorites, libraries, folders, the media bar and multi-server rows, and they won't open or play. Episodes go by their series rating
- Blocked ratings are stored per server and per user

### Kids Mode

Kids Mode turns Moonfin into an app for children and locks the way out behind its own PIN, set fresh each time from Settings > Account > Kids Mode.

- A Home of its own that says hello, with big buttons for **My Shows**, **My Movies** and **My Games**, one big card to carry on watching, new movies and the shows they watch most
- Shows and movies as big pictures, most watched first. **Spell it** opens a big A to Z pad, and **Say it** searches by voice, except on Linux, Apple TV and Fire TV
- Show and movie pages with one big play button and every episode as a numbered picture, without ratings or admin, download, delete and request buttons
- A player with big buttons, a star progress bar, a switch for words on screen, a button for the spoken language and an Up Next card
- With Moonbase 3.2, a server admin can pick the shows, movies and games a child sees, and name the grown-ups they can ask. **Ask** in the child's settings sends them a message, and **Approve** on their own device turns Kids Mode off. Not on Silo
- Settings collapse to the way out, and admin, Seerr, Live TV, Watch Parties and the libraries menu leave the navigation
- Links into admin, Seerr or Live TV land back on Home
- Wrong PINs cost a growing wait after five tries, up to 15 minutes
- It's off by default and doesn't sync to other devices

### Time's Up

When a Jellyfin account has an access schedule and its time runs out, Moonfin shows **Time's up** with the account's name and when it can be used again, counting down the last hour.

See [Parental controls and Kids Mode](User-Guide#parental-controls-and-kids-mode) for the how-to.

## Offline Downloads

The full details are on [Downloads](Downloads).

- Auto-download for series you follow, keeping a set number of unwatched episodes and removing watched ones after a delay you choose. It checks when Moonfin connects or comes back to the front, when the server adds episodes, when you tap Check now, and in the background on iOS and Android
- A Downloads home with an Active Downloads tab, a screen per show, a storage strip, search, and sorting by size, name or date added
- Smart downloads on phones and tablets keep the next episodes of a show you're watching downloaded and delete each one once it's watched
- Remove Watched Downloads deletes movies and episodes you downloaded yourself once you've watched them, with a Keep Downloaded switch to protect a title or series. Its **Ask me** choice asks each time you finish a download whether to delete it, keep it for good or ask again next time
- Series, seasons and collections can download just what you haven't watched
- Original quality downloads show their transfer rate and time left, and a computer picks them up where they stopped after you quit the app
- Smaller qualities are listed by bitrate, and your server picks the best video format the device can play
- A download that won't fit is refused before it starts
- The Downloads button in the navigation only appears once something is saved

## Diagnostics

Crash reports are captured on the device and uploaded to your own server, never anywhere else. See [Collecting Logs](Collecting-Logs) for how to capture a report.

<details>
<summary><b>Advanced:</b> how capture works</summary>

- Reports are written at capture time, so a hard kill loses nothing, and they are held until a server that accepts them is reachable
- A switch in Diagnostics settings stops reports ever leaving the device, while capture itself stays local
- Playback diagnostics name who declined direct play, the device's video codec capabilities, and the subtitle track mapping
- On Android 11 and later, a crash, ANR, failed start or memory kill from the previous run is reported on the next launch, and Android 12 and later add the crashing thread and its last error logs

</details>

## Privacy

What Moonfin keeps and where is on [Where Your Data Is Stored](Where-Your-Data-Is-Stored), and the privacy policy is at [moonfin.io/privacy](https://moonfin.io/privacy).

- Push notifications only start when your server can send them. Moonfin skips the notification token when notifications are off and deletes it when the last account signs out
- A self-signed certificate you allow is only trusted for your own servers
- SponsorBlock lookups are hashed, so the video you're watching isn't sent
- Logs scrub server addresses, IP addresses and tokens, and the server token stays out of Android TV's Watch Next, preview channel and car screen artwork links
- Moonfin opts out of Android's cloud backup
- The cast SDK waits until you cast instead of starting at launch
- The web app loads its streaming library, CanvasKit and fallback fonts from its own build instead of outside servers

## After Hours

A hidden arcade of five small games made from Moonfin itself. Press **Version** under Settings > About seven times to open it.

- **Buffer Run**, an endless runner with the loading screen's runner
- **Fast Forward**, a three-lane dash through a theater lobby
- **Cable Crawl**, a snake game with an HDMI cable
- **Case Stack**, a stacker of Blu-ray cases from your own library
- **Pixel Purge**, a brick breaker where the play button bounces off the seek bar

They work with a remote, a keyboard or touch, and phones turn to landscape while you play. Each game keeps a top 3, on your server with Moonbase 3.1.0 or on the device otherwise.

## Automatic Update Checks

The app checks for updates on a configurable cadence and surfaces availability in-app, so you don't have to track versions yourself.
