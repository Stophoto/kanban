# Kanban — Build Handoff for an AI Coding Agent

**What this is:** a complete technical + product brief for a working, deployed app called
**Kanban** — a shared, real-time replenishment list running on phones as an installed app.
It was built for a household (groceries + drugstore + liquor), but the pattern is a general
**"what do we need to restock"** system and it transfers cleanly to a hotel.

**Who this is for:** an AI coding agent (Claude Code, Cursor, Codex, etc.) that has been asked
to build something similar for a **boutique hotel**, shared with staff. Read this end to end
before writing code. It contains the data model, the architecture, every feature that was built,
the code that matters, and — most valuable — the mistakes already paid for.

**How to use it:** don't clone this app. Steal the model, the architecture decisions, and the
gotchas list, then build for the hotel's actual workflow. Section 10 is the translation layer.

> Nothing in this document is secret. Firebase web config keys are public by design (access is
> controlled by security rules, not by hiding the keys). All emails and project IDs below are
> placeholders — substitute the hotel's own.

---

## 1. The core idea in one paragraph

Named after the Japanese *kanban* method: a card moves from "stocked" to "needed" and back.

There are **two lists, and they are the same list**. Every product you ever buy lives permanently
in a master library (the **Needs list**). When you run low on something, you tap it — it appears
on the **Shopping list**. In the store, you check it off — it disappears from the shopping list and
quietly returns to the library, ready for next time. Nothing is ever typed twice. Nothing is ever
lost. The library only grows.

That's it. One boolean per item (`onList`) is the entire mechanic.

**Why this beats a notes app / shared Apple list:** those force you to retype "paper towel" every
single time and give you no memory of *where* you buy it, *what brand*, *how many*, or *what it
looks like*. This app remembers all of that forever, so restocking is one tap instead of a
sentence.

**Why this matters for a hotel:** housekeeping doesn't need to remember that the guest soap is
the 40g milled bar from supplier X in a case of 144. They need to tap "guest soap" when the
cupboard looks thin. The app carries the institutional memory.

---

## 2. The one non-obvious UX decision

**Checking an item off does not delete it.** It restocks it.

```
Needs list (master library)  ──tap circle──▶  Shopping list
        ▲                                          │
        └──────────tap check (550ms delay)─────────┘
                     + "Undo" toast
```

The 550ms delay is deliberate: the row shows its checked state, *then* animates away. Instant
removal feels like a bug ("did I just delete that?"). The Undo toast stays up for 3.2 seconds.

This closed loop is why the app doesn't need "archive," "history," or "recently bought." The
library *is* the history.

---

## 3. Architecture — and why it's this small

| Choice | What | Why |
|---|---|---|
| **One HTML file** | `index.html` — ~1,600 lines: markup, CSS, and JS all inline | No build step, no npm, no bundler, no framework. You can edit it on github.com in a browser and it ships. For an app of this size, a build pipeline is pure overhead and a permanent maintenance tax. |
| **Vanilla JS** | No React/Vue/Svelte | ~40 functions total. State is one array (`items`), and every action calls `refresh()`. A framework would add more code than it removes. |
| **Firebase Firestore** | One flat collection, one document per item | Real-time sync across devices for free. `onSnapshot` pushes every change to every phone in under a second. Offline cache is built in. |
| **Firebase Auth (Google)** | Sign in with Google, allow-list of emails | No passwords to manage, no user table, no password-reset flow. Staff already have Google accounts (or you swap in a different provider). |
| **GitHub Pages** | Static hosting, auto-deploy on push to `main` | Free, zero config, HTTPS included. Push a commit → live in ~60 seconds. |
| **PWA** | `manifest.webmanifest` + `sw.js` | "Add to Home Screen" gives a real full-screen app icon with no App Store, no review, no $99/yr developer account, no TestFlight. Updates ship instantly. |

**Total running cost: $0.** Firebase's free tier (50k reads / 20k writes per day) is enormous
relative to a few people tapping a list. A 20-room hotel with 10 staff will not come close.

**The honest tradeoff:** no App Store presence, no push notifications on iOS without extra work,
and iOS PWAs have quirks (all documented in section 9). For an internal staff tool, that's the
right trade. If the hotel later wants push notifications or offline-first at scale, that's the
point to reconsider — not before.

---

## 4. The data model

**One Firestore collection. One document per item. No sub-collections, no joins, no relations.**

```js
{
  id:      "i1a2b3c4d5",   // client-generated, also the Firestore doc ID
  name:    "Paper towel",  // what it's called
  store:   "grocery",      // WHERE it lives: which supplier/store section
  dept:    "Paper",        // WHAT it is: category / aisle
  routing: "anywhere",     // "locked" | "wait" | "anywhere"  — see below
  detail:  "12-pack",      // brand / spec / size — shown under the name
  note:    "back shelf",   // a note for whoever's shopping
  qty:     2,              // how many to buy each time (1–24)
  photo:   "data:image/jpeg;base64,...",  // optional, downscaled — see §7.6
  onList:  false,          // THE mechanic: is it on the shopping list right now?
  checked: false           // transient: ticked in-store, about to restock
}
```

Two independent axes describe every item, and keeping them separate is what makes the whole
thing work:

- **`store`** = where you get it (Grocery, Costco, Liquor, Shoppers). Sorted by `STORE_ORDER`.
- **`dept`** = what kind of thing it is (Produce, Dairy, Paper, Toiletries…). Sorted by
  `DEPT_ORDER`, which is a rough *physical walking order* through a store — produce first,
  frozen later — so the list reads in the order you actually shop it.

You can filter by either. You can print grouped by either. That flexibility comes free from
keeping them as two fields instead of one merged "category."

### `routing` — the genuinely clever bit

The problem: some things you *must* buy at a specific place (liquor, in Alberta, is a
government-licensed store). Some things are *best* at one place but grabbable elsewhere (bulk
items at Costco). Most things you can get anywhere. A single "store" field can't express that.

| Value | UI label | Behavior |
|---|---|---|
| `locked` | "Grocery only" (warm red tag) | Only ever appears under its own store. Hard constraint. |
| `wait` | "Ideally Costco" (teal tag) | Lives under its store, but surfaces as a reminder under other stores — *you could grab this now, or wait.* |
| `anywhere` | *(no tag — it's the default)* | Floats into every store's "or grab it here anyway" section. |

When you filter to one store, the list splits with a hairline divider labelled **"or grab here
anyway"** — items that belong to this store on top, items you *could* also pick up here below.

**A tag is only rendered when it carries information.** An `anywhere` item viewed with no store
filter shows no tag at all, because "you can buy this anywhere" is the default and printing it on
every row is noise. This restraint is why the list stays readable at 130+ items.

**Hotel translation:** `routing` maps almost perfectly onto **supplier constraint** —
`locked` = "only from the contracted linen supplier," `wait` = "cheaper on the Sysco order but
the corner store has it in a pinch," `anywhere` = "any cash-and-carry."

---

## 5. Complete feature inventory

Everything below is built and in daily use. Treat it as a menu, not a mandate — cut anything the
hotel doesn't need.

### Core loop
- **Two tabs:** Needs list (master library) / Shopping list, with a live count badge on the tab.
- **One-tap add:** tap the circle on any library row → fills solid teal → it's on the shopping list.
- **One-tap check-off:** tap the circle on a shopping-list row → marks bought → restocks after
  550ms → "Undo" toast for 3.2s.
- **Per-item quantity** (1–24) with a stepper; shows as a "2 BUY" badge on the shopping list and
  a "2 to buy" hint in the library.

### Finding things
- **Global search dock** — fixed at thumb height at the bottom of the screen, always reachable.
  Searches name *and* detail. Tap a result to toggle it onto the list without leaving the search.
- **"Add *'thing you typed'* as new"** — if search finds nothing, the empty state offers to create
  it with the query pre-filled into the name field. Zero dead ends.
- **Store filter chips** — a scrolling row of text chips (All / Grocery / Costco / Liquor /
  Shoppers) with a teal underline on the active one.
- **Category quick-filter** — a custom teal dropdown with "All categories" pinned at the top while
  the rest scrolls. (Custom, not a native `<select>`, specifically so the "All" option could be
  pinned and styled.)
- **Collapsible department sections** — tap a department header to collapse it; a chevron rotates.
  Collapsed state persists per device in `localStorage`, keyed `"store|dept"`. There's also a
  "Collapse all / Expand all" control when a single store is filtered.

### Adding & editing
- **Bottom sheet editor** — slides up, swipe-down-to-dismiss (only from the top of the sheet, and
  disabled while a field is focused, so dragging doesn't fight text selection).
- **New items choose their destination:** "Needs list" (save for later) or "Shopping list now."
- **Save button flashes green for 340ms** before the sheet closes — visual confirmation that the
  save landed. Small thing; users trust it noticeably more.
- **Edit anything:** name, store, category, routing, quantity, brand/detail, shopping note.
- **Add to / Remove from shopping list** directly from the editor.
- **Delete** with a custom in-app "Are you sure?" card (never `window.confirm` — see §9).
- **Live routing help text** under the routing picker that explains, in plain English, what the
  selected option will do: *"Lives under Costco, but shows as a reminder elsewhere so you can wait
  or grab it now."*

### Photos
- **Snap the label.** Attach a photo to any product — the exact eyedrops, the specific shampoo, the
  wine label. Tap the little camera icon on a row to view it full-screen.
- Photos are **downscaled on the device** to ~1200px longest edge and re-compressed in a loop until
  under ~620KB, so they stay well inside Firestore's 1MB per-document limit. (§7.6)

### Printing
- **Printable order list** — a clean, paper-friendly checklist with tick boxes, generated on demand.
- Toggle grouping between **by category** and **by store**; the per-row tag flips to show the *other*
  dimension, so you always see both. Header shows item count, grouping, and the date.
- Always prints the **whole** shopping list, deliberately ignoring on-screen filters.

### Sync & status
- **Live sync indicator** in the header: SYNCED (teal) / THIS DEVICE (grey) / OFFLINE (orange) /
  CONNECTING. Tap it to sign out.
- **Graceful degradation:** with no Firebase config the app runs fully on `localStorage` in
  single-device mode and says so in a dismissible banner. Same code path, different backend.
- **Offline tolerance:** Firestore's IndexedDB cache means the list is readable and editable with
  no signal; changes flush when connectivity returns.

### Access control
- **Google sign-in gate** covering the app until an allow-listed account signs in.
- Wrong account → a friendly "That account isn't on the list" with a "Try a different account"
  button, and it signs the wrong account back out automatically.
- **Enforced server-side in Firestore rules**, not just in the UI. The UI gate is courtesy; the
  rules are the lock.

### Multi-list / multi-tenant
The same codebase serves **several independent lists in one Firebase project**, controlled by one
constant per deployed copy:

```js
const ITEMS_COLLECTION = 'items';       // 'items_ben', 'items_luke', …
```

Each folder (`/`, `/ben/`, `/luke/`) is the same app pointed at a different collection with a
different `ALLOWED` email list. Firestore rules grant each group access to its own collection —
and, in one case, **read-only** visibility for a supervising account.

**This is the hotel's multi-department pattern.** `items_housekeeping`, `items_kitchen`,
`items_maintenance`, `items_bar` — same app, four URLs, four teams, one manager who can read all
of them. See §10.

### Utility pages
- **`family-overview.html`** — a read-only dashboard showing all lists side by side. Never writes.
  For the hotel: a manager's "what does every department currently need" view.
- **`add-items.html`** — a one-time bulk-add helper page for seeding a batch of items.
- **`fix-duplicates.html`** — a maintenance page that finds and merges duplicate items. You *will*
  want this once more than two people can add items.

---

## 6. Files and what each does

```
index.html               The entire app — markup, CSS, JS. ~1,600 lines.
firebase-config.js       Firebase keys. Absent/placeholder ⇒ app runs single-device.
firestore.rules          Server-side access control. THE actual security. Publish in console.
manifest.webmanifest     Makes it installable to the home screen.
sw.js                    Service worker: offline shell + install + update strategy.
icons/                   192px and 512px app icons.
.github/workflows/deploy.yml   Auto-deploy to GitHub Pages on push to main.
ben/, luke/              Same app, different ITEMS_COLLECTION + ALLOWED. The multi-tenant pattern.
family-overview.html     Read-only cross-list viewer.
add-items.html           Bulk-add helper.
fix-duplicates.html      Duplicate cleanup helper.
```

---

## 7. The code that matters

Copy these patterns. They're the parts that took the longest to get right.

### 7.1 The storage abstraction — two backends, one interface

Every action in the app calls `persistItem()` or `removeItem()`. The renderers never know or care
which backend is live. This is what makes "works before Firebase is configured" free rather than a
second code path.

```js
let items = [];            // the in-memory working copy every renderer reads
let backend = 'local';     // 'firebase' once a real config connects

function persistItem(item){
  if(backend==='firebase'){
    const { db, fs } = window.PantryFB;
    return fs.setDoc(fs.doc(db, ITEMS_COLLECTION, item.id), stripId(item))
      .catch(err => { console.error('persist failed', err); setSync('offline'); });
  }
  saveLocal();
  return Promise.resolve();
}

function removeItem(id){
  items = items.filter(x => x.id !== id);   // optimistic — keeps the UI instant
  if(backend==='firebase'){
    const { db, fs } = window.PantryFB;
    return fs.deleteDoc(fs.doc(db, ITEMS_COLLECTION, id))
      .catch(err => { console.error('delete failed', err); setSync('offline'); });
  }
  saveLocal();
  return Promise.resolve();
}
```

Note `stripId()` — the item's `id` is the Firestore document ID, so it's removed from the document
body before writing. Don't store it twice.

### 7.2 Real-time sync, and the offline-badge trap

```js
function startFirebaseSync(){
  if(unsubSnap) return;                    // already listening — never double-subscribe
  const { db, fs } = window.PantryFB;
  const col = fs.collection(db, ITEMS_COLLECTION);

  // includeMetadataChanges so the listener ALSO fires when the server CONFIRMS a
  // local edit. Without it, the badge sticks on OFFLINE on the device that made the edit.
  unsubSnap = fs.onSnapshot(col, { includeMetadataChanges:true },
    snap => {
      items = snap.docs.map(d => normalizeItem({ id:d.id, ...d.data() }));
      synced = true;
      syncFromSnap(snap.metadata);
      if(snap.docChanges().length) refresh();   // skip re-render on metadata-only updates
    },
    err => { setSync('offline'); /* … */ }
  );
}

// A live server snapshot ⇒ SYNCED immediately. A cache-only snapshot (the split-second
// your own edit is in flight, or a real disconnect) does NOT cry "Offline" right away —
// wait 4s for the server to confirm first.
function syncFromSnap(meta){
  if(!meta.fromCache){ clearTimeout(offlineTimer); offlineTimer=null; setSync('online'); }
  else if(!offlineTimer){ offlineTimer = setTimeout(()=>{ offlineTimer=null; setSync('offline'); }, 4000); }
}
```

**Both halves of this were bugs first.** Without `includeMetadataChanges`, the phone that made an
edit showed OFFLINE forever. With it but without the 4-second grace period, the badge flickered
OFFLINE on every single tap. The `docChanges().length` guard stops a full re-render on
metadata-only snapshots.

### 7.3 Schema migration without a database rewrite

Categories get reorganized. Items get renamed. Instead of running a bulk migration script against
live data (risky, and it fights with offline clients), normalize on read — idempotently:

```js
const DEPT_MAP   = { 'Health':'Toiletries', 'Cleaning':'Household', 'Laundry':'Household' };
const RENAME_MAP = { 'Built bars':'Protein bars - Built', 'Tide pods':'Laundry pods - Tide' };
const ITEM_RECAT = { 'Tuna': { from:'Meat', to:'Canned goods' } };   // guarded, fires once

function normalizeItem(i){
  if(i.store==='household') i.store='grocery';       // retired store folded into another
  if(RENAME_MAP[i.name]) i.name = RENAME_MAP[i.name];
  if(!i.dept) i.dept = 'General';
  if(DEPT_MAP[i.dept]) i.dept = DEPT_MAP[i.dept];
  const rc = ITEM_RECAT[i.name];
  if(rc && i.dept === rc.from) i.dept = rc.to;       // `from` guard = never overrides a manual re-file
  if(i.note === undefined) i.note = '';
  return i;
}
```

Every write then persists the normalized shape, so the data heals itself as people use the app.
The `from` guard on `ITEM_RECAT` is the important detail: it means a one-time move never
overrides a later manual re-categorization by a user.

**This pattern is worth adopting on day one**, before you have any data to migrate. It costs
nothing and it means you never have to be brave about schema changes.

### 7.4 Access control — the UI gate and the real lock

The in-app allow-list:

```js
const ALLOWED = ['manager@hotel.example', 'housekeeping@hotel.example'];
```

The **actual** enforcement (`firestore.rules`) — note that this is a separate list that must be
kept in sync, and note the `email_verified` check:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    // Housekeeping's list — their team reads and writes.
    match /items_housekeeping/{itemId} {
      allow read, write: if request.auth != null
        && request.auth.token.email_verified == true
        && request.auth.token.email in ['housekeeping@hotel.example', 'hk2@hotel.example'];
      // The GM can look but never touch.
      allow read: if request.auth != null
        && request.auth.token.email_verified == true
        && request.auth.token.email == 'gm@hotel.example';
    }

    // Everything else is denied by default.
  }
}
```

**`email_verified == true` is not optional.** Without it, some auth providers let an attacker
register an unverified account claiming any email address.

For a hotel with real staff turnover, hard-coding emails in rules gets old fast. See §10.4 for the
upgrade path (a `staff` collection + a `get()` lookup in the rules).

### 7.5 Service worker — network-first for the shell, never touch Firebase

The single most important line in the whole service worker is the one that **doesn't** cache
Firebase traffic. Caching it silently breaks live sync in ways that are miserable to debug.

```js
const CACHE = 'pantry-v3';   // bump this to force every phone to drop its old shell

self.addEventListener('fetch', (e) => {
  const req = e.request;
  if (req.method !== 'GET') return;
  const url = new URL(req.url);

  // Firebase / Firestore / Google CDNs — ALWAYS network, NEVER cached.
  if (url.hostname.includes('firebase') || url.hostname.includes('firestore') ||
      url.hostname.includes('googleapis') || url.hostname.includes('gstatic') ||
      url.hostname.includes('google')) {
    return;   // default browser handling
  }
  if (url.origin !== self.location.origin) return;

  // App shell / navigations — network-first, so a new deploy actually appears;
  // falls back to the cached shell when offline.
  if (req.mode === 'navigate' || (req.headers.get('accept')||'').includes('text/html')) {
    e.respondWith(networkFirst(req).then(r => r || caches.match('./index.html')));
    return;
  }
  // Icons, manifest — cache-first.
  e.respondWith(caches.match(req).then(hit => hit || fetch(req)/* …and cache it */));
});
```

Paired with an auto-reload when a new worker takes over, so nobody is stuck on a stale build:

```js
navigator.serviceWorker.register('./sw.js');
let _swReloading = false;
navigator.serviceWorker.addEventListener('controllerchange', () => {
  if(_swReloading) return;
  _swReloading = true;
  window.location.reload();
});
```

### 7.6 Photo downscaling — stay under Firestore's 1MB document limit

Storing images as base64 data URIs inside the item document avoids setting up Firebase Storage
entirely (fewer moving parts, fewer rules, fewer bills). It only works if you shrink aggressively:

```js
function downscaleImage(file, maxEdge, quality){
  return new Promise((resolve, reject) => {
    const url = URL.createObjectURL(file), img = new Image();
    img.onload = () => {
      URL.revokeObjectURL(url);
      let w = img.naturalWidth, h = img.naturalHeight;
      const scale = Math.min(1, maxEdge / Math.max(w, h));
      w = Math.round(w*scale); h = Math.round(h*scale);
      const c = document.createElement('canvas'); c.width = w; c.height = h;
      c.getContext('2d').drawImage(img, 0, 0, w, h);
      let q = quality, out = c.toDataURL('image/jpeg', q);
      while(out.length > 620000 && q > 0.4){ q -= 0.1; out = c.toDataURL('image/jpeg', q); }
      resolve(out);
    };
    img.onerror = () => { URL.revokeObjectURL(url); reject(new Error('decode failed')); };
    img.src = url;
  });
}
// called as: downscaleImage(file, 1200, 0.72)
```

1200px longest edge is sharp enough to read a product label full-screen on a phone. The loop
guarantees the result fits.

**If the hotel wants many photos per item, or original-resolution photos** (e.g. maintenance
damage reports), switch to Firebase Storage and put the download URL in the document instead.
For "what does this bottle look like," data URIs are simpler and faster.

### 7.7 Deploy — push to main, live in a minute

```yaml
name: Deploy to GitHub Pages
on:
  push: { branches: [ main ] }
  workflow_dispatch:
permissions: { contents: read, pages: write, id-token: write }
concurrency: { group: pages, cancel-in-progress: true }
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: { name: github-pages, url: "${{ steps.deployment.outputs.page_url }}" }
    steps:
      - uses: actions/checkout@v4
      - uses: actions/configure-pages@v5
      - uses: actions/upload-pages-artifact@v3
        with: { path: '.' }
      - id: deployment
        uses: actions/deploy-pages@v4
```

One-time: repo **Settings → Pages → Source: GitHub Actions**.

---

## 8. Setup, start to finish (~15 minutes, free)

1. **Firebase project** — console.firebase.google.com → Add project. Turn Analytics off.
2. **Firestore Database** → Create → **production mode** → pick a region near the hotel.
3. **Authentication** → Google → Enable → set a support email.
4. **Authentication → Settings → Authorized domains** → add the live domain
   (e.g. `yourname.github.io`). ⚠️ **Skip this and Google sign-in refuses to run in production.**
   It is the single most common setup failure.
5. **Project settings → Your apps → Web** → copy the `firebaseConfig` object into
   `firebase-config.js`.
6. **Firestore → Rules** → paste `firestore.rules` → **Publish.** (Editing the file in the repo
   does nothing until you publish it in the console — this trips people up constantly.)
7. **GitHub → Settings → Pages → Source: GitHub Actions.** Push to `main`.
8. On each staff phone: open the URL **in Safari** (must be Safari on iOS, not Chrome) →
   Share → **Add to Home Screen**.

---

## 9. Gotchas already paid for

These are the bugs that cost real time. Every one is a line of code you now don't have to lose an
afternoon to.

1. **`window.confirm()` is silently suppressed in iOS home-screen PWAs.** Deletes were happening
   with no prompt at all. You must build your own confirmation dialog. Same applies to `alert()`
   and `prompt()`.

2. **iOS restores scroll position when a PWA resumes from the background**, dumping you into the
   middle of the list. Fix:
   ```js
   if('scrollRestoration' in history) history.scrollRestoration = 'manual';
   window.addEventListener('pageshow', () => window.scrollTo(0,0));
   ```

3. **Firebase Auth persistence.** Use `initializeAuth` with
   `persistence: [indexedDBLocalPersistence, browserLocalPersistence]` — IndexedDB survives
   restarts and resists Safari's aggressive storage eviction far better than localStorage.
   Users getting logged out weekly is the fastest way to kill adoption.

4. **You MUST pass `popupRedirectResolver: browserPopupRedirectResolver` to `initializeAuth`.**
   Omit it and Google sign-in breaks entirely — both the popup path and the mobile redirect path.
   The error message does not point at this.

5. **Handle popup sign-in failure by falling back to redirect.** iOS blocks popups
   unpredictably. Catch `auth/popup-blocked` and
   `auth/operation-not-supported-in-this-environment`, then call `signInWithRedirect`. And call
   `getRedirectResult()` on boot to finish the round trip.

6. **Map auth error codes to human sentences.** `auth/unauthorized-domain` should read
   *"This web address isn't authorized in Firebase yet (Setup step 4)"* — not a raw error code.
   You will hit these yourself during setup; the good messages pay for themselves immediately.

7. **Re-find items inside `setTimeout` callbacks.** A Firestore snapshot may have replaced the
   entire `items` array between scheduling and firing, so your captured object reference is stale
   and writing to it does nothing:
   ```js
   setTimeout(() => {
     const it = items.find(x => x.id === id);   // re-find — do NOT reuse the old reference
     if(!it) return;
     it.checked = false; it.onList = false; persistItem(it);
   }, 550);
   ```

8. **Swipe-to-dismiss must not fight inputs.** Only start the drag when the sheet is scrolled to
   the top *and* the touch didn't start on an interactive element:
   ```js
   const noDrag = el => el && el.closest('input,textarea,select,button,.seg,.stepper');
   if(sheet.scrollTop > 3 || noDrag(e.target)) return;
   ```

9. **Bump the service worker cache name on every meaningful deploy** (`pantry-v1` → `v2` → …) or
   phones will serve an old shell indefinitely. Pair it with the `controllerchange` auto-reload
   in §7.5.

10. **Guard against double-subscribing** to `onSnapshot`. Auth state changes can fire more than
    once; two live listeners means every render runs twice and edits appear to fight each other.

11. **Escape all user input** before injecting it into `innerHTML`. The app renders via template
    strings, so there's a small `esc()` helper applied to every interpolated value. With staff-
    entered data this is not optional.

12. **Optimistic local updates, then persist.** Mutate the in-memory item and re-render
    immediately, *then* fire the Firestore write. Waiting for the round trip makes every tap feel
    like a 300ms lag. The snapshot listener reconciles a moment later.

---

## 10. Adapting this to a boutique hotel

The mechanic transfers unchanged. What changes is vocabulary, roles, and a couple of extra fields.

### 10.1 Direct vocabulary mapping

| Kanban (household) | Hotel equivalent |
|---|---|
| Needs list (master library) | **Par list** — everything the property stocks |
| Shopping list | **Order list / requisition** — what's needed this cycle |
| `store` | **Supplier** (Sysco, linen service, local cash-and-carry, Amazon) |
| `dept` | **Category** (Guest amenities, Linen, Cleaning chemicals, Minibar, Breakfast, Maintenance, Office) |
| `routing: locked` | Contract-only — must come from that supplier |
| `routing: wait` | Best on the main order, but obtainable locally if urgent |
| `routing: anywhere` | Any supplier |
| `qty` | Order quantity (cases, units) |
| `detail` | SKU / size / spec |
| `photo` | Product shot so the right thing gets ordered |
| Check off in-store | **Received** — mark it in, it returns to par |

### 10.2 Fields worth adding for a hotel

The household version deliberately has none of these. A hotel probably wants some — but add them
one at a time, only when someone actually asks.

- **`par`** *(number)* — the target stock level. Enables "we're at 3 of a par of 12."
- **`onHand`** *(number)* — current count, updated at inventory. With `par`, you can auto-suggest
  the order list instead of relying on someone noticing.
- **`unit`** *(string)* — "case of 144", "each", "roll", "L".
- **`cost`** *(number)* — unit cost. Lets you total an order before sending it, which is the
  feature a GM will ask for within a week.
- **`supplierSku`** *(string)* — the code that goes on the actual purchase order.
- **`requestedBy`** *(string)* — which staff member flagged it. Accountability, and it lets you
  ask follow-up questions.
- **`requestedAt`** *(timestamp)* — how long has this been sitting on the list?
- **`location`** *(string)* — which storeroom/floor it lives in. Different from category.
- **`property`** *(string)* — only if there's more than one building.

**Strong recommendation: ship without `par`/`onHand` first.** Perpetual-inventory systems fail
because staff stop updating counts, and then every number is a lie. The tap-when-it-looks-low
model works precisely because it demands nothing but honesty in the moment. Add counting later,
for the ten SKUs where it genuinely matters, if the team asks for it.

### 10.3 Departments as separate lists

Use the `ITEMS_COLLECTION` pattern from §5. One deployed folder per department:

```
/                     → items_all        (GM, read/write everything)
/housekeeping/        → items_housekeeping
/kitchen/             → items_kitchen
/maintenance/         → items_maintenance
/bar/                 → items_bar
/overview.html        → read-only view of all four (the `family-overview.html` pattern)
```

Each folder is a copy of `index.html` with two lines changed: `ITEMS_COLLECTION` and `ALLOWED`.
The GM gets read access to all of them in the rules and a single overview page showing every
department's outstanding needs.

The duplication is real but it's two constants, and it buys hard isolation between teams with no
extra code. If it starts to hurt (say, eight departments), the refactor is to read the collection
name from the URL path and serve one copy — but don't build that until it hurts.

### 10.4 Real staff management

Hard-coding emails in `firestore.rules` works for a family. For a hotel with turnover, upgrade to
a `staff` collection and look it up from the rules:

```
match /staff/{email} {
  allow read: if request.auth != null;
  allow write: if request.auth.token.email == 'gm@hotel.example';   // only the GM edits staff
}

match /items_housekeeping/{itemId} {
  allow read, write: if request.auth != null
    && request.auth.token.email_verified == true
    && exists(/databases/$(database)/documents/staff/$(request.auth.token.email))
    && get(/databases/$(database)/documents/staff/$(request.auth.token.email)).data.dept == 'housekeeping';
}
```

Now onboarding someone is adding a document, not editing and republishing security rules. Build a
tiny admin page for the GM to add/remove staff. Note that `get()` calls in rules count as reads
against your quota — still trivially cheap at this scale.

**Also consider:** staff may not have Google accounts, or may not want to use personal ones. Options
in rough order of effort: Google Workspace accounts on the hotel domain (cleanest), Firebase email/
password auth, or a single shared department login (weakest — no accountability, but sometimes the
realistic choice for a housekeeping cart).

### 10.5 Features a hotel will want that a household didn't

- **Order history.** A household doesn't care what it bought in March. A hotel does — for
  budgeting, for seasonality, for supplier negotiation. Write a small `orders` collection: when
  someone hits "Submit order," snapshot the current list into one document with a timestamp and
  a supplier, then clear the flags. Cheap to build, and it unlocks the next three.
- **Email/export the order.** Generate the purchase order per supplier and email or PDF it. The
  print view (§5) is 80% of this already — the remaining 20% is grouping by supplier and adding
  cost totals.
- **Recurring / par-cycle items.** Things ordered every week regardless (milk, laundry). A
  `recurring: true` flag plus a "add all recurring items" button.
- **"Urgent" flag.** A guest-facing shortage (no towels) is categorically different from a slow
  restock. One boolean, one red tag, sorts to the top. Resist adding a five-level priority scale.
- **Per-room / per-floor requests.** Housekeeping noticing room 12's kettle is broken is a
  different workflow from restocking. Consider whether that's this app or a separate maintenance
  ticket list — it's probably separate, and trying to make one app do both is how this stays
  simple or stops being simple.
- **Notifications.** iOS PWAs support web push from iOS 16.4+, but only for home-screen-installed
  apps and it's fiddly. A daily digest email is usually the better first answer.

### 10.6 What to keep exactly as-is

- **The two-list mechanic.** Don't add statuses. "In library" and "on order" is enough. Every
  "pending / approved / ordered / received / cancelled" state machine you add is a state someone
  has to remember to update, and they won't.
- **Check-off-restocks-it.** Don't make people delete things.
- **The Undo toast.** People fat-finger constantly on phones.
- **Search that offers to create what you typed.** No dead ends, ever.
- **Tags only when they carry information.** The instinct to label every row is what turns a
  scannable list into wallpaper.
- **Optimistic UI.** Every tap must feel instant.
- **The single accent color.** See below.

---

## 11. Design notes

The app follows a specific coffee-brand identity, so the *palette* isn't transferable — but the
**structural rules** are, and they're the reason a 130-item list stays readable on a phone:

- **One accent color, applied to ~10% of the surface.** An earlier version color-coded each store;
  it was removed because it turned the screen into confetti. One teal for "active / selected /
  on-list," plus one warm red used sparingly for warnings and destructive actions. That's it.
  **60-30-10:** ~60% white/neutral, ~30% dark text, ~10% accent. When a screen feels busy, remove
  an accent element rather than adding one.
- **One typeface** (Montserrat here), carrying hierarchy through weight (900/800/700/600/500)
  rather than through size or color. All-caps labels get 0.5–1.5px letter-spacing; lowercase gets
  none.
- **No cards, no shadows on rows.** Items are just text with a hairline divider underneath. Cards
  add 16px of padding per row, which costs you two visible items per screen for no information.
- **One loud element per section** — the bold department header with an accent underline. Everything
  else is quiet.
- **Everything reachable by thumb.** Search dock and primary actions live at the bottom of the
  screen. The top of a phone screen is for information, not controls.
- **Bottom sheets, not modals or new pages.** They preserve context and dismiss by swipe.
- **No emoji in the UI.** Inline SVG icons, stroked, consistent weight.
- **Respect `prefers-reduced-motion`** on anything you animate.

Whatever the hotel's brand is, apply it through *one* accent color and *one* typeface, and keep
the rest of the structure.

---

## 12. Suggested build order

Ship something usable in a day, then iterate against real use. In this order:

1. **Single HTML file, `localStorage` only, no auth.** Get the two-list mechanic working and put it
   on a phone. This is a few hours. Do not skip to Firebase — you want the interaction right first,
   and you want to be able to change your mind about the data model while it costs nothing.
2. **Seed real data.** 50–150 actual items with real suppliers and categories. The app is
   unevaluable with fake data — you can't tell if the grouping works until it's the real
   inventory. Get the hotel's existing order sheets and parse them into the `SEED` array.
3. **Get it in hands.** Deploy to Pages, add to home screen, let one department use it for a week
   in single-device mode. Fix what they complain about. This is the highest-value step in the
   entire list and it's tempting to skip it.
4. **Add Firestore + Google auth.** Now sync matters, because more than one person wants in.
5. **Add the second department** (the `ITEMS_COLLECTION` pattern) once the first is happy.
6. **Add the manager overview page.**
7. **Then, and only when asked:** order history, cost totals, par levels, PDF export.

**The general principle:** every feature in this app exists because someone hit a wall without it.
Nothing was built speculatively. That's why it's 1,600 lines and still does everything it needs to.
An inventory app that tries to be complete on day one becomes an inventory app nobody uses on
day two.

---

## 13. A starting prompt for the agent

> Build a shared replenishment app for a boutique hotel, following the architecture in this
> document. Start with **phase 1 only**: a single self-contained `index.html` — inline CSS and
> vanilla JS, no framework, no build step — implementing the two-list kanban mechanic
> (par list ⇄ order list) backed by `localStorage`.
>
> Use the item schema from §4, with `store` renamed to `supplier`. Implement: the tap-to-add /
> tap-to-receive loop with the 550ms delay and Undo toast, category grouping with collapsible
> sections, supplier filter chips, global search with "add what you typed as new," and the
> bottom-sheet editor. Apply the design rules in §11 with [the hotel's brand color] as the single
> accent.
>
> Seed it with the items in [attached order sheet]. Read the gotchas in §9 before writing any
> iOS-facing code — in particular, build a custom confirmation dialog rather than using
> `window.confirm`, and set `history.scrollRestoration = 'manual'`.
>
> Stop after phase 1 and show me the working app on a phone. Do not add Firebase, auth, par
> levels, or order history yet.

---

*Reference implementation: a working household version of this app, deployed and in daily use.
Every pattern, code sample, and gotcha above is taken from its shipped source.*
