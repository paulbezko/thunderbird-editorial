# Editorial for Thunderbird

A type-led look for Thunderbird: black on white (or off-white on black), hairlines instead of boxes, and one orange signal for what's new. Light and dark switch automatically with your system.

![Editorial, light](screenshots/Main%20Light.png)
![Editorial, dark](screenshots/Main%20Dark.png)

| Writing, light | Writing, dark |
|---|---|
| ![Compose window, light](screenshots/New%20Email%20Light.png) | ![Compose window, dark](screenshots/New%20Email%20Dark.png) |

> **Personal setup, shared as-is.** This is the theme I use every day. It's tested on Windows 11 with a current Thunderbird release. It isn't actively supported, so fork it freely and adjust it to your setup.

## What it changes

- **Top bar:** full-width bar, underline search on the right, text tabs with an ink underline.
- **Folder pane:** *Mailboxes* (unified folders, flattened) and *Accounts*. No folder icons, an orange square marks the current folder, plain counts.
- **Message list:** large folder title, an *All · Unread · Starred · Attachment* filter row, and flat two-line cards with hairlines. Unread mail gets an orange square and a bold sender. Starred mail becomes **pinned**, with a pushpin and a faint tint. In unified views, each account gets a colour strip.
- **Reading pane:** a text action strip; `SENDER · date`; the subject as a headline; `from → to`; spam warnings shown as a ruled line.
- **Email text:** Instrument Sans, 15px, 1.6 line height, with headings kept below the subject size. Designed newsletters keep their own layout and colours.
- **Compose window:** a solid **Send** button, text actions, small-caps labels, underline fields, and no formatting bar (use Ctrl+B / I / U).
- **Dark mode:** follows Windows (Settings → Personalization → Colors).

## Install

1. **Allow custom stylesheets** (one time): *Settings → General → Advanced settings (Config Editor)*, then set
   `toolkit.legacyUserProfileCustomizations.stylesheets` to `true`.
2. **Use the system theme:** *Add-ons and Themes → Themes → System theme — auto*.
3. **Copy the files:** *Help → Troubleshooting Information → Profile Folder → Open Folder*, then copy the `chrome` folder from this repo into it. Replace any existing `chrome` folder; back it up first if you have one.
4. **Restart Thunderbird.**

## Recommended settings

These are set in *Advanced settings*:

| Setting | Value | Why |
|---|---|---|
| `mail.addressDisplayFormat` | `2` | Senders show as names only ("Rentola.nl" rather than "Rentola.nl \<address\>") |
| `mail.threadpane.cardsview.rowcount` | `3` | The default. The spare third row becomes padding around two-line cards |

Elsewhere in Thunderbird:

- **Filter row:** press **Ctrl+Shift+K** once to switch the quick filter bar on. Thunderbird remembers it.
- **Pinned on top:** in each folder, use *View → Sort by → Date, Descending*, then *View → Sort by → Starred, Descending*.
- **Account colours:** set these in *Account Settings → (account) → Account colour*. Muted tones work best, such as `#111111`, `#8a857c`, `#b08d57`, `#3d6b8c` and `#5f7a5c`. Avoid orange, which is used for unread mail.
- **Account names:** give accounts short names, such as *Personal* or *Work*. Thunderbird shows the account name next to the From address when you compose.
- **Compose menu bar:** in the compose window, use *View → Toolbars → Menu Bar* to hide it. **Alt** still shows it.
- **Writing font:** double-click `chrome/fonts/InstrumentSans.ttf` to install it in your system, then pick it under *Settings → Composition → Font*.

## Customising

All colours are tokens at the top of `userChrome.css` (`--ed-ink`, `--ed-bg`, `--ed-accent`, …), with the dark values at the end of the file. Change the accent in both places and everything follows.

## Known limitations

- **"All" in the filter row is a label, not a button.** Click an active filter again to return to All.
- **No "3 new" counter in the list header.** Thunderbird doesn't expose the unread count to CSS, so this would need an add-on.
- **The compose window's title bar is drawn by the OS**, so it follows your system's accent and transparency settings.
- **Spacing is tuned for Windows at 100% density.** A few values, such as the 48px top bar and the spaces strip offset, may need adjusting on macOS or Linux, or with compact or touch density.
- **Thunderbird changes its internal layout between releases**, so things can break after an update. Fixes are welcome as pull requests, but no promises.

## Uninstall

Delete (or rename) `userChrome.css` and `userContent.css` in your profile's `chrome` folder and restart Thunderbird.

## Credits and licence

- Theme: MIT. See [LICENSE](LICENSE).
- Font: [Instrument Sans](https://github.com/Instrument/instrument-sans), SIL Open Font License 1.1. See [chrome/fonts/OFL.txt](chrome/fonts/OFL.txt).
