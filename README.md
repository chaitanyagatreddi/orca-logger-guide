# orca logger: setup guide

orca logger is a small Chrome extension. It records the upvotes, subreddit joins and shares you do by hand on Reddit, and sends them to orca. It never clicks anything itself.

Works in **Chrome** and **Brave**. Takes about 5 minutes.

## How it works

![How it works](images/how-it-works.svg)

## Setup at a glance

![Setup steps](images/setup-steps.svg)

## Getting your orca key

The key lets the extension send your actions to orca. Everyone gets it from Chaitanya directly.

1. Message Chaitanya with:
   - the email you'll sign in to orca with
   - the Reddit username(s) you'll be working on
2. Chaitanya adds your email to orca and adds those Reddit accounts.
3. He sends you the key privately. Keep it to yourself: don't post it in a shared channel or put it in a doc.

If the key ever leaks, tell Chaitanya. He'll change it and send everyone the new one.

### For Chaitanya and Manvi: copying the key in Terminal

The key lives in the secrets file on the Mac where orca is set up, never in this repo. To copy it without showing it on screen:

1. Open **Terminal** (press Cmd + Space, type `Terminal`, press Enter).
2. Paste this and press Enter:

   ```bash
   source ~/.claude/secrets.zsh && printf %s "$WARMX_EXTENSION_KEY" | pbcopy && echo copied
   ```

3. When it says `copied`, the key is on your clipboard. Paste it into the extension popup (Cmd + V), or into a private message to the person you're setting up.

## Before you start

- The file `orca-logger.zip` (Chaitanya sends it).
- Your orca key (see "Getting your orca key" above).
- The Reddit account you'll work on must already be added in orca. Anything else is ignored.

## 1. Unzip the file

Double-click `orca-logger.zip`. You get a folder called `extension`. Keep it somewhere it won't be deleted, for example Documents. Chrome reads from this folder every time.

![Unzipped extension folder](images/01-unzipped-folder.png)

## 2. Open the extensions page

- Chrome: type `chrome://extensions` in the address bar and press Enter.
- Brave: type `brave://extensions` and press Enter.

![Extensions page](images/02-extensions-page.png)

## 3. Turn on Developer mode

Switch on **Developer mode** at the top right of the page. Three new buttons appear on the left.

![Developer mode switch](images/03-developer-mode.png)

## 4. Load the extension

1. Click **Load unpacked**.
2. Open the folder you unzipped and click once on the **extension** folder. Don't open it.
3. Click **Select**.

If you see "Manifest file is missing", you picked the folder one level too high. Pick the **extension** folder itself.

![Load unpacked, picking the extension folder](images/04-load-unpacked.png)

"orca logger" now shows in the list with an orange `/` icon.

![orca logger card](images/05-extension-card.png)

## 5. Pin it and paste the key

1. Click the puzzle piece icon at the top right of the browser, then the pin next to **orca logger**.
2. Click the orange `/` icon to open it.
3. Click the key box, paste the orca key, click **Save key**. It shows "key saved".

![Popup with key saved](images/06-popup-key-saved.png)

## 6. Sign in to the Reddit account

In the same browser, sign in to the Reddit account you're working on. Open the popup on a Reddit tab: it shows which account is signed in.

## 7. Check it works

1. Upvote one post on Reddit.
2. Open the popup. The action shows at the top of "Last 10 actions" with the word **saved**.
3. In orca, pick that account on Home. The **Upvotes given** tile goes up by one.

![Popup showing saved actions](images/07-popup-saved.png)
![Upvotes given tile in orca](images/08-orca-tile.png)

## If something's wrong

| What you see in the popup | What it means |
|---|---|
| error 401: Wrong or missing key | The key wasn't pasted right. Ask Chaitanya for it again and save it. |
| ignored: not tracked | That Reddit account isn't in orca yet. Ask Chaitanya to add it. |
| offline, will retry | No connection to orca right now. It resends by itself within a minute. |
| reload the Reddit tab | The page was open before the extension loaded. Reload it. |

## Updating

When Chaitanya sends a new zip, unzip it over the old `extension` folder, then click the round **reload** arrow on the orca logger card. Your saved key stays.
