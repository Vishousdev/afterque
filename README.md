# Afterque

Turn a Discord music-bot session into a YouTube playlist. Paste the channel messages and Afterque creates the playlist directly in your YouTube account.

It reads the Jockie Music bot's messages:

- **Requests:** `m!play <search>`. When the bot answers with *Added Track* or *Started playing*, its exact "Title by Artist" is used instead of what was typed.
- **Bot announcements:** `Started playing Title by Artist`, for example when someone queues a random playlist.

Duplicates are removed even when one entry has no artist (`good 4 u` and `good 4 u by Olivia Rodrigo` count as the same song).

Everything runs in the browser. There is no server, no API key and no secret in the code. The page only uses a Google OAuth **Client ID**, which is public by design. Everyone signs in with their own account.

---

## Setup

### Step 0 · Your GitHub username

You need your GitHub username before setting up Google, because the site will live at:

```
https://vishousdev.github.io/afterque/
```

### Step 1 · Google Cloud project

> **Recommended:** create the project with a Google account that has **no billing** set up, for example a new Gmail used only for this. The YouTube Data API is free and needs no card, so nothing can ever be charged.

1. Go to <https://console.cloud.google.com/> and create a new project called `afterque`.
2. **If your account has billing:** open <https://console.cloud.google.com/billing/projects>. If the project shows a billing account, choose **Actions → Disable billing**.
3. Menu → **APIs & Services → Library** → search **YouTube Data API v3** → **Enable**. Do not enable any other API.
4. Menu → **Google Auth Platform** (or *OAuth consent screen*) → **Get started**:
   - App name: `Afterque`
   - User support email: yours
   - Audience: **External**
   - Contact information: your email → accept and **Create**
5. **Audience** → **Test users** → **Add users**, and add your Gmail and your friends' Gmails. Leave the publishing status as **Testing**, so only those accounts can use the app.
6. **Clients** → **Create client**:
   - Application type: **Web application**
   - **Authorized JavaScript origins:** `https://vishousdev.github.io` (no trailing slash, no repo name)
   - Authorized redirect URIs: leave empty
   - **Create**, then copy the **Client ID** (it ends in `.apps.googleusercontent.com`).

**Do not create an API key.** This app does not need one.

### Step 2 · Add the Client ID to the code

Open `index.html` and find this line at the top of the `<script>`:

```js
const CLIENT_ID = 'PASTE_YOUR_CLIENT_ID_HERE.apps.googleusercontent.com';
```

Replace the text between the quotes with your Client ID.

### Step 3 · Publish on GitHub Pages

1. Go to <https://github.com/new> and create a **Public** repository named `afterque`.
2. In the repository: **Add file → Upload files**, drag in `index.html` and `README.md`, then **Commit changes**.
3. **Settings → Pages** → *Source*: **Deploy from a branch** → branch **main**, folder **/ (root)** → **Save**.
4. Wait a minute or two, then open `https://vishousdev.github.io/afterque/`.

To update the site later, upload the new `index.html` the same way.

---

## Usage

1. In Discord, select the channel messages, copy them and paste them into the page.
2. Press **Extract songs**. Review the list and remove anything you don't want with ×.
3. Set a name and visibility, then press **Connect Google & create playlist**.
4. The first time, Google warns that *the app isn't verified*. Press **Continue** (it's your own app) and tick the YouTube permission.

Everyone who uses it needs:
- their Gmail on the **test users** list
- a **YouTube channel** on their account (free to create at youtube.com)

## Quota

Google gives the project **10,000 units per day**, shared by everyone:

| Action | Cost |
|---|---|
| Create the playlist | 50 |
| Search one song | 100 |
| Add it | 50 |

That's about **65 songs a day**. If the quota runs out, the page saves its progress. Come back the next day (the quota resets at midnight Pacific Time, 9:00 in Spain) and press **Resume → Continue**.

## Security

- The **Client ID is public** by design. It is not a secret.
- It only works from `vishousdev.github.io`. If someone copies the code to another site, Google refuses the sign-in.
- In **Testing** mode, only accounts added as test users can sign in.
- The project has no API keys and no billing, so there is nothing that could be used to run up charges.
