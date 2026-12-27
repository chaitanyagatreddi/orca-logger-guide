# orca logger: setup guide

orca logger is a small Chrome extension. It records the upvotes, subreddit joins and shares you do by hand on Reddit, and sends them to orca. It never clicks anything itself. Posts, comments and karma come into orca separately, so the extension isn't needed for those.

Works in **Chrome** and **Brave**. Takes about 5 minutes.

## How it works

```mermaid
flowchart LR
  U[You on Reddit] -->|upvote, join, share| X[orca logger extension]
  X -->|with orca key| O[orca]
  R[Reddit public data] --> M[Monid]
  M -->|Make sync or Fetch now| O
  O --> DB[(orca database)]
  DB --> V[Dashboard, report, CSV and Excel]
```

## Setup at a glance

```mermaid
flowchart TD
  A[1. Unzip orca-logger.zip] --> B[2. Open extensions page]
  B --> C[3. Turn on Developer mode]
  C --> D[4. Load unpacked: pick extension folder]
  D --> E[5. Pin it, paste key, Save key]
  E --> F[6. Sign in to the Reddit account]
  F --> G[7. Upvote a post]
  G --> H[Popup says saved, orca tile goes up]
```

## Before you start

- The file `orca-logger.zip` (Chaitanya sends it).
- The orca key (Chaitanya sends it privately). Never paste it in a shared channel.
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
