# Making apps for RPK

You need an RPK computer. Everything below runs on it with the `rpk` command, which comes with the system.

## 1. Start an app

```sh
rpk new "Star Tap" --id com.yourname.startap        # a web app (HTML, CSS, JavaScript)
rpk new "Star Tap" --template backend --id ...      # web page + a background helper
rpk new "Star Tap" --template backend-rust --id ... # web page + a compiled Rust helper
rpk new "Star Tap" --template native --id ...       # a native program
```

Pick an app id of your own, such as `com.yourname.appname`. Ids starting with `com.rpk` or `org.rpk` are RPK's.

Add your developer name to `manifest.json`:

```json
"developer": "Your Name",
```

## 2. Try it

```sh
rpk dev "Star Tap"       # runs it straight from the folder, asks for its permissions
rpk check "Star Tap"     # checks the manifest and the permissions it asks for
```

Ask only for the permissions the app really needs: `rpk perms` lists them all with their risk level.
Apps asking for high-risk permissions get a closer review.

## 3. Pack it

```sh
rpk pack "Star Tap" startap.rpk
rpk install startap.rpk  # install it like a store app and use it for a while
```

## 4. Send it to Mega Store

Open **[Submit an app](https://github.com/PaulAnthonyWinstonWilliams9/rpk-store/issues/new?template=submit-app.yml)**
(a free GitHub account is needed) and fill it in:

- **Developer name**: shown on all your apps in Mega Store. People can search for it and open your developer page.
  The name belongs to your GitHub account from your first submission, so nobody else can publish under it.
- **Package**: GitHub won't take a `.rpk` file, so zip it or rename it to `.tgz`. Up to 25 MB.
- **Screenshots**: up to 5 PNGs, ideally 1280x800.

Every submission is checked and reviewed by hand. Once it's accepted, the app shows up in Mega Store on every
RPK computer, and the issue is closed.

**Updates:** raise `version` in `manifest.json`, pack again and send a new submission from the same GitHub account,
with the same app id.

## The rules

- **Your own work.** No copies of other apps or games, their names, characters or art.
- **RPK design.** Items open with a single click. No pop-up windows: ask for input inside the app.
- **Honest.** Nothing hidden, no data the user isn't told about, nothing that pretends to be part of the system.
- **Light look.** All RPK apps use the same light look. Use the built-in UI kit (`rpk://system/ui.css` and `rpk://system/ui.js`,
  which the template already loads).
