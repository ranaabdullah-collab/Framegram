# Framegram

A single self-contained `index.html` file — the whole app is one file, no
build step, no install required. This is the current, complete version
with every feature we've added.

## How to get it live (do this exactly)

1. Go to your GitHub repo (or create a new one) at github.com.
2. Click **Add file → Upload files**.
3. Drag in this `index.html` — if a file with that name already exists in
   the repo, this upload will overwrite it. Make sure the uploaded file is
   named exactly `index.html` (all lowercase, no "(1)" or extra text) —
   check the repo's file list afterward to confirm.
4. Go to **Settings → Pages**. Set Source to "Deploy from a branch",
   Branch to `main`, Folder to `/ (root)`, and click Save (even if it
   already looks right).
5. Wait 1–2 minutes, then visit `https://<your-username>.github.io/<repo-name>/`.

**Important:** open that real web address in your browser — don't
double-click the file on your computer. Opening it directly (a `file://`
link) shows a blank screen, because browsers block scripts on local files.
If you want to preview it on your computer before uploading, run this in
the folder from a terminal (needs Python installed):
```
python -m http.server 8000
```
then visit `http://localhost:8000`.

## Everything currently in the app

- Sign up / log in, with email + phone (optional) and a security-question
  password reset — all stored on your device only
- Multi-account switching from the header (add and swap between accounts
  made on this device)
- Real profile pictures — upload one in Settings, or leave it blank for a
  neutral anonymous avatar
- Home feed: photo and video posts, likes, comments, save, download,
  delete your own posts
- Pull down from the top of the feed to refresh, like a native app
- Stories: post a photo or video from your camera or gallery, view others'
  stories, see who's viewed yours, delete your own, auto-expire after 24
  hours
- Highlights: save a story to your profile's highlights, shown as a row
  above your posts (only appears once you've added at least one)
- Real follower/following counts, Follow button, Block button
- Private/public account toggle (Settings), with a locked view for
  non-followers of private accounts
- Blocked accounts list (Settings) with unblock
- Search for accounts by username
- Reels: add any public YouTube video or Shorts link, plays via YouTube's
  own embed player
- Direct messages and group chats (create a group by selecting multiple
  accounts) between accounts on this device, with emoji, photos, videos,
  and voice messages
- Activity page: who followed, liked, or commented on your stuff
- Custom "F" logo with an opening animation, and a premium visual style
  throughout (frosted glass, gradients, elevated cards)

## What's real vs. simulated

Everything above genuinely works and saves data in this browser's local
storage. There's no server, so none of it syncs between different
people's devices — a friend visiting the same URL gets their own separate
account, and accounts, posts, and messages only exist on this one device
until a real backend (like Supabase or Firebase) is added. I'm glad to
help with that step whenever you're ready to take it further.
