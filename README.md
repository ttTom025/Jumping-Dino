# Jumping Dino (online version)

🎮 **Play:** https://jumping-dino-8dc6b.web.app

Firebase-connected version of the Dino World Run game: name-first gate, then
a choice of Google sign-in (progress saved and recoverable) or guest play
(Firebase Anonymous Auth, ranking score saved but progress only for that
visit), and a global ranking shared by everyone who plays. Beating your
previous best score (first run counts, Google or guest) shows a full-screen
"🏆 NEW BEST!" celebration page with confetti, the runner, huge score, coins
and rank, plus Share (Web Share API with a generated 1080×1350 PNG card,
falling back to text share, then clipboard) and Save image (PNG download)
buttons so players can screenshot/share their score. Player names are
unique across Google and guest players (see below).

## Layout

- `public/index.html` — the whole game (single file, based on the exported
  Muse Space version) plus the Firebase module script at the end.
- `firebase.json` — Hosting config (`public/`), SPA rewrite, cache headers,
  and the Firestore rules path.
- `.firebaserc` — default project `jumping-dino-8dc6b`.
- `firestore.rules` — security rules for `players/` and the unique-name
  `usernames/` collection. Deploy together with hosting whenever either
  changes (see Deploy).
- `firebase-config.js` — the public web config as provided (also embedded in
  `public/index.html`; it is client config, not a secret).

## Data model

Firestore collection `players`, one document per signed-in player, doc id =
Firebase Auth uid. Fields are exactly:

| Field | Type | Notes |
| --- | --- | --- |
| `displayName` | string 1–24 | Name written at the gate; shown in ranking |
| `bestScore` | int | Best run score |
| `coins` | int | Wallet balance |
| `unlockedAnimals` | list ≤ 5 | Animal ids (`dinosaur`, `cat`, `dog`, `capybara`, `panda`) |
| `unlockedSkins` | list ≤ 15 | Skin ids (classic skins always included) |
| `selectedAnimal` | string | Currently equipped animal id |
| `selectedSkin` | string | Skin worn by the selected animal |
| `updatedAt` | server timestamp | Set on every save |

Email addresses are never stored in Firestore or shown in the ranking.
Signed-in players can read all player docs (for the ranking); only the owner
can write their own doc (see `firestore.rules`).

Unique names live in a second collection, `usernames/{nameKey}` with fields
exactly `{ uid, displayName, updatedAt }`. `nameKey` is the display name
trimmed, inner whitespace collapsed, lowercased and URI-encoded (prefixed
`u_`), so names differing only by case or spacing are the same name; the
display name keeps the player's chosen casing. Anyone may `get` a single
username doc to check availability at the name gate (names are already
public in the ranking; no email is stored), but listing is denied. Claiming
runs in a Firestore transaction (create only if unclaimed or already yours),
and renaming claims the new key and deletes the old one in the same
transaction, so two players racing for one name can't both win. If the name
is taken at sign-in, entry is blocked before the profile is touched and the
player picks another name on the same account, with a tappable suggestion
(e.g. `Gigi123`); existing progress is untouched. Existing players claim
their current name on next sign-in if it is still free; if two existing
players already shared a name, the first to claim keeps it and the other is
asked to rename (progress intact). Guest names stay reserved after exit,
matching the ranking entry that remains.

The ranking query is `players` ordered by `bestScore` descending, limit 50,
with a realtime listener. Single-field ordering needs no composite index.

## Flow

1. Name gate first — players write their name before entering anything.
   A saved name is prefilled on return visits, but the gate still shows.
   Availability is checked as they type (`✓ Available` / `✗ Taken`, with a
   tappable suggestion when taken); the name is finally claimed atomically
   after Google/guest sign-in, so a returning player's own name still lets
   them in.
2. Choice screen: Continue with Google (popup, with a redirect fallback if
   the popup is blocked; `browserLocalPersistence`, so returning Google
   players skip straight through after the name gate) or Play as Guest
   (explicit warning + confirm step; `signInAnonymously` with
   `inMemoryPersistence`).
3. The entered name is claimed in `usernames/` (releasing any previous name
   the player owned), then the profile is loaded from (or created in)
   `players/{uid}`; the entered name wins over the stored one. Wallet, best
   score, unlocks and selection are hydrated into the game. Renaming on the
   start page re-claims atomically; a taken name is rejected and the old
   name is kept.
4. Purchases, selections, name changes, banked coins and best-score updates
   are saved back (debounced/coalesced, urgent flush for purchases and
   run-end banking, retry on failure/online). A small Saving…/Saved/Offline
   pill shows sync state without blocking play.
5. Sign out / switch account controls are on the start page. Guests see a
   clear Guest mode note, an Exit guest control, and Switch to Google;
   Google players can switch to a fresh guest visit. Switching either way
   resets game state first — guest progress never carries into Google, and
   Google progress is never inherited by a guest.

Guest behavior: a guest gets a fresh anonymous uid and a normal
`players/{uid}` profile, so their best score appears in the global ranking
and stays there. Because the session uses in-memory persistence, exiting,
refreshing or closing the game ends that guest account for good — it cannot
be re-entered, and its coins/unlocks/selection are lost. Playing as guest
again creates a brand-new guest profile. A persisted anonymous session from
an older version is signed out on load rather than restored. Only the
player's display name is kept in localStorage as a gate prefill.

Console prerequisite: guest play requires the Anonymous provider to be
enabled in Firebase Console → Authentication → Sign-in method. If it is
not enabled, the game shows a clear "Guest play is not enabled yet" message
(`auth/operation-not-allowed`). Google sign-in must also remain enabled.

Note: only the selected animal's skin is stored (`selectedSkin`). On load,
each other animal defaults to its priciest unlocked skin.

## Deploy

From this directory, after `firebase login` with the project owner's account:

```sh
firebase deploy --only hosting,firestore:rules --project jumping-dino-8dc6b
```

(Hosting and rules must go together for the unique-name update: the new
client claims names in `usernames/`, which the old rules would deny, and
the new rules alone would not add the gate/claim UI.)

## Local test

```sh
python3 -m http.server 8000 --directory public
# open http://localhost:8000
```

Guest (Anonymous) sign-in works on localhost once the provider is enabled.
Google sign-in on localhost requires `localhost` to be an authorized domain
in Firebase Console → Authentication → Settings → Authorized domains
(it is authorized by default in new projects). The production Hosting domains
(`jumping-dino-8dc6b.web.app` / `.firebaseapp.com`) are authorized
automatically; any custom domain must be added there or sign-in fails with
`auth/unauthorized-domain` (the game shows a clear message for this).

## Known limits

- Scores/coins are client-reported (casual game): rules validate shape,
  ranges and ownership, but a determined player could inflate their own
  score. Server-side validation would need Cloud Functions. Likewise a
  determined player writing to Firestore directly could put an unclaimed
  name in their own profile doc; uniqueness is enforced for everyone
  playing through the game UI.
- Saves made while offline are retried when back online; closing the tab
  while offline can lose the last unsaved change.
