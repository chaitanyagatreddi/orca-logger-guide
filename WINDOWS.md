# orca logger: setup on Windows

Same extension as the Mac guide, written for Windows. Works in **Chrome** and **Brave**. Takes about 5 minutes.

![Windows setup steps](images/windows-setup.svg)

## Before you start

- Chaitanya has added your email to orca and sent you `orca-logger.zip` and your orca key.
- The Reddit account you'll work on is already added in orca.

## 0. Sign in to orca

1. Open https://warmx.gohook.workers.dev/
2. Type your email and ask for the code.
3. The code email can take up to 2 minutes. Check spam if it doesn't show.
4. Paste the code. You see the orca Home page.

## 1. Extract the zip

Right-click `orca-logger.zip` and pick **Extract All**, then **Extract**. You get a folder called `extension`.

Don't just double-click the zip. That only peeks inside, and Chrome can't load it from there.

Keep the folder somewhere it won't be deleted, for example Documents.

## 2. Open the extensions page

- Chrome: type `chrome://extensions` in the address bar and press Enter.
- Brave: type `brave://extensions` and press Enter.

## 3. Turn on Developer mode

Switch on **Developer mode** at the top right of the page.

## 4. Load the extension

1. Click **Load unpacked**.
2. Go to the folder you extracted and click once on the **extension** folder.
3. Click **Select Folder**.

If you see "Manifest file is missing", you picked the folder one level too high. Pick the **extension** folder itself.

## 5. Pin it and paste the key

1. Click the puzzle piece icon at the top right, then the pin next to **orca logger**.
2. Click the orange `/` icon.
3. Click the key box, press **Ctrl + V**, click **Save key**. It shows "key saved".

## 6. Check it works

1. Sign in to your Reddit account in the same browser.
2. Upvote one post.
3. Open the popup. The upvote shows at the top with the word **saved**.

## If something's wrong

| What you see in the popup | What it means |
|---|---|
| error 401: Wrong or missing key | The key wasn't pasted right. Ask Chaitanya for it again. |
| ignored: not tracked | That Reddit account isn't in orca yet. Ask Chaitanya to add it. |
| offline, will retry | No connection right now. It resends by itself within a minute. |
| reload the Reddit tab | The page was open before the extension loaded. Reload it. |
