# RPK Mega Store

This is the online catalog behind **Mega Store**, the app store built into the RPK desktop.
Every RPK computer reads this repository through GitHub Pages
(<https://paulanthonywinstonwilliams9.github.io/rpk-store>) to find, install and update apps,
widgets, browser extensions, wallpapers and pointer themes.

![Mega Store: Discover](docs/screenshots/discover.png)

## What's in the store

| Kind | Count | Examples |
|---|---|---|
| Apps and games | 12 | Calculator, Clock, Notes, WebX, Communicate, Gridburst, Snake, Solitaire, Kizuna Plaza, DeskMate, TuneTube, Tsuzuki |
| Widgets | 14 | Clock, Sticky Note, Web Search, Launcher, Desktop Buddy, Day & Date, Month, CPU Meter, Memory Meter, Drives, Network Meter, Battery, Weather, System Info |
| Browser extensions | 5 | Mega Shield, Reader Mode, Night Pages, Clean Links, Video Speed |
| Wallpapers | 17 | Interactive flights that follow the mouse (Sky Rush, Galaxy Spin, Warp Drive, Event Horizon, Storm Rider), live scenes (Lagoon, Ember, Prism, Starfield, Meadow Hills, Contour), pictures and wallpaper packs |
| Pointer themes | 4 | Pebble Light, Dark, Ocean and Sakura |

## A look around

### Browse all
Every app on one page, with category filters. Tap **+** to put several apps in a queue and install them in one go.

![Browse all](docs/screenshots/browse-all.png)

### App page
Size, version, permissions and screenshots of the app before you install it.

![App page](docs/screenshots/app-page.png)

### Wallpapers
Still pictures, wallpaper packs and live wallpapers that animate behind your windows.
Once installed, they show up in **Settings › Wallpaper**, ready to use.

![Wallpapers](docs/screenshots/wallpapers.png)

### Widgets
Small live tiles for the desktop. They sit behind your windows and never clutter the app menu.

![Widgets](docs/screenshots/widgets.png)

### Browser extensions
Add-ons for the RPK Browser, each installed in one step.

![Browser extensions](docs/screenshots/extensions.png)

### Pointer themes
Mouse pointers for the desktop and all apps. Once installed, they show up in **Settings › Displays › Pointer**.

![Pointer themes](docs/screenshots/pointer-themes.png)

## Make an app

Anyone with an RPK computer can make apps for Mega Store. See **[DEVELOPERS.md](DEVELOPERS.md)**, then send your app
with the **[Submit an app](https://github.com/PaulAnthonyWinstonWilliams9/rpk-store/issues/new?template=submit-app.yml)**
form. Your developer name is shown on your apps, and people can search for it in the store.

## How it works

```
index.json        the catalog: every item with its version, size, permissions, SHA-256 and listing art
index.json.sig    Ed25519 signature of index.json
packages/         the .rpk / .xpi packages
icons/            item icons, named by their checksum
screens/          store screenshots and banners
docs/             this README's pictures (not read by the store)
```

- **Signed:** an RPK computer only accepts `index.json` if its signature matches the store key that
  ships with the system. Every package's SHA-256 is checked against the index before anything is installed.
- **No rollback:** the index carries a `generated` time. A computer refuses an index that is older than one
  it has already seen.
- **Checked before listing:** every package is validated when the store is built: manifest, the `rpk check`
  safety check, icon format and safe archive paths. Apps that ask for high-risk permissions are flagged for review.
- **HTTPS only:** packages, icons and screenshots are downloaded over HTTPS. Icons are cached by checksum.

## Publishing (maintainers)

The store folder is generated. Don't edit `index.json` or the package folders by hand.

```sh
# put the new or updated .rpk in ~/rpk/packages, then:
rpk-publish build      # check, list and sign everything
rpk-publish verify     # check it the way RPK computers do
rpk-publish upload     # commit + push; GitHub Pages serves it about a minute later
```

A submission from the form is taken with `rpk-publish take <issue number>`. It downloads and checks the package and
screenshots, and records the developer name. A name and an app id stay with the GitHub account that sent them first.
Then run build, verify and upload, and close the issue.

Packages over 95 MB can't go in this repository (GitHub's 100 MB file limit). Host them elsewhere with
`rpk-publish build --packages-url`.

The screenshots above were taken with Mega Store running against this catalog.
