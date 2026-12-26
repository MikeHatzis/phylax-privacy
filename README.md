# Phylax privacy policy

*Last updated: 26 December 2026. Applies to Phylax for Firefox and Phylax for Chrome, Edge and Brave.*

Phylax works entirely on your computer. It makes no network requests, has no servers and no analytics, and sends nothing to the developer or to anyone else.

## What Phylax handles

| Data | What it is used for | Where it is kept |
|---|---|---|
| Your Phylax password | Checked when you unlock or change settings. The password itself is never saved: only a salted PBKDF2-SHA256 hash is. | In the browser, on your computer |
| Addresses of open tabs and of pages opened while locked | Compared with the sites you chose to lock, and used to take you back to a page after unlocking. | In memory, or in the browser's session storage, until you unlock or close the browser |
| Your settings, including the sites you list | To lock what you asked for | In the browser, on your computer |
| Date, time and result of the last 50 unlock attempts | Shown to you in the settings | In the browser, on your computer |

Phylax does not read the content of pages, what you type in them, or your history.

If you list sites under "Clear sites on lock", Phylax deletes their cookies and local storage when it locks. It does not read them.

## Sharing

None. No data is sold, shared or transferred, and none is used for advertising or for any purpose other than locking your browser.

## Deleting your data

"Clear log" in the settings removes the unlock log. Removing Phylax from the browser deletes everything it saved.

## Changes and contact

Changes to this policy appear on this page, with a new date. Questions: [open an issue on GitHub](https://github.com/MikeHatzis/phylax-privacy/issues).
