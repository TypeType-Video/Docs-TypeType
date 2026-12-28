# Signals, the recommender

[TypeType Signals](https://github.com/TypeType-Video/TypeType-Signals) is the optional
service that holds the home page algorithms. This page explains how it fits with
Server and how an algorithm is written. For what users see, read
[Choosing your algorithm](/guide/algorithm); to run it, read
[Recommender](/self-hosting/recommender).

## Who does what {#roles}

| | TypeType-Server | Signals |
| --- | --- | --- |
| Accounts, sessions, user data | Owns them | Has none: a request never names a user |
| Talking to YouTube | Fetches every video, through its extraction and cache | Never does |
| Blocking, family filters | Applies them to whatever comes back | Cannot bypass them |
| Choosing and ordering videos | Falls back to its built-in home page | Owns the algorithms |
| What is kept | Choices, corrections, opinions, built pages | Public title vectors and a public video catalogue; temporary keyed history snapshots |

Server is the only caller of the service. If the service is absent, slow or failing,
Server serves its built-in home page, so a home page never breaks.

## One home page, step by step {#flow}

```text
browser ── GET /recommendations/home ─▶ Server
Server  ── POST /v1/history (once, when the history changed) ─▶ Signals
Server  ── POST /v1/plan (snapshot) ─▶ Signals
Server  ◀─ the sources to fetch ───── Signals
Server:    fetches those sources, filters the candidates
Server  ── POST /v1/rank (plan id, candidates) ─▶ Signals
Server  ◀─ rows, reasons, trace ───── Signals
Server:    filters the rows again, keeps the page, serves it in slices
browser ◀─ rows ───────────────────── Server
```

1. **Snapshot.** Server describes the person without naming them: the algorithm they
   chose and its settings, the hour and language, their subscriptions, and only the
   data categories the algorithm lists and the person allows. A long history is sent
   once under a key and named by that key afterwards.
2. **Plan.** The algorithm answers with the sources it wants: the subscription feed,
   the videos next to a given video, a channel's videos, a search, trending, or exact
   videos to resume. Each source carries the reason it was asked for.
3. **Fetch.** Server fetches the sources, through its shared cache, and counts every
   video it has to open at the provider against the instance's limit.
4. **Rank.** The algorithm scores the candidates and arranges them in rows. Rows name
   videos by URL only: the service cannot put a video on screen that Server did not
   fetch and filter.
5. **Second filter.** Server applies blocking and family filters to the rows again. A
   bug in an algorithm cannot show a blocked video.

A page that is not ready within Server's deadline is replaced by the built-in home
page for that visit, and keeps being built for the next one.

## The next Shorts, step by step {#shorts}

Shorts take one round trip, because someone is scrolling: Server waits 150 ms at most.

```text
app     ── POST /recommendations/shorts/next (what was just played) ─▶ Server
Server:    keeps the viewings, gathers Shorts it already has
Server  ── POST /v1/shorts/next (viewings, candidates) ─▶ Signals
Server  ◀─ Shorts in order, reasons, what to fetch ────── Signals
Server:    filters them again, completes the page if some are missing
app     ◀─ Shorts ─────────────────────────────────────── Server
Server:    fetches what Signals asked for, for the next request
```

1. **One request holds everything.** The last 300 Shorts played, at most, and up to 300
   Shorts Server already has at hand. Signals remembers nothing between two requests: what
   it learned of the person is in `memory`, which Server keeps and sends back as it was. So
   restarting it in the middle of a visit changes nothing. `key` is the number Server gives
   a Short.
2. **Signals chooses and orders.** Shorts are named by URL, among those it was given. A
   Short it was not given is ignored.
3. **Signals says what to fetch.** The subjects and channels it asks for serve the
   *next* request, through shelves shared by everyone and under the same limit of
   requests to the provider. For a channel, Server also asks YouTube what it plays after its
   newest Short. Nobody waits for the provider while scrolling.
4. **Server has the last word.** What was seen, blocked, hidden or not allowed is removed
   after Signals, and Server's own choice fills what is missing.
5. **Some Shorts are looked at.** A title often says little, so Signals names a few Shorts
   in `pictures`, and Server sends it three small frames of each, once for everyone. Signals
   keeps numbers about what they look like, never the frames. `RECOMMENDER_PICTURES=0` turns
   this off.

A request looks like this:

```json
{
  "now": 1798365600000,
  "seed": 42,
  "limit": 6,
  "watches": [
    { "key": 101, "title": "Hand cut dovetail", "channel_url": "https://www.youtube.com/channel/UCa",
      "subject": "woodworking", "duration_s": 32, "watched_s": 41, "at": 1798365540000 },
    { "key": 102, "title": "Easy bread", "channel_url": "https://www.youtube.com/channel/UCb",
      "subject": "bread", "duration_s": 25, "watched_s": 1.2, "refused": true, "at": 1798365572000 }
  ],
  "finished": [],
  "recent": [],
  "candidates": [
    { "key": 103, "url": "https://www.youtube.com/shorts/aaaaaaaaaaa", "title": "A Japanese joint",
      "channel_url": "https://www.youtube.com/channel/UCc", "subject": "woodworking",
      "gain": 0.8, "views": 120000, "uploaded": 1798000000000 }
  ],
  "interests": ["joinery"],
  "hidden": [],
  "channels": ["https://www.youtube.com/channel/UCd"],
  "memory": ""
}
```

And its answer. `kind` is `taste`, `subject`, `channel`, `followed` or `discovery`:

```json
{
  "videos": [
    { "url": "https://www.youtube.com/shorts/aaaaaaaaaaa",
      "reason": { "kind": "subject", "about": "woodworking" } }
  ],
  "subjects": ["woodworking", "joinery", "dovetail", "hand"],
  "channels": ["https://www.youtube.com/channel/UCa", "https://www.youtube.com/channel/UCd"],
  "pictures": ["https://www.youtube.com/shorts/aaaaaaaaaaa"]
}
```

Every twenty viewings or so, the answer also holds a new `memory`, to keep in place of the
old one.

When Signals is absent, turned off, late or wrong, Server chooses the page itself. After
three failures in a row it leaves Signals alone for a minute, then tries it with a single
request. A version of Signals without this route is left alone for ten minutes. Server
keeps its own idea of the person's taste up to date meanwhile, so its choice is good from
the first page.

The viewings and that memory are kept only for people who use Signals and let it read
their Shorts. They go when the person clears what Shorts learned or turns Signals off.

## A home page without music {#music}

A person can keep music off their home page, in their account settings. Server decides
what is music; Signals leaves it out of the page and fills the room with the rest.

1. **Server tells what is music.** A title written the way music is (an official video,
   lyrics, a mix, a live performance) is music. Otherwise the category YouTube gave when
   someone on the instance opened the video decides, then what YouTube said of the other
   videos of its channel, then the artist badge of the channel. Reactions, lessons and
   documentaries about music are not music.
2. **The snapshot carries the choice.** `overrides.hide_music` is `true`, and each
   watched video of the history has `music: true` when it is music. The Signals
   algorithm then starts from the person's other interests: no videos next to a watched
   song, no search on a subject made of music, no catalogue of a channel watched for its
   music.
3. **Candidates are marked.** Each candidate that is music has `music: true`. The
   algorithm leaves them out before it fills the rows, with `music` as the reason in the
   trace, so the page is as long as without the setting.
4. **Resuming is untouched.** The rows that continue or replay what the person watched
   keep their music.
5. **Server has the last word.** It removes from the answer any music left outside those
   two rows: a version of Signals that does not know the setting cannot show it.

Hiding is not blocking: music still plays, and stays in search, the subscription feed,
the history, playlists and the videos next to the one being watched. Without Signals,
the built-in home page leaves the same videos out.

The choice in a snapshot, a watched video in a history, and a candidate:

```json
{ "overrides": { "hide_music": true } }
```

```json
{ "id": "history:42", "video_url": "https://www.youtube.com/watch?v=aaaaaaaaaaa",
  "channel_url": "https://www.youtube.com/channel/UCa",
  "title": "A band - A song (Official Video)", "watched_at": 1798365540000, "music": true }
```

```json
{ "url": "https://www.youtube.com/watch?v=bbbbbbbbbbb",
  "title": "A band - Another song (Lyrics)", "music": true }
```

The three fields are optional: an older Server sends none of them, and Signals then
changes nothing.

## Routes of the service {#routes}

Every route but `/health` requires the `X-Internal-Token` header, the secret shared
with Server.

| Route | Purpose |
| --- | --- |
| `GET /health` | Liveness and version |
| `GET /version` | Version, revision and build time, as every TypeType service gives them |
| `GET /v1/algorithms` | The algorithms, their texts, the data each reads and every setting with its bounds and default. The interface is built from this answer: a new algorithm needs no frontend change. |
| `POST /v1/history` | A history and likes under a key chosen by Server, in one call or in parts |
| `POST /v1/catalogue` | What the videos opened on the instance say about themselves (title, channel, category, keywords, start of the description), in batches, with no link to who opened them |
| `POST /v1/plan` | Snapshot in, sources to fetch out |
| `POST /v1/rank` | Candidates in, rows with reasons out, and the trace when asked |
| `POST /v1/shorts/next` | The last Shorts played and the candidates in, the next Shorts with reasons and what to fetch out |
| `POST /v1/shorts/pictures` | Three small frames of the Shorts it named in, nothing out |
| `POST /v1/profile` | What the algorithm concludes from a snapshot: interests, channels, recent watches |
| `POST /v1/topics` | For a list of titles, the interest each belongs to |

A plan or a history the service no longer holds is answered `409`; Server then sends
it again. The exact shapes are the models in
[`recommender/contract.py`](https://github.com/TypeType-Video/TypeType-Signals/blob/dev/recommender/contract.py)
and the `contract_*.py` files beside it.

## Rules every algorithm follows {#principles}

1. **It says what it reads.** An algorithm lists the data categories it uses, and
   the engine removes the others from the snapshot before calling it. "Never reads
   your history" is true by construction.
2. **Every setting is exposed.** Each weight, threshold, cap and decay time is
   declared with its type, bounds and default, and shown to the user.
3. **Every row has a reason.** A row carries the kind of reason and the item or
   conclusion behind it; every video carries what brought it.
4. **Conclusions are shown.** What was deduced (interests, channels, recent watches)
   comes out of the same code that ranks, with where each conclusion comes from.
5. **The user's decisions win.** Hidden and pinned interests, ignored channels and
   excluded items are honoured by every algorithm.
6. **Randomness is declared.** An algorithm that draws says so and takes a seed: the
   same seed and the same data give the same page.
7. **One code path.** The profile and the trace a user sees come from the run that
   built their page. There is no separate explanation.

## Write an algorithm {#write}

An algorithm is one file in `recommender/algorithms/`. It declares its name and texts,
the data it reads, its settings, and implements two steps: plan the sources, then rank
the candidates into rows. Register it in `recommender/registry.py`.

Start from
[`subscriptions.py`](https://github.com/TypeType-Video/TypeType-Signals/blob/dev/recommender/algorithms/subscriptions.py),
the smallest one, and read
[`CONTRIBUTING.md`](https://github.com/TypeType-Video/TypeType-Signals/blob/dev/CONTRIBUTING.md)
first: it says how the code is written and how to prove that a change did not alter a
single page.

```sh
docker compose up -d --build
uv run pytest
```

The first command starts the service on port `8190` with its own database and cache.
The tests use a word-hashing stand-in for the language model, so they need no
download.

## How Signals reads a history {#signals}

The Signals family (Signals, channels, videos, mix) shares one reading of the history:

- **Channels.** A channel counts by the different videos watched from it, fading by
  half every 30 days. Minutes watched do not count.
- **Interests.** Titles of videos watched through are compared by meaning with a
  multilingual sentence model, and grouped when they are close enough on average.
  A group is named after the words its titles share. Titles that say nothing about a
  subject are left out.
- **Recent watches.** A video just watched steers the page at once; its effect halves
  over time and stops after a few hours.

Shorts are tracked apart and do not steer regular-video recommendations by default. In
the Signals family, **Let Shorts shape the home page** is off by default; turning it on
lets Shorts also influence the regular videos in the feed.

The model runs locally in the service, on CPU. It is downloaded once on first start
and nothing is sent to a third party afterwards.

## Versions {#versions}

Signals follows [semantic versioning](https://semver.org). A patch changes no page, a
minor version may change what pages show or add settings, a major version changes the
contract with Server. While the number starts with 0, anything may still change. The
version running on an instance is shown on its About page.

The service is licensed under the GNU Affero General Public License, version 3.

## Source references

- [Signals repository](https://github.com/TypeType-Video/TypeType-Signals)
- [Contract models](https://github.com/TypeType-Video/TypeType-Signals/blob/dev/recommender/contract.py)
- [Server's recommender integration](https://github.com/TypeType-Video/TypeType-Server/blob/dev/internal/recommender/client.go)
