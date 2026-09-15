# Features

Two views of the same app. **The tour** is the coherent walk-through — read this
first. **The full list** below it is the granular catalogue, organized by area,
for when you want to know whether some specific thing exists.

Screenshots live on the [Screenshots](Screenshots) page; the design rationale
behind any of this is in
[ARCHITECTURE.md](https://github.com/joshg253/Lectio/blob/main/ARCHITECTURE.md).

## The tour

Full detail lives in the wiki — **[Features](https://github.com/joshg253/Lectio/wiki/Features)**
and **[Multi-user & APIs](https://github.com/joshg253/Lectio/wiki/Multi-user-and-APIs)**.
The short version:

- **Fast triage** — three-pane reader, keyboard nav, context menus, manual and
  feed-provided tags, read history, search (with a Search button and a clear
  control; in the Saved view it also matches the saved article's text, not just
  its title), and a Readability/web-view proxy.
  Bulk mark-as-read shows an **Undo** toast that restores exactly that batch.
- **Bulk actions from a checkbox selection** — every post row carries a
  checkbox; opening a post checks its own box too, and **Select All** grabs the
  whole current view (every post the current filters match, not just what's
  scrolled into view). Selected posts can be **tagged** (add and remove in the
  same pass, with a clickable chip for every tag already on the selection so
  removing one never depends on retyping its exact stored spelling),
  **starred/unstarred** (same short undo window as a single unstar), added to a
  **YouTube playlist**, or **moved to a different feed** — including out of
  Saved Articles onto a real subscription once you've found its feed. Each row
  also carries its own tag icon beside the star, filled when the post is
  tagged, opening the same Edit Tags dialog for a one-off add or remove.
  **Date dividers** appear in the post list when sorted by published/received
  date.
- **Filter, then act on the whole result** — *Filter this view* narrows the
  post list as you type — by title, link or feed name — separately from
  **Search**, which is a server query that changes what's fetched. **Move all
  shown to feed…** then files everything the filter matched, resolved
  server-side, so it covers the whole view rather than just what's scrolled
  into view.
- **Rich content** — embeds that actually render (curated trusted-host
  allowlist), inline podcast audio (including audio borrowed from a separate
  host feed), file attachments, recovered YouTube/Bandcamp/SoundCloud embeds,
  and a **persistent audio player** bar that keeps playing as you navigate.
- **Lead images** — per-feed extraction strategies with side-by-side
  comparison, smart crop/fit tuning, caption sourcing, junk-image rejection,
  and full-resolution webcomic panels. A configurable **portrait-image max
  width** (Settings → Appearance) keeps tall images from dominating the pane
  while wide images stay full-width. Feeds that carry no image at all still get
  a cover when the page nominates one, so an entry that is pure prose plus a
  download link isn't left blank.
- **Images keep the author's layout, and stay a sane size** — an image the author
  set left or right keeps its float, with the text wrapping around it as written
  (it stacks full-width on a phone, where a half-column image reads worse than a
  whole one). Oversized images are re-encoded rather than served whole: a 4K PNG
  is within the dimension cap yet can still weigh 12 MB, so anything past a byte
  budget becomes WebP — losslessly for logos, diagrams and line art, where lossy
  compression would smear the edges. The budget lives in **Administration → Image
  cache**, beside retention and max dimension.
- **Automation** — highlight, mark-as-read, tag-filter, deduplicate,
  email-article, outbound-webhook, save-to-Instapaper, **save/star-article**
  (auto-saves into a pinned Saved **Inbox**), add-to-YouTube-playlist, and
  add-to-Quire rules; scoped to all feeds, a folder, a feed, or a
  multi-selected set; run history shows exactly what each run touched. Once the
  list grows past a screenful, a **type filter** above it narrows to one kind of
  rule — chips for the types you actually use, each with its count — and the list
  keeps its scroll position when you toggle a rule rather than jumping to the top.
  A **tag-filter** rule's tag list autocompletes from the tags the feeds in that
  rule's scope have actually published, **with the number of posts carrying
  each** — so you can see that a tag is on 9 of 10 posts before you filter on it,
  instead of guessing at a vocabulary you've never seen. Type multi-word tags
  naturally (`+Steam Deck`); the suggestion fills in the stored form. If a
  tag-filter test finds **nothing**, it now says why when the cause is a
  rescuing tag — `-mac, +pc` cuts nothing on a feed that tags every PC game's
  Mac release, and silently matching zero is otherwise indistinguishable from
  working. The same goes for a `+tag`-only filter, which rescues from drops but
  never cuts on its own: the test says so and points at `++tag` (keep only
  these) and `-tag` (drop these). A post's feed-tag chips show the first eight
  with a **+N more** to reveal the rest — some publishers ship 28 tags a post and
  bury the useful one, and a tag with no chip can't be filtered on at all.
  Clicking a tag in the Saved sidebar stays in Saved, rather than throwing you
  into the Feeds view with an empty list.
  Opening the rule form from a feed's right-click menu scrolls the
  form into view rather than leaving it off-screen at the top of a long list.
- **Keep vs. to-do** — **tagging a post keeps it forever**: it triggers a full
  offline capture (page + images) so tagged posts survive a dead feed, while
  **starring** is the lightweight "needs dealing with" marker. A post is kept
  (never auto-pruned, archived offline) whenever it's starred **or** tagged; the
  unified **Saved** view browses everything kept, filterable per feed and per tag.
  Typing a tag **autocompletes from your existing tags**, so they stay consistent
  instead of sprouting near-duplicates. A few sites need special handling to
  capture properly (a page that is images rather than prose, or a player the
  page loads with JavaScript); those have per-site adapters and need no setup.
- **Dropping a feed offers to deal with what you kept from it** — bring its
  kept posts back to the top of the Inbox, so what you saved from it is the
  first thing you see rather than something filed months deep, or, when the
  feed itself was the mistake, drop the lot: untag, unstar and delete the
  offline copies in one go.
- **Read-it-later** — save any page via menu, bookmarklet, `/api/save` (share
  sheets), or a browser extension that ships the rendered page past paywalls;
  saved articles get offline capture, tags, and an e-ink **Read Mode** at
  `/read` (paginated, Supernote-friendly). It's the same library in an e-ink
  shape rather than a separate app: the same kept items, the same dates, the
  same tags. You can **sort** (newest / oldest / received — oldest is how you
  read a comic backlog), see each post's **date** in the list and under the
  headline, and **tag from the device** by tapping names in a panel rather than
  typing.

  **Archive and Delete are the two ways to deal with a saved item.** A star
  means *to-do*, not *unread* — you can read something and still not have
  decided what to do with it — so saved items carry a second layer beyond
  read/unread. **Archive** means "done, but keep the contents": it drops the
  star, takes the item out of the inbox, and marks it read, while tags, the
  offline copy, and protection from cleanup all survive. **Delete** means "done,
  and I don't need this": star and tags both go (with a confirm naming the
  tags), along with the offline copy. Neither removes an ordinary feed post —
  it simply goes back to being one. Both mark the item read, because acting on
  something from the list *is* dealing with it, and both show up in **History**.

  **Inbox** holds what you have starred and not yet dealt with — a star means
  *to-do*, so tagged-but-unstarred articles live under **Tags** instead of
  padding the queue. It opens most-recently-starred, because a to-do pile is
  ordered by when you added to it; pick another order and it sticks, and leaving
  the Inbox restores whatever order that view had before.

  **All Saved** sits next to it with everything kept — the same set the main
  app's Saved view shows.

  An article is marked read when you
  reach its **last page**, not when you open it — so browsing the backlog to
  decide what to read no longer clears it behind you. A one-page article counts
  as read as soon as it's open, since the whole thing is on screen.
  A **Scan Saved for duplicates**
  utility (with side-by-side Compare and dead-link checking) cleans up
  same-article-different-URL saves — it never pre-selects anything, and only
  **Check URLs** arms a copy for deletion, and only when that copy's link is
  provably dead. Titles are editable inline in the dialog (✎), for saved copies
  whose title has drifted from the live post; **Re-fetch content** re-extracts an
  article in place, to repair a bad initial capture or to pull the full text of a
  post whose feed only sent a teaser. It works on **any post with a link** —
  captures (including ones already filed onto a real feed) and ordinary feed posts
  alike, so a truncated article can be fixed without first tagging it — and the
  result is pinned, so the next refresh can't put the thin version back. Worth
  trying whenever a capture came out wrong, since a page that extracted badly once
  often extracts correctly later. A re-fetch updates the article's **Received**
  date, never its **Pub** date — Pub stays the date it was published.
  For a page the reader mangles outright — a manual or docs-style page whose
  text is scattered rather than sitting in one article body — **Capture the
  whole page** (a checkbox on Save Article, and **Re-fetch full page** in the
  post menu) keeps everything instead of extracting. It's off by default on
  purpose: on a normal blog post it also keeps the nav and sidebars that
  extraction strips, so it's the escape hatch, not the better setting.
  Starring or tagging a post whose feed only sent a **teaser** re-fetches it
  automatically — a full article is never re-fetched, because the live page may
  since have become a paywall or a 404 and overwriting a good copy at the moment
  you decided to keep it is the worst possible trade. Bulk auto-tagging never
  triggers it; only starring or tagging something yourself does.
  **File saved articles** matches
  unfiled saves to the subscribed feed they came from (grouped by host, reviewed
  per host before anything moves) — the usual case after importing a read-later
  library built from feeds; an **Instapaper CSV import**
  brings your whole library over with tags and archive state — and tells you how
  much of it belongs to feeds you already follow, so a fresh import doesn't
  quietly become an unfiled backlog; **Unstar tagged articles** clears stars that
  a tag has made redundant — since a tag keeps an article on its own, a star on
  a tagged article is just clutter in the read-later queue. You pick which tags
  to clear, tag by tag, and nothing is preselected. Tags whose names suggest a
  reading queue (`to-read`, `later`) are flagged and left out of "select all",
  because there the star *is* the queue rather than a redundant copy. Only the
  star is removed: the tag, the article, its read state and its offline copy all
  stay. An article carrying several tags keeps its star until every one of those
  tags is selected, so the count on the button is the honest total rather than
  the sum of the rows.
- **Clean up article** (🧹 in the reading pane) — an Aardvark-style editor for a
  post's body. Hovering outlines the element under the cursor and clicking
  removes it; `W`/`N` widen and narrow the selection, `I` isolates (keeps only
  what's selected and drops everything else), `Ctrl+Z` undoes, `Esc` cancels.
  Nothing is written until **Save**, and **Revert cleanup** (📄 next to it)
  restores the article exactly as the feed served it. Good for share widgets,
  "related stories" blocks, newsletter footers, and the player chrome that
  captured pages drag along. What you removed is recorded per post, so a future
  release can promote a removal into a rule for the whole feed.
- **Archive old stars** — the Saved Inbox holds what you starred and have not
  dealt with, so years of older stars sit in it forever. Pick a cutoff (a week, a
  month, a year) and archive everything older in one pass: it leaves the Inbox and
  is marked read, while tags, the offline copy and protection from cleanup are all
  kept, and anything can be un-archived. Shows the age spread and the resulting
  Inbox size before you commit.
- **Re-fetch is undoable, and falls back to the Internet Archive.** Re-pulling an
  article stores the previous body first, so *Revert* puts it back if the result is
  worse. If the publisher now serves a parked page or a section index over the
  article's own URL, Lectio notices, refuses to overwrite your copy with it, and
  asks the Wayback Machine for the real one.
- **Batch re-fetch a feed or folder** — right-click a feed or folder in the Saved
  tree and pick *Re-fetch all articles…* to re-pull every kept article in it. It
  tells you the count, how many sites it touches and how long it will take before
  you commit, then runs in the background so you can keep reading. **It is
  deliberately slow**: requests are paced globally and per site, sites are visited
  in rotation rather than in runs, and a site that keeps failing is dropped. Every
  protection the single-article re-fetch has still applies to each article, so a
  wrong page is refused rather than written and any one result stays revertible.
  **Starting a second one queues it** rather than refusing — one batch runs at a
  time, but you shouldn't have to wait at the keyboard and remember to come back.
  A status pill in the bottom-left corner shows what is running, how far along it
  is, the measured time remaining and what is queued behind it, with **Stop** for
  the current batch and **Remove** for anything queued. It survives a reload and
  shows up in any tab.
- **Picks up where you left off** — close the tab, press Back once too often,
  or swipe the app away, and reopening Lectio returns you to the same article,
  scrolled to the same place. It also installs to your home screen as a
  standalone app via the bundled web app manifest.
- **Reader view is a pull-down** — on a phone, pull down from the top of an
  article to toggle Reader view, and pull again to come back.
- **Off-site links always open in a new tab** — following a link in place
  would lose your position, and on a phone Back no longer leaves the app, so
  there'd be no cheap way back; an off-site link therefore never navigates the
  reading tab away from you.
- **Phone layout** — below 720px the three panes stack and one shows at a time
  (folders → posts → article), with a back control on each and Back stepping down
  the stack rather than leaving the page. It is the *same* app, not a second
  reader, so lead images, per-feed thumbnail crop and zoom, embeds and the
  full-image webcomic view all work there without being ported.
- **Landscape is 40/60, and the divider drags** — a rotated phone gets the list
  and the article at 40/60 rather than an even split, resizable by fingertip and
  remembered separately from the desktop's three-pane widths.
- **Swipe left or right in an article** to move through the list.
- **Save articles to read without a connection** — Read Mode's *Save 20 for
  offline* precaches the next articles in the current node, images included, and
  reports articles and images separately (images failing is a degraded read;
  articles failing is no feature). Built for the Supernote, whose browser has no
  download handler at all, so a service worker serving the navigation is the only
  in-browser route left. Pressing it again saves the next 20 you *don't already
  have*, not the next 20 by position — so new arrivals at the top of the Inbox
  can't shift the list out from under the cursor and leave a gap.
- **Archive, Delete and mark-read work offline too** — the action applies on the
  spot and is queued on the device, then replayed when the connection returns, so
  reading on a train is not read-only. A badge shows *"3 changes waiting to sync"*
  in both the reader and the article list while anything is still pending, and
  the queue survives the browser being killed. Tagging queues too; the only
  difference offline is cosmetic — a tag you type is shown exactly as typed until
  it syncs, because the tidied-up name (`Guitar Lessons` → `guitar-lessons`) comes
  back from the server.
- **Folders are a drawer on a phone** — a hamburger top-left slides the tree over
  the post list rather than replacing it, so you can see what you are leaving.
  Tapping the dimmed list, or picking a folder, closes it.
- **Curation state reads at a glance** — grey outline when unset, filled accent
  when set, for all three axes: unread, starred, tagged. On a phone, tapping the
  tag button reveals a finger-sized ✕ on each tag, since the desktop's hover-to-
  reveal control is unreachable by touch.
- **Saved's two sections share the column** — collapse *Folders* and *Tags* rises
  to fill the space, its header directly under the collapsed one. Collapsed, Tags
  still parks at the bottom; open alongside an expanded Folders, it takes about
  an even share of what is left after the app chrome.
- **The sidebar splits by mode** — *Feeds* is the folder list and nothing else;
  *Saved* has two independently collapsible sections, **Folders** and **Tags**. A
  tag only ever filtered kept articles, so it now lives only where it applies.
- **On a phone the article view is one pinned row** — `< Posts`, then mark/star/tag,
  then reader view / web view / open in tab / share. Title, byline and feed · date
  scroll away with the article instead of taking half the screen. Suggestion chips
  and the +/- filter triangles are omitted there.
- **Feed Properties is tabbed by job** — *Info*, *Content* (what arrives: dev.to
  filters, YouTube Shorts, subscriber-only posts), *Tuning* (how it looks: images,
  thumbnails, feed type), *Maintenance*, *History*, *Automations*.
- **Hide subscriber-only posts** — a per-feed toggle for paywalled feeds. A paid
  Substack post arrives as nothing but a "Read more" link, which Lectio spots
  without any marker from the publisher, and marks read at fetch time so it drops
  out of Unread while staying findable under All.
- **Bulk actions on the view you drilled into** — pick a tag (optionally narrowed
  to one feed) and either **unstar everything here** or **delete the tag
  everywhere**. The button carries the real count, so the set is stated before you
  press it. Both work in Read Mode too, as visible buttons rather than a
  right-click menu, and deleting a tag there takes two taps.
- **Feed tag suggestions** — tags the feed (or its page) provides appear as chips
  under a post, so filing is one tap. A chip you never want from that feed gets an
  **×**; it stays hidden until you restore it from Feed Properties → *Hidden tags*.
  Nothing is hidden automatically: a feed tagging every post "Lessons" is boilerplate
  by any measure and still exactly the tag you want when filing a guitar lesson.
- **Sort is remembered per view** — Feeds and Saved each keep their own order, so
  reading a publish-date backlog in one doesn't re-sort the other. Views with a
  natural order of their own (the Saved Inbox opens most-recently-starred) use it
  without disturbing what you last chose; leaving them restores it.
- **Retention** — per-folder *Delete after read* (nightly), a **Purge old
  posts** utility with preview, and tombstones that keep deleted posts from
  resurrecting (swept only after they leave the publisher's feed window).
  Starred and tagged posts are never auto-deleted.
- **Feed management** — OPML, resilient RSS/Atom auto-discovery (survives
  stale autodiscovery links and schemeless input, and prefers a blog's own feed
  over the domain-wide firehose on multisite hosts like
  `devblogs.microsoft.com/<blog>/`). Sites that advertise no feed at all but
  hide its address in the page are handled too — paste a Tapas series URL
  (`tapas.io/series/<slug>`, the numeric form, or any episode link) and it
  resolves to that series' feed. When a site advertises a feed that is
  provably gone, it says so and offers a Page Feed rather than handing back an
  address that can't be subscribed. Page Feeds for feedless
  sites, dev.to filtered feeds, YouTube & DeviantArt sync, Bluesky image
  recovery, per-folder refresh cadence, feed compare, fetch history,
  duplicate-feed scanning, and curation-preserving unsubscribe/combine/move —
  unsubscribing a feed that has starred/tagged posts defaults to **keeping**
  them: the feed leaves the tree but its curated items stay browsable per feed
  in Saved. Per-post fixes: delete (tombstoned), edit date, edit title, and
  **edit URL** — repoint a post at a moved or dead source link (a retired
  feedproxy/FeedBurner redirector, or a site reorganization), then **Re-fetch
  content** to pull the article from its new home. The star, tags and read
  state are kept: only the link changes. Per-feed, **edit Website** in Feed
  Properties when an author moved domains without updating their feed's
  `<guid>`/`<link>`: it rewrites every post link onto the new domain (carrying
  stars/tags/read state), records the rule so re-ingested items stay corrected,
  and fixes the site link, favicon and duplicate-scan pairing too. For an author
  who moved more than once, **Other domains** in the same dialog lists every
  domain declared for that feed and lets you add or remove one by hand — needed
  because edit Website can only declare a domain it can still see in the feed,
  which leaves an *older* dead domain with no way in. Adding one migrates any
  posts still on it; a domain with none left is still worth declaring, since it
  pairs old saved links with their current twins in the duplicate scan.
- **Integrations** — Reddit (submit + authenticated fetching), Pinterest
  (pin lead images), Quire (tasks), Instapaper, email (Resend), webhooks;
  per-user OAuth with optional shared-instance credentials. On Star can
  fan out to any of them.
- **Reliability** — conditional GET, per-feed/domain backoff, GUID-churn
  suppression, WebSub real-time push, WAL-mode SQLite, and browser-identity
  fetch fallback for feeds whose servers refuse the default client.
- **Multi-user** — isolated per-user databases with shared content caches;
  **GReader**, **Fever**, and **Miniflux v1** API compatibility.
- **Data portability** — Takeout-style ZIP export/import, online-safe
  backups, and one-shot migrators for **Inoreader, Miniflux, FreshRSS, and
  tt-rss** (feed URLs canonicalized so variants merge, not duplicate).
- **Browser-extension quick subscribe** — answers Feedbin/Nextcloud News
  `?subscribe=` URL patterns, so RSSHub-Radar's quick-subscribe drops feeds
  straight into the Add Feed dialog.

## Full feature list

## Reading experience
- Folder tree with recursive post list; read/unread, saved/starred, tags, sort, and filter
- Keyboard navigation throughout
- **Context menus** — right-click (or long-press) a feed, folder, or entry for contextual actions (mark feed/folder as read, etc.) without leaving the current view
- **Manual tags** — tag any article from the article pane (the **Add tags** button); tags appear in the left-pane Tags list. Clicking a tag (sidebar list or article chip) shows **all** articles with that tag (read included); picking a folder/feed afterward restores the read filter you had before (e.g. Unread), the same way Starred/History do. Remove a single tag from a post with the `×` on its chip, or right-click any tag → **Delete tag everywhere** to strip it from every post (the tag drops out of the sidebar once nothing references it)
- **Bulk mark-as-read** — toolbar dropdown or context menu; updates the visible list in-place with no page reload
- **Read History** — reverse-chronological list of individually-opened articles, capped at 2,000 entries (main menu or folder-pane footer)
- **Readability view** — extracts clean article text from the source page
- **Web view proxy** — fetches source pages server-side when sites block embedding; detects Cloudflare/paywall pages
- **Search** within the current scope
- **YouTube duration prefix** — `[H:MM:SS]` shown in post list and title for YouTube feeds
- **Inline podcast player** — entries with a podcast audio enclosure get a native `<audio>` player (plus a download link) at the top of the article. Audio is detected by MIME type or by the file extension on the URL path, so query-string/auth-tokened URLs and untyped enclosures still match; if a feed has no enclosure but its entry link points straight at an audio file, that's used instead. Audio that lives only in `<media:content>` / `<media:group>` (which the underlying feed library drops) is recovered too: the raw feed is re-parsed in the background on first open and the resulting per-entry audio URL is cached, so the player fills in without slowing the article open
- **Podcast audio from a separate host feed** — some sites publish a *website* feed (rich show notes, no audio) while the MP3s live in a separate feed on a podcast host (Libsyn, Buzzsprout, Transistor, Megaphone, Simplecast, …). When an entry has no playable audio, Lectio finds that host feed (referenced on the episode page) in the background and **borrows the audio into the website feed**: it matches each post to the right episode (by title, then episode number) in the host feed and plays its MP3 inline — so you get notes *and* audio in one subscription, no duplicate feed. If an episode can't be matched, the article instead shows a one-click **Subscribe to the audio feed** banner (only when that feed isn't already subscribed). These discovery/borrow fetches identify honestly as Lectio by default, escalating to a browser User-Agent only when a host actually refuses (HTTP 403) — the Cloudflare-gated podcast hosts — so we never spoof a site that's happy to serve us
- **Attachments** — non-audio enclosures (magazine PDFs, EPUBs, and other downloadable files) are listed in an **Attachments** section at the foot of the article, each as a direct download link with its file name and size (placeholder sizes are hidden). Audio enclosures are skipped here since they already appear as the inline player above
- **Attachments panel (kept articles)** — a kept (starred or tagged) article's offline capture grabs every file it links to, not just RSS enclosures; the Attachments panel under a kept article's body lists every file the archive captured, individually or all-deletable, and lets you save one that the feed's own attachment-extension policy doesn't cover without widening that policy for every other post
- **Inline LaTeX math** — math-heavy blogs that ship their own MathJax/KaTeX source (`\(...\)`/`\[...\]`) get it typeset in the article pane via a bundled KaTeX, instead of showing as raw source
- **Embeds that actually render** — `reader`/feedparser sanitize feeds by *destroying* anything off their allowlist (iframes, SVG, MathML, audio/video), so embedded videos and players silently vanish. Lectio parses feeds with that sanitization disabled and applies its **own** allowlist instead, keeping `<iframe>` embeds from a curated trusted-host list (YouTube, Vimeo, Dailymotion, Twitch, SoundCloud, Bandcamp, Spotify, Twitter/X, CodePen, Reddit, Archive.org) as sandboxed players, plus sanitized inline SVG and MathML — while still dropping scripts, event handlers, and unsafe URLs. So a video embedded mid-article just plays
- **Recovered YouTube embeds** (legacy/backfill) — the feed library strips the embed `<iframe>` from post content (e.g. a WordPress YouTube block), leaving an empty figure with the video id gone. Lectio re-parses the raw feed (with sanitization off, where the original iframe survives), caches the recovered video id(s) per entry, and rebuilds a privacy-enhanced `youtube-nocookie` player in place — so videos embedded mid-article actually play. Recovery shares the same raw-feed re-parse as the podcast-audio fallback; a newly-seen post queues the scan and fills in on the next open
- **Inline rendering fixups** — emoji glyphs embedded as images (WordPress wp-smiley, IP.Board/twemoji) are sized to match the surrounding text instead of rendering as full-size images; body images load with `referrerpolicy="no-referrer"` so hotlink-protected hosts (which swap a placeholder image when the referer is foreign) serve the real image, and known hotlink hosts are routed through the built-in image proxy so even a previously cached placeholder is bypassed. The proxy keeps a server-side cache of fetched images (`LECTIO_IMG_CACHE_DAYS` last-accessed retention, `0` = keep forever; downscaled to `LECTIO_IMG_CACHE_MAX_DIM` px on the longest side — both adjustable in the Administration page), so images load faster on revisits and survive short-lived signed CDN URLs (e.g. DeviantArt/wixmp) even after their tokens expire
- **Bare-text feed rendering** — feeds that ship a plain-text summary instead of HTML (bare `https://` URLs, line breaks as literal or double-escaped `<br>`) get those URLs linkified and breaks rendered, rather than shown as unstyled literal text; bare image URLs render as inline images, and inconsistently double-escaped ampersands in links (e.g. `&amp;amp;`) are normalized so the links actually work; genuinely plain prose is left in a whitespace-preserving block
- **Rachel by the Bay** support.
- **Persistent audio player** — podcast/audio posts show a **Play** button that loads the track into a global player bar pinned to the bottom of the app (now-playing title, play/pause, seek scrubber, playback speed). Playback keeps going as you move between posts; any audio a feed embeds in its own post body is pulled into the same bar (never two streams at once), and clicking the now-playing title jumps back to the post it came from without interrupting playback
- **Feed-provided tag chips** — feeds that publish per-entry tags (RSS/Atom `<category>`, e.g. dev.to or WordPress) show them as **[ + tag ▲ ▼ ]** chips in the post header, captured at ingest so they render instantly (with an article-page fallback for entries the feed never tagged). **+** adds the tag as one of your own tags on that post; **▲**/**▼** build the feed's Tag Filter rule (good tag / drop). The rule starts **off** so you can tune it while browsing, then arm it in the Automation rules list; once on, chip edits apply to unread posts immediately. The posts filter dropdown has a **Tags** submenu that filters the current selection (folder/feed + read state) by tag, and a tag chip in an article's header opens that tag scoped to the article's own feed
- **Recovered source embeds** — when an older article lost its player (the feed stripped the `<iframe>` before Lectio kept them), the missing YouTube/Bandcamp/SoundCloud embed is recovered from the source page and re-attached — including videos behind click-to-load facades (thumbnail-only lazy embeds, e.g. guitarworld.com) where the page HTML never contains an iframe at all. Bandcamp single-track players (domain-locked to the original publisher) fall back to the album player so they actually stream. A bare YouTube or Bandcamp album/track link sitting alone in its own paragraph is turned into an inline player (Bandcamp resolves the numeric embed ID from the album page on first open and caches it). Reader view re-injects allowlisted players the readability extractor would otherwise strip — audio players keep their proper fixed height instead of a 16:9 video box — and de-duplicates a repeated lead image
- **Decoded titles** — titles that arrive HTML-encoded (or double-encoded, as Tumblr does — `Magus&rsquo; Castle`) are decoded so they read correctly
- **YouTube embed options** — embeds default to the privacy-enhanced host; a per-user Integrations setting switches them to the standard host so Share / Watch Later work, and connecting a YouTube account (per-user OAuth) adds an **Add to playlist** control beneath each video embed (lists your playlists, creates new ones). A global Integrations toggle auto-hides **Shorts** across all YouTube feeds, and a **quota meter** estimates daily YouTube API usage against the cap

### Lead images
- Per-feed **image extraction strategy**: Auto-detect, Webcomic (source-page scrape), Artwork (for art-portfolio feeds like ArtStation), Feed content only, Source scraping, Media RSS, or None
- **Strategy comparison** in Feed Properties — runs all strategies against the current article, shows results side-by-side with actual image dimensions
- Pin any strategy result as the post thumbnail; set a custom URL or feed favicon as a fixed thumbnail (saving a custom URL re-enables thumbnails if they were disabled); choose thumbnail fit mode (Fill / Fit / Smart) and anchor position via a 3×3 grid
- **Smart crop sensitivity** — per-feed in Feed Properties (shown when fit mode is Smart): minimum fraction of the image the content-aware crop must keep (0.5–1.0, default 0.9); lower values crop more aggressively
- **Fill zoom** — per-feed in Feed Properties (shown when fit mode is Fill/cover): zoom multiplier (0.5–2.0, default 1.0); values below 1.0 show more of the image with black letterbox bars, above 1.0 crop more tightly than the default tight fill
- **Caption source** — Alt / Title checkboxes select which HTML attribute to show as the image caption; **↺ Auto** applies title-preferred logic with junk suppression; text is pre-loaded at refresh (no pop-in). For **Webcomic** feeds where the comic image carries no alt/title, the hover/secret text is pulled from the WordPress Webcomic plugin's alt-text balloon (falling back to `og:description`)
- Art-portfolio feeds (ArtStation) auto-assigned **Artwork** strategy; feeds in "comic"-named folders auto-assigned **Webcomic**
- GitHub release feeds (`github.com/*/releases.atom`) auto-assigned **og_scrape** strategy (GitHub generates a unique social-preview card per release) with list thumbnails suppressed
- ArtStation feed URLs normalized to `www.artstation.com/username.rss` at add time (avoids TLS hostname issues with underscore usernames)
- **Thumbnail fallbacks** — when source-page scraping finds no image (e.g. a JS-only portfolio page), the entry's own inline feed image is used instead of a blank; a feed pinned to Media RSS / Feed-content that extracts nothing falls back to the cached lead image; and "related posts" widgets are stripped before scraping so a post with no image of its own never borrows a sibling post's thumbnail
- **Junk-image rejection** — social share-button sprites (AddToAny/AddThis "Share"), analytics tracking pixels (statcounter "Web Analytics"), and inline emoji glyphs (WordPress wp-smiley, twemoji) are never chosen as a post's lead image, so image-less posts don't show a stray button/grey-pixel thumbnail with a bogus "Share" / "Web Analytics" caption
- **Inline SVG lead images** — when a post has no raster image but its content carries a raw inline `<svg>` (e.g. analogue.co firmware notes), that SVG is used as the list thumbnail and article lead image. It's sanitized (scripts, event handlers, and external/`href` references stripped — only drawing primitives kept) and served as a `data:` URI, so it stays vector and needs no outbound fetch. A `currentColor`-driven monochrome icon gets a neutral fallback color so it stays visible as a standalone image

### Automation
- **Highlight** — keyword/regex rules color-highlight matching titles and article body text
- **Mark as Read** — auto-marks matching entries at fetch time; scoped per feed, folder, or globally
- **Deduplicate** — marks newer duplicates read across feeds; URL slug, title, slug+title, fuzzy, or safe match modes; results logged with per-article detail
- **Email Article rules** — server-side rules that send matching articles via email (Resend); immediate or daily digest mode with Cc option
- **Email Article dialog** — a "choose a saved contact" dropdown (your default address plus Settings → Contacts) fills the "To" field, which still accepts any address you type; a "Cc me" checkbox copies you on the message and sets Reply-To to your address, so a recipient's reply reaches you (rather than bouncing off the no-reply sender domain)
- All rules fire automatically at refresh time; manual "Run Now" available
- **Quick rule from a post** — right-click a post title (in the list or the entry header) → Automation to open the rule editor with that feed pre-selected and the title pre-filled in the match field; right-click a feed name → Automation pre-selects that feed
- **Tag Filter** — tame firehose feeds by their own per-entry tags with one comma-separated spec: `-rust` drops rust posts, `+python` marks python a *good* tag that rescues posts from drops, `++python` *requires* it (whitelist); the post's **author** works the same way as a pseudo-tag (`-by-some-author` drops their posts, with ▲/▼ right on the author name); suppressed entries are auto-marked read at refresh; untagged entries are always kept
- **Outbound webhook** — POST matching entries to a URL, with an optional **batch mode** that groups all matches from one refresh run into a single `{entries:[...]}` request instead of one call per entry
- **Save to Instapaper** — send matching new entries to Instapaper (blank keyword = everything in scope)
- **Save/Star Article** — the Lectio-native read-later counterpart: matching new entries are starred into Saved and tagged `inbox`, surfacing in a pinned **Inbox** bucket at the top of the Saved tree; file items out by removing the tag. Blank keyword = everything in scope; already-starred entries are never re-tagged, so filed items stay filed
- **Add to YouTube playlist** — auto-adds new videos (including those embedded in any feed's articles) to a chosen playlist, with include-Shorts, mark-read, and min/max-duration options; quota-capped, no double-adds
- **Add to Quire** — creates a task in your Quire project for matching entries; rate-limit-aware with 429 backoff
- **Scoping** — a rule can target all feeds, a folder, a single feed, or a **multi-selected set of feeds** (deduplicate can run across a selected set, not just a whole folder); a Duplicate button clones a rule quickly
- **Run history** — per-rule and the global History tab expand to show exactly which articles each run touched; dedup runs also record the **kept** copy each duplicate was matched against
- **On Star** — starring an article can auto-send it to Instapaper, a YouTube playlist, email, Quire, and/or Reddit (Integrations → On Star)

### Feed management
- **OPML import/export**
- **RSS/Atom auto-discovery** — paste a website URL; probes for `<link rel="alternate">` and common feed path suffixes; RSS is preferred over Atom when both are advertised (RSS `<enclosure>` tags improve thumbnail availability)
- **Page Feed (FakeFeedz)** — subscribe to any webpage as a feed: new links mode or content-change mode, with optional CSS selector
- **YouTube folder sync** — sync a folder to a YouTube channel's video feed via YouTube Data API
- **DeviantArt** — DeviantArt's legacy RSS endpoint is WAF-blocked, so Lectio uses the DeviantArt API. Register a **Confidential** app at [deviantart.com/studio/apps](https://www.deviantart.com/studio/apps), put the Client ID + Secret in Settings → Integrations (per-user), whitelist the `…/deviantart/callback` redirect URI, and **Connect** your account (OAuth2 + PKCE).
  - **Watch feed** — one combined feed of new posts from everyone you Watch (via `/browse/deviantsyouwatch`), like a subscriptions timeline. A single feed refreshed with a few API calls — far friendlier to DeviantArt's per-user rate limit than one feed per artist.
  - **Add = Watch** — while connected, adding a `deviantart.com/<user>` URL Watches that artist on DeviantArt (so they show up in the Watch feed) rather than creating a separate feed. (Not connected → falls back to a standalone gallery feed.)
  - **Watch-list sync** — adds a gallery feed for everyone you Watch on DeviantArt (add-only). Runs automatically in nightly maintenance for connected users, and on demand from the Settings button.
- **Hide Shorts** — per-feed toggle (YouTube feeds only) to automatically mark YouTube Shorts as read at fetch time
- **Per-folder refresh cadence** — set a custom polling interval (1 min to once a day) that overrides the global interval for feeds in that folder; change it inline from the refresh dropdown on each row in Settings → Feeds → Folders, or by right-clicking a folder → Properties
- **Folders tree in Settings → Feeds** — expand any folder to list its feeds inline; folder rows have glyphs for Properties and Automation, and each feed row opens its Properties by clicking the feed name, with glyphs for Automation and disable/enable. Disabled feeds stay listed (greyed, sorted to the bottom) so they're easy to re-enable; a search box at the top filters the feeds live as you type
- **Compare subscribed feeds** — tick the checkbox on 2–6 feed rows in Settings → Feeds → Folders and click "Compare selected" to see a head-to-head breakdown of format, full-text vs summaries, image presence, date fields, and GUID type — the same chips used in the Add Feed picker
- **Feed Properties** — health status, post counts, backoff state, per-feed image and thumbnail tuning
  - **History tab** — a per-refresh log of recent fetch attempts (timestamp, OK/error, HTTP status, new-entry count, duration) with All / New entries / Errors filters, so you can see why a feed is stale or flagged problematic. Retention is bounded (newest `LECTIO_FETCH_HISTORY_KEEP` per feed, dropped after `LECTIO_FETCH_HISTORY_MAX_AGE_DAYS`)
  - **Pause / Resume updates** — suspend automatic fetching for a feed without unsubscribing
  - **Change URL** — update a feed's URL in-place; history, images, rules, and display prefs migrate automatically
  - **Automations tab** — shows which rules act on this feed (because they're scoped to it, its folder, or all feeds) and the recent automation runs that touched its entries, so you can see what Lectio is doing to a feed without reading the rules list
- **Duplicate feed scan** (Manage Feeds → Duplicates) — detects feeds subscribed more than once under different URL variants: trailing-slash differences, format-selector params (`?alt=rss`), and known equivalent/renamed domains (e.g. `old.reddit.com` ↔ `www.reddit.com`, and `tapastic.com` → `tapas.io`). Renamed domains are rewritten automatically when adding or importing feeds. Same-folder duplicates are auto-removed; cross-folder duplicates let you choose which folder to keep. Optional **Rescue unread posts** (default on) marks entries in the surviving feed as unread if the removed feed had them unread, preventing posts silently lost to Deduplicate rules from disappearing permanently.
- **Discovery resilience** — advertised `<link rel="alternate">` URLs are verified; when a site's autodiscovery points at a dead feed (e.g. a stale `/rss` left behind after a move), the conventional paths (`/feed.xml`, `/atom.xml`, …) are probed instead, and pasting the dead URL directly probes the same way. URLs pasted without a scheme (`www.example.com`) are accepted. Site-specific mappings cover sites whose pages don't advertise their feeds (paste a pinboard.in page like `/popular/` or a `u:user`/`t:tag` filter and the matching feeds.pinboard.in feed is found automatically)
- **dev.to filtered feeds** — paste a dev.to front-page or tag URL and the Add Feed dialog offers filters the raw RSS firehose lacks: top-posts window, English-only, minimum reactions, excluded tags — editable later in feed Properties → Tuning
- **Bluesky image and video recovery** — bsky.app RSS is text/image-only; Lectio pulls each post's images from the AT Protocol API so they show in the reader (including content-labeled posts), and recovers video posts too, with real inline HLS playback rather than a link out
- **Outbound fetch escalation** — an optional outbound SOCKS5/HTTP proxy (e.g. a VPN container on the same Docker network) can route feed fetches around geoblocks or per-IP rate limits, off by default and settable instance-wide or per user in Settings. A feed still failing through the proxy can escalate further — only in "As needed" mode and only off configured URLs — to FlareSolverr (real headless Chrome, purpose-built for Cloudflare/DDoS-Guard challenges) for a feed still showing an actual challenge page, then to a last-resort backend (e.g. a Tailscale exit node reaching a real home IP) as the final fallback. Settings → Feeds → **Fetch Tiers** lists which feeds are currently routing through each tier, so it's visible how much the proxy and the last-resort backend are actually being used
- **Curation is never dropped on unsubscribe** — removing a feed that has starred/tagged items offers to move that curation onto another feed first, with a per-entry checkbox list; **Combine** merges multi-selected feeds into one survivor (migrating stars, tags, and optionally unread state). **Move to feed…** carries one entry's star, tags, and read state onto another feed; **Move visible to feed…** batch-moves everything currently shown in the post list. Consolidating a duplicate feed moves its tags and stars onto the survivor
- **Delete post… / Edit date… / Edit title…** (entry context menu) — permanently remove a garbage entry (tombstoned against resurrection), fix a garbage published date, or rename a post; corrections are pinned so a refresh can't revert them
- **Redirector canonicalization** — starred articles whose links go through a feed redirector (FeedBurner feedproxy, FeedsPortal) are rewritten to the resolved URL so they outlive the redirector service
- **Folder hygiene** — each feed lives in a single folder; **Fix multi-folder feeds** finds drifted ones. Folderless feeds gather in a pinned **Uncategorized** folder. Deleting a non-empty folder offers unsubscribe-all or move-all. **View posts** jump links from Feed Properties and the Stale list open the feed's posts in the reader (e.g. to fix dates). Bulk multi-select in Settings → Feeds: move, disable/enable, mark-read, refresh, or unsubscribe in one action; a **Stale** sub-tab ranks active feeds by how long since their newest post
- **Browser-extension quick subscribe** — Lectio answers the `?subscribe=<feed>` (Feedbin) and `?subscribe_to=<feed>` (Nextcloud News) URL patterns: the Add Feed dialog opens pre-filled. With [RSSHub-Radar](https://github.com/DIYgod/RSSHub-Radar), enable Feedbin (or Nextcloud News) quick-subscribe and set its address override to your Lectio origin

### Icons
- **Feed favicons** — sidebar feed icons are resolved server-side via `/api/favicon`, which tries Google's faviconV2 service first, then falls back to the site's own `/favicon.ico`, and finally serves a neutral SVG globe placeholder. Results are cached in the image-cache DB so repeat lookups skip outbound fetches entirely. This eliminates console 404s for feeds whose domains Google's service can't resolve (private/less-indexed sites).

### Reliability
- Conditional HTTP requests (ETag / If-Modified-Since via `reader` library)
- Exponential backoff per feed and per domain on errors; 410 Gone permanently disables a feed
- HTML-response detection — surfaces "returned an HTML page instead of a feed" as a health error
- **GUID-churn suppression** — entries that reappear with a new GUID but the same URL slug, or the same title + date (within 7 days), are automatically marked read after refresh; a startup cleanup pass also retroactively deduplicates within each feed and across feeds that syndicate the same post
- Feed User-Agent: `Lectio/0.1 (+https://github.com/joshg253/Lectio)`
- WAL-mode SQLite for all databases

### Real-time updates
- **WebSub (PubSubHubbub)** — feeds that advertise a hub receive real-time push updates instead of waiting for the next poll; HMAC-verified, subscriptions renewed automatically. Requires `LECTIO_PUBLIC_URL` in `.env`. Feeds with a confirmed active push subscription show a small ⚡ glyph next to their name in the sidebar and in Settings → Feeds, so you can tell at a glance which feeds deliver instantly. Unsubscribing a feed also sends the hub a proper unsubscription request so the subscription is cleaned up immediately rather than waiting for it to expire.

### Read-later (Saved Articles)

Capture pages that don't come from any feed, Instapaper-style. Four ways in:

- **+ Save Article** in the app menu (paste a URL)
- A drag-to-toolbar **bookmarklet** (Settings → Account)
- A token-authenticated **`/api/save`** endpoint for phone share sheets / iOS Shortcuts (`?username=…&token=…&url=…` with your existing API token)
- The highest-fidelity path — a **browser extension**: Lectio speaks the [Readit extension](https://github.com/mahmoudalwadia/readit-extension)'s save protocol (`/api/bookmarklet/save`), so pointing that extension's Backend at your Lectio instance (Save token = your API token) gives one-click saves that ship the **rendered page from your authenticated browser** — paywalled and bot-walled articles arrive with full text, no server fetch involved

The page's readable text is extracted server-side into a local **Saved Articles** feed and the article is auto-starred, so it shows up in the Saved view, gets the starred archive's full offline capture (page + images), and supports read/unread, tags, and keyboard navigation like any other entry. Saving the same URL twice just re-stars the existing copy; a page that can't be extracted (paywall, bot-wall) is still saved as a starred bookmark and the archive worker retries the capture in the background.

**Saved view** — side-by-side **Feeds | Saved** tabs at the top of the sidebar switch between normal browsing and the starred/saved backlog (both in the familiar three-pane layout). Clicking a tab is a landing: it shows that mode's tree — an **All** row, a pinned **Inbox** (auto-saved articles tagged `inbox` by the Save/Star automation rule), then folders — without loading any posts until you pick one. The toolbar filter narrows the backlog: **All** shows everything kept, **Unread** just the not-yet-read part, and the Tags submenu slices it by your tags (e.g. `#toread` vs `#todo`).

**Scan Saved for duplicates** (Settings → Feeds → Utilities) — finds the same article saved under *different* URLs (tracking-param variants, or an Instapaper import overlapping earlier saves). Confirmed matches (same canonical URL or slug) arrive preselected to keep the best copy (extracted content first, then https over http, then the oldest save); same-title / same-text matches are listed as *possible* duplicates for manual review. Each group's **Compare** button lays the stored text of every copy side by side. **Check URLs** (per group, or a throttled **Check all URLs** pass) probes each copy's link: dead links (404/410, confirmed by a GET retry) are flagged and the kept copy automatically switches to a live one, redirects landing on the same page earn a "same destination" proof badge, and bot-walls (403/429) are marked inconclusive rather than dead.

**Migrating from Instapaper?** Settings → Import/Export → **Instapaper** takes your Instapaper CSV export and imports every bookmark into Saved Items, preserving its original save time. Archived Instapaper articles arrive already archived, your Instapaper tags (plus custom folders and the Liked/Starred flag) become Lectio tags, and each article's text is fetched by the offline archive worker after import (nothing is fetched inline, so large libraries import instantly).

### Read Mode (e-ink)

The **eInk** button on the avatar menu's theme row opens a distraction-free, light-themed reading app built for slow grayscale e-ink browsers (the Supernote Manta in particular). It's a self-contained page at **`/read`** (bookmarkable on the device) with a **2-pane browse**: a simplified tree of your saved items (folders, your tag buckets like `#toread`/`#todo`, and an **Archive** at the bottom) on the left, the item list on the right. Opening an item shows the article **paginated, not scrolled** — tap the right two-thirds (or swipe, or arrow / page / space keys) to turn the page, the left third to go back; past the last page it moves to the next article. It prefers the starred archive's full offline copy over a truncated feed summary.

In the article header, **Archive** files a saved item as done (it keeps its star but leaves the inbox) and **Delete** simply un-saves it; both advance to the next article. `A−` / `A+` adjust text size (remembered on the device); `✕` returns to the list and `↗` opens the original page. Because saved items are usually already read, **Archive — not read/unread — is the "done" axis** in Read Mode. There's also a **Feeds** scope (`/read?scope=feeds`) for reading your ordinary unread feeds the same way. A **Supernote** tablet is auto-detected and taken straight to it; the exit link drops back into the full app on that device.

### Retention & cleanup

- **Per-folder retention** — Folder Properties → *Delete after read*: nightly maintenance deletes read posts N days after you actually read them (deals expire, watched videos pile up). Starred/saved posts and manually tagged posts are never deleted
- **Purge old posts** (Settings → Feeds → Utilities) — pick folders and a cutoff date, preview the exact count, purge; read posts only unless "also delete unread" is checked. Same protections as retention
- **Tombstones & tomb sweeping** — every deletion is tombstoned so a refresh can't resurrect copies the publisher still serves; re-ingested tombstoned entries are re-purged immediately per feed. The Administration "Tomb sweeping" setting (default 90 days) drops tombstones only once they are aged **and** their entry has left the feed's last-known window — a quiet YouTube channel keeps serving the same 15 videos for years, so age alone is never trusted
- **Folder Properties** shows the live article count plus how many posts were deleted recently (tombstoned)
- **Per-user Vacuum** (Administration → Users) — reclaims DB space after big purges; runs in the background and checkpoints the WAL so the reported size actually shrinks

### Integrations

- **Submit to Reddit** — connect a Reddit account (per-user OAuth); a **Reddit** button in each article's share menu posts a link to any subreddit. Connected accounts also fetch Reddit feeds via the authenticated API (60 req/min), which helps subreddits that 429 anonymous RSS polling. On Star can auto-submit to a configured subreddit
- **Save to Pinterest** — connect a Pinterest account and a **Pin** button saves each article's lead image (linked to the source) to a board you pick
- **Add to Quire** — connect a [Quire](https://quire.io) account and pick a destination project; an **Add to Quire** button creates a task per article (right-click to pick a different project). Rate limits are tracked with a usage meter; automation runs are capped and back off on 429
- All three support per-user credentials with an optional admin-set shared-instance fallback

### Data portability
- **Takeout / Export & Import** — ZIP archive containing feeds (OPML), rules, contacts, tags, starred entries, read history, and settings; imports non-destructively
- **Backup script** — online-safe SQLite `VACUUM INTO` snapshots via `scripts/backup_databases.py`
- **Platform migrators** (Import/Export subtabs): **Inoreader** (file upload — ExportTool JSON / native ZIP / JSON Feed — or OAuth API drip with tags, starred, optional delete-from-source, 250 calls/day rate-limited), **Miniflux** (REST API: subscriptions + folders + starred + tags), **FreshRSS** (Google Reader API), and **tt-rss** (JSON-RPC API). Every migrator canonicalizes incoming feed URLs (old.reddit → www.reddit, `?alt=rss`, trailing slashes, YouTube channel forms) so variant URLs merge into existing subscriptions instead of duplicating
