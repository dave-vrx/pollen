# Pollen

**A softer corner of the internet.** Pollen is a mobile-friendly, passwordless social prototype built around a small idea: a thought can be a starting point. Pick up someone else's post, add a little piece, and grow a shared relay together.

Pollen is a standalone site in this repository. The wider `GIT GAMES` workspace also contains five separately versioned browser games; their repositories remain independent and are not nested into this site.

## What it does

- Lets someone choose a username, optional real name, short bio, avatar colour, and HTTPS profile-picture URL. No email or password.
- Publishes a shared text feed with moods, reactions, replies, and pass-it-on relays.
- Has people discovery, follows, profile gardens, a local one-to-one inbox, and a light/dark theme.
- Stores the shared garden in MantleDB, and keeps the current profile and private inbox on the current browser.
- Uses HTML, CSS, and browser JavaScript. No build step is needed.

## Run it

Open this folder with a static development server, or publish it as the root of a GitHub Pages site. The repository is configured to publish from the root of its `main` branch. For a new fork, choose **Settings → Pages → Deploy from a branch → `main` → `/(root)`**.

Pollen uses the free public MantleDB JSON API. Its namespace is `pollenclub-garden`; its shared world document is `/v2/pollenclub-garden/world`. The world starts empty, so the first member can introduce the garden with a post.

## Please read before inviting a crowd

This build is an open prototype, not a secure production social network. Its deliberate no-password welcome has real limits:

- **A username is not proof of identity.** A handle is stored in this browser; anyone on another device can choose the same name. There is no account recovery.
- **The MantleDB world is public and writable.** Anyone can read, replace, or delete its shared document and impersonate profiles. Do not post sensitive information. This client keeps its Mantle namespace unclaimed because a write key embedded in GitHub Pages would be public too.
- **Free MantleDB is small.** The current free tier allows 100 entries, up to 64 KB per entry, and 10,000 requests per 24 hours. Pollen uses one shared world document capped at roughly 62 KB and trims the feed to 100 posts and 100 profiles. The free tier's live limits are described by [MantleDB](https://mantledb.sh/).
- **Inbox letters are device-local.** They are saved in this browser only; the other person does not receive them, and they do not sync across devices. Real private messaging needs authenticated server infrastructure.
- **Profile pictures are links.** Choose a trusted HTTPS image host; the picture itself is not uploaded by Pollen.

For real user accounts, protected profile ownership, private cross-device messages, moderation, abuse handling, and durable scalable storage, deploy a server-side API with real authentication and private-message permissions. GitHub Pages only serves static files and cannot keep database credentials or enforce those rules.

## Brand

**Pollen** / *Good things grow together.* Garden greens, warm paper, petal coral, and a small eight-petal mark give the platform a softer, more conversational feel. A **relay** turns the familiar like-and-reply loop into a shared thread that each visitor can continue in their own words.
