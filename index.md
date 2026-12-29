# Pantri — Privacy Policy

**Last updated:** December 29, 2026

## Our approach

Pantri keeps your recipes, shopping lists, and pantry inventory on your device. We don't
sell your data, show ads, or track you across other apps or websites. You don't need an
account; you sign in only if you choose to share or to keep several devices the same. Data leaves your device
only when you use a feature that needs it: importing a recipe or a shopping list, asking
Pantri to sort recipes into a folder, sending us feedback, sharing with others, syncing your devices, limited
usage and reliability diagnostics, and verifying an in-app purchase if you make one. Before
anything goes to an AI for the first time, Pantri asks you.

## Data stored on your device

Your recipes, shopping lists, pantry inventory, baskets, folders, and app settings are
stored **locally on your device**. We do not copy this to our servers and we do not sync it
across devices, unless you choose to share or to sync (both below). Deleting the app
removes the data on your device.

## Sharing (optional)

You can share any pantry or basket you choose with other people. This is optional and needs **Sign in with
Apple**. If you never sign in, nothing in this section applies to you.

- **Signing in:** we store the identifier Apple gives us for you, and a token from Apple
  that lets us end the Sign in with Apple link when you delete your account. We do not ask
  Apple for your name or email address.
- **What we store on our servers when you share:** the pantries and baskets you share (item names, amounts, dates, ticks, and
  the titles of recipes an item came from), their names, the name you
  typed and the drawing you picked for yourself, who shares with whom, who added or ticked an item, and what kind of
  change was made and when for the last 30 days. This is linked to your account and
  readable by us and by the people it is shared with. It is sent over an encrypted
  connection and is not end-to-end encrypted.
- **What stays on your device:** your recipes, folders, settings, and the pantries and baskets you have not
  shared, unless you sync your devices. New ones are private until you share them. (When you import, the names and
  descriptions of your folders go to the AI with it, as described below.)
- **Leaving:** when you leave, or someone takes you off, you can keep a private copy on your
  device or delete it. Items you added that others still use stay with them without your name.
- **How long it is kept:** while it is in use. What nobody has used for a year is deleted.

## Syncing your own devices (optional)

If you are signed in and turn syncing on, a copy of your library is kept on our servers so
that your other devices show the same. Pantri tells you before the first copy is made. If
you never turn it on, nothing in this section applies to you.

- **What we store:** your recipes with their notes, ratings, folders and photos (a smaller
  copy of each photo, your own and the one that came with the recipe), your lists, your
  pantries and baskets, and one setting. It is linked to your account.
- **What stays on your device:** the raw text a recipe was imported from, what you usually
  buy, and your other settings.
- **Who can read it:** only your own devices, and we as the operator of the servers. We do
  not look at it except to fix a fault or when the law requires it. It is sent over an
  encrypted connection and is not end-to-end encrypted.
- **How long it is kept:** until you delete it or your account. Turning syncing off stops new
  copies; what is stored stays until you delete your account.

## Data that leaves your device

### Recipe and shopping-list import (AI parsing)

**Pantri asks first.** Before the first use of AI a screen says what is sent and to whom, and
nothing is sent until you tap **Allow**. If you tap **Not now**, Pantri works without AI, what
you imported waits, and the question comes again when you next use something that needs AI. You
can take the permission back at any time in **Settings → Read and sort for me**; from then on nothing more is
sent. The permission belongs to the device you gave it on. Everything below under "Recipe and
shopping-list import", "Sorting recipes into folders" and "Reading recipes in your language"
needs it.

When you import a recipe, or paste or import a shopping list for Pantri to organize, the
content you choose to import is sent through our secure relay to **OpenRouter**, which
routes it to the AI model that extracts the ingredients, items, and instructions. The
content sent is the import material itself — web page text, a video's caption or
description, the words spoken in it, text you type or paste, or text extracted from a photo — and, so the AI can
suggest a folder, the names and descriptions of your recipe folders. Nothing else is sent:
we do **not** include your name, contact details, or device identifiers in these requests.

For **photo imports**, the text is extracted **on your device** using your phone's built-in
text-recognition capability. The photo itself is never sent to us or to any third party —
only the extracted text enters the import process above. (If you sync your devices, a copy of
a recipe's photo is stored for you: see "Syncing your devices".)

For **reels whose recipe is spoken**, the app downloads the sound of the reel to your device,
turns it into text **on your device**, and deletes the sound. The sound is never sent to us or
to the AI — only the words are, as described above.

**Help improve imports (on unless you turn it off).** While this setting is on, our server
keeps the **text** of each recipe import that Pantri sent to the AI — the page text, caption
or description, the words spoken in a video, the text you pasted, or the text read from your photo, and the names and
descriptions of your folders that went with it — the **link** you imported from, and what
the AI made of it, so we can fix imports that fail and test improvements on real examples. This
text can hold personal details, for example anything written in a photo you import, text
you paste, or the caption of a private post. It is kept **with your app account's
identifier** (it is linked to you, not anonymous), for **90 days**, and is deleted sooner
when you delete your account. The photo and the sound are never kept. The switch is on the screen
that asks you about AI, and you can turn it off at any
time in **Settings → Help improve imports**; it applies from your next import.
Shopping lists you import or organize are never kept.

**Public links.** A video without recipe text may be read by Google through OpenRouter (only its public link is sent),
and recipes read from public links may be kept, without any name, and reused for others.

### Sorting recipes into folders

If you ask Pantri to suggest which of your saved recipes belong in a folder, the folder's name
and short summaries of your saved recipes (such as their titles) are sent through the same
relay so the AI can suggest matches. Nothing is moved until you confirm.

### Reading recipes in your language

If a recipe is written in another language than the one you read recipes in, its text (title,
description, ingredients and steps, not your own notes) is sent through the same relay so the
AI can translate it. So is the name of a food you type in another script. The text is not kept
on our servers; the translation is saved on your device.

### Feedback

If you send feedback from Settings, the message you write is stored on our servers so we can
read it. Don't include anything you wouldn't want us to see.

### Fetching public source pages

When you import from a link, the app fetches the public page — a recipe website, or public
metadata from services like YouTube, TikTok, or Instagram — directly from your device, to obtain
the recipe content. As with any visit, that service sees your device's network address. The app
asks in the way each service answers: most as a web browser would, Instagram as the services that
make link previews do, and YouTube as a video app does. It never signs in and sends the service
nothing about you or your recipes.

## Anonymous identity

To run the AI relay and diagnostics securely, the app creates an **anonymous identifier**
managed by our backend provider (Supabase). It is **not** linked to your name, email, or any
account, and no sign-up is needed. It exists so requests can be authenticated and
rate-limited. If you choose Sign in with Apple (see Sharing), that identifier becomes
your account.

## Checking that it is the genuine app

To stop automated abuse, Pantri asks Apple and Google Firebase to confirm that it is the
genuine app on a real device. This happens before your first import that uses AI. We store
only a one-way hash of the result.

## Diagnostics

To keep the app reliable, we collect **limited** diagnostics. They carry a
random install identifier (not an advertising ID)
and are **linked to the identifier above**, so to your account if you signed in:

- **Usage events** — for example, which type of import source was used, simple counts,
  timings, and categories of errors, along with the app version, operating system version,
  and platform. When you import from a link, the **URL of the page you import** is
  recorded with these events and in our service logs, linked to the same identifier, so we can
  diagnose failed imports. So are the names of the foods in an import, to improve how
  foods are recognized. Otherwise these events do **not** include your recipes, your lists, or
  the text you import.
- **Crash reports** — a sanitized record of the type of error and where in the app's code it
  occurred, including crash diagnostics provided by iOS. These are stripped of your recipes,
  imported content, URLs, and any credentials.

We use this only to fix bugs, improve reliability, and understand which features are used. We do **not** use it for advertising
or for tracking you across other apps or websites.

## In-app purchases

Payments are handled entirely by Apple or Google; we never see your payment details. If you
make a purchase, we receive the transaction information needed to verify it and unlock the
feature, associated with the anonymous identifier above.

## Notifications

Pantri sends no notifications, and we do not use push notification tokens.

## Third parties we use

- **Supabase** — our backend. It manages the anonymous identity and accounts, relays
  parsing requests, verifies purchases, stores what people share and sync, and
  stores the diagnostics described above.
- **Apple** — Sign in with Apple, only if you choose to share or sync.
- **OpenRouter** and the AI model providers it routes to — once you allow it, process the text
  described under "Data that leaves your device" in order to read, sort and translate it. We may change the specific underlying model over
  time; the categories of data sent do not change.
- **Apple and Google Firebase (App Check)** — confirm that it is the genuine app on a real
  device. Google receives Apple's proof, the device model, the system version and the name of
  the app, and none of your recipes or lists.
- **Apple / Google on-device text and speech recognition** — used for photos and reels. Runs on
  your device; images and sound are not sent to us or a third party for it.

We do not use advertising SDKs, and we do not sell or share your data with data brokers.

## Data retention and deletion

- **On-device data** (recipes, lists, pantry): stays on your device and is removed when you
  delete the app.
- **Server-side data** is deleted automatically: usage events and feedback messages after 180 days, crash and
  error reports after 365 days, import and AI-usage logs (including imported URLs)
  after 400 days, and the recipe import text kept under **Help improve imports** after 90 days. What you share and sync is kept as described above.
- **Delete it yourself, any time:** **Settings → Delete all my data** permanently
  deletes every server record tied to your anonymous identifier, including the identifier
  itself, and clears all Pantri data on your device. If you signed in, this also takes you
  out of everything you share, removes your name from it, ends the Sign in with Apple link
  and deletes your account with everything you synced. Items you added that others still use stay
  with them without your name; what nobody is left in is deleted. You can also request
  deletion at **dev@justgoup.app**.

## Children

Pantri is not directed to children and does not knowingly collect personal information from
children.

## Changes to this policy

If we change how the app handles data, we will update this policy and its "last updated"
date.

## Contact

Questions or deletion requests: **dev@justgoup.app**
