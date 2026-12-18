# Deep Links

Moonfin answers `moonfin://` links, so a launcher, a remote button remapper, a home automation app or a shortcut can jump straight to a screen. Links work on Android phones and tablets, Android TV and Fire TV, iOS, macOS, Windows and Linux. Apple TV and the web version don't support them.

A link works whether Moonfin is already open or not. If nobody is signed in yet, Moonfin holds on to the link until you sign in and reach Home, then opens it.

## Supported links

| Link | What it opens |
|---|---|
| `moonfin://home` | Home |
| `moonfin://item?id=ITEM_ID` | The item's detail page |
| `moonfin://play?id=ITEM_ID` | The item's detail page, and starts playing it |
| `moonfin://library?id=LIBRARY_ID` | A library, the same way its entry in the navigation opens it |
| `moonfin://favorites` | Favorites |
| `moonfin://search` | Search |
| `moonfin://search?query=TEXT` | Search, with that text already filled in |
| `moonfin://settings` | Settings |
| `moonfin://live-tv` or `moonfin://live-tv/guide` | The Live TV guide |
| `moonfin://live-tv/recordings` | Live TV recordings |
| `moonfin://party?code=CODE` | A watch party invite. Moonfin makes these itself when you share a party, see [Watching together](User-Guide#watching-together-watch-parties) |

`ITEM_ID` is the server's ID for a movie, episode, series or anything else. In Jellyfin's web client it's the `id=` in the address bar on a detail page. `LIBRARY_ID` is the server's ID for a library, which Jellyfin's web client shows in the address bar while the library is open. If the library isn't on the server you're using, the link opens Home. The `library`, `favorites`, `settings`, plain `search` and plain `live-tv` links are new in 3.2.

Encode search text the way you'd encode any URL query, for example `moonfin://search?query=star%20wars`.

Moonfin ignores any other link. It opens as usual if it was closed, and stays on the current screen if it was already open.

## Opening as a specific user

`home`, `item` and `play` links take an optional `userId`, the server's ID for that user. Jellyfin shows it as `userId=` in the address bar when you open a user under **Dashboard > Users**. Moonfin switches to that user before it opens the link, so you skip the profile screen.

- It only works for a user who is already signed in on this device.
- It never gets around a PIN, the setting that asks for a password at every sign in, or Kids Mode. A `home` link asks for the PIN or takes you to the sign in screen. An `item` or `play` link skips the switch and opens for whoever is signed in, or whoever you pick on the profile screen.
- If that user is saved on more than one server, Moonfin can't tell which one you mean, so it skips the switch the same way.

These links also take a `serverId`, but that's Moonfin's own ID for a server you've added, and other apps can't see it. Leave it out.

## Trying a link

On Android you can fire a link from a computer with adb:

```
adb shell am start -a android.intent.action.VIEW -d "moonfin://search?query=alien"
```

When a link has more than one parameter, wrap it in both kinds of quotes, or the device's shell cuts it off at the `&`:

```
adb shell am start -a android.intent.action.VIEW -d '"moonfin://play?id=ITEM_ID&userId=USER_ID"'
```

From an Android app or launcher, start a view intent with the link:

```kotlin
startActivity(Intent(Intent.ACTION_VIEW, Uri.parse("moonfin://home")))
```

On Windows and Linux, Moonfin registers the link the first time it runs, so open it once before you test there.
