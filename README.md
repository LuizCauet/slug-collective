# Slug Collective

### A music-first community app for UC Santa Cruz students.

Discover people through the artists you actually listen to, find collaborators across creative disciplines, start a conversation with something in common, and form music production groups at club events.

[Live application](https://beta.slugcollective.workers.dev/) · [Architecture](#architecture) · [Local development](#local-development) · [Technical documentation](#technical-documentation)

![People discovery showing shared niche artists and album artwork](docs/screenshots/people.png)

> The live beta requires Discord sign-in and either a club invite or an open event link for first-time registration. Screenshots use fictional members in an isolated local database; they do not expose real member profiles or conversations.

## How a retried send becomes one message

A client can retry a chat request before the first response arrives. The API records the client’s request ID in D1/SQLite and enforces uniqueness in the database. An integration test issues four concurrent requests with the same ID and checks that the conversation contains one message. [CI run with 123 passing tests](https://github.com/LuizCauet/slug-collective/actions/runs/41967058543/job/127046389319)

At event check-in, hosts can review and adjust suggested groups before publishing them. I tested grouping on simulated rosters of 50, 100 and 200 attendees. [Grouping design and validation](docs/EVENT_GROUPS.md)

## Why I built it

As president of the Slug Collective, I wanted to make it easier for people in our creative community to meet. A shared niche artist can be a much better conversation starter than a generic interest tag. Finding someone to make music, shoot a show, or design a cover with should feel equally approachable.

The result is a focused product with two discovery modes: **People** for shared listening and **Create** for creative collaboration. It is built around the club's identity, with a mobile-first interface and a short path from joining to starting a conversation. **Events** brings those connections into the room: members scan a QR code, join with their saved taste, and get a host-reviewed production group.

## Product experience

| Flow | What members can do |
| --- | --- |
| **Join** | Sign in with Discord and a club or open event invite, choose at least three distinct artists, then optionally add genres during first-time setup. |
| **People** | Browse profiles ranked by shared artists, search by name or music, and see concrete reasons for a connection. |
| **Create** | Discover musicians, producers, photographers, designers, and other creatives; filter by role and explore collaboration interests. Participation is opt-in. |
| **Events** | Join through an event QR code; admins form music production groups from shared taste, review drafts, and publish results. Members see their own group first and can browse all groups. |
| **Inbox** | Start a conversation from an artist or creative project, with that context carried into a persistent private thread. |
| **Profile** | Switch between About, Music, Create and Services to edit preferences and manage imports or account settings. Genres are optional; custom entry opens only when needed. |

| First-time artist setup | Creative collaboration |
| --- | --- |
| ![Onboarding requiring three artists before continuing](docs/screenshots/onboarding.png) | ![Create board with creative roles and complementary skills](docs/screenshots/create.png) |

## Event groups

![Attendee results with fictional local members, showing their own production group first](docs/screenshots/groups.png)

Admins share a QR code, choose the preferred group size, and review taste-based assignments before publishing. There is no fixed 50-attendee cap. The grouping algorithm is a bounded heuristic; it does not claim a globally optimal partition. [Read the event design and validation](docs/EVENT_GROUPS.md).

## Engineering highlights

- **Explainable recommendations.** Shared artists are weighted by how uncommon they are within the community. Shared genres add a smaller contribution per overlap, and Create adds complementary creative roles. Cards show shared artist and genre counts instead of a match percentage.
- **Reviewed event grouping.** Admins configure group size, sort attendees by shared artists with genre fallback, adjust a private draft, and publish assignments. Late arrivals wait for manual placement; published groups stay stable. Members see their own group first and can choose to view all groups.
- **Privacy-conscious Spotify imports.** ZIP and JSON exports are parsed in a browser Web Worker. Members review the extracted artists before saving; raw archives and unrelated account fields stay on the device. The server accepts validated artist aggregates.
- **Resilient artist discovery.** MusicBrainz search falls back to Apple's artist catalog. Debouncing, cancellation, stale-response protection, bounded requests, and separate provider budgets keep search usable. Custom names remain available.
- **Layered caching.** Shared D1 results last seven days, including reuse of exact artist names found in earlier results. A bounded browser catalog remembers up to 500 public artist records for 30 days and supplies immediate partial-name suggestions across visits.
- **Persistent, authorized messaging.** Every conversation request checks participation. A database uniqueness constraint makes retried sends idempotent. Member blocking, reporting, account deletion, and administrator-created invites are implemented.
- **A small frontend with explicit state.** Vanilla JavaScript, semantic HTML, and responsive CSS keep the interface framework-light. Music parsing runs off the main thread; matching logic is separate from rendering and integration code.

## Recommendation approach

The current recommender is a deterministic baseline, **not a trained ML model**. For a shared artist, its contribution is:

```text
shared artist contribution = 3 × (1 + ln((candidate count + 1) / (artist listener count + 1)))
shared genre contribution = 1
People score = sum(shared artist contributions) + number of shared genres
Create score = People score + 5 × number of complementary creative roles
```

People ranking sums those contributions and orders higher scores first. Shared taste includes members with a shared artist or genre. Create also rewards predefined complementary role pairs, such as production and vocals. Equal scores use member ID ordering to keep the result predictable.

Members can select genres from suggestions or add custom names, with no fixed genre-count limit. Each genre name can contain at most 40 characters; the existing request-body size safeguard still applies when saving. Artist and genre names are normalized for Unicode, case and whitespace, and duplicates count once. Genre synonyms are not merged: “Hip-hop” and “Hip hop” remain different labels. See [matching details](docs/MATCHING.md) for the exact rules.

This favors meaningful niche overlap without hiding the reasoning. Recommendation feedback is stored for future evaluation. A next step is to compare this baseline against learned artist representations using opt-in relevance feedback and a defined evaluation protocol, rather than assume a more complex model is better.

## Architecture

```mermaid
flowchart LR
    UI[Browser · HTML / CSS / JavaScript] --> API[Cloudflare Worker · authenticated API]
    UI --> Parser[Web Worker · Spotify export parsing]
    Parser --> Review[Local artist preview]
    Review --> API
    API --> DB[(Cloudflare D1)]
    API --> Discord[Discord OAuth · identity]
    API --> Catalog[MusicBrainz / Apple · artist search]
    API --> LB[ListenBrainz · optional import]
```

| Layer | Implementation |
| --- | --- |
| Interface | Vanilla JavaScript, responsive CSS, bundled club artwork and cover assets |
| Runtime | Cloudflare Workers; esbuild bundles the server and static assets |
| Persistence | Cloudflare D1 / SQLite; Drizzle schema and versioned SQL migrations |
| Identity | Discord OAuth with application invites for initial registration |
| Music | Manual artist selection, Spotify export import, optional ListenBrainz import |
| Development | Node.js 22+, Miniflare, Wrangler, npm |
| Verification | Node's test runner, isolated D1 integration tests, UI state tests, and GitHub Actions |

```text
web/          Interface, matching, music import worker, and bundled assets
server/       Authentication, member APIs, messaging, and catalog integrations
db/           Drizzle schema
drizzle/      Versioned database migrations
scripts/      Build, local development, tests, and deployment helpers
tests/        Authentication, authorization, imports, caching, matching, and UI state
docs/         Integration guides, security notes, and screenshots
```

## Security and data boundaries

Discord proves control of an identity; a separate application invite gates initial registration. OAuth state is single-use. Session and invite bearer values are hashed in storage, and sessions use HTTP-only, SameSite cookies with Secure enabled over HTTPS. Authenticated writes require both a matching origin and a CSRF token.

Database queries are parameterized, submitted fields are validated, and upstream requests have size and timeout limits. Artist search forwards the typed query, not member profiles or messages. ListenBrainz tokens verify ownership once and are discarded.

Private conversations are protected by server-side participant checks; they are **not end-to-end encrypted**. The [security notes](docs/SECURITY.md) document the trust boundaries and operational considerations.

## Local development

**Prerequisites:** Node.js 22 or newer, npm, and a Discord developer application for real sign-in.

```bash
git clone https://github.com/LuizCauet/slug-collective.git
cd slug-collective
npm ci
```

Copy `.env.example` to `.dev.vars`, fill in the required values, and register the local callback using the [Discord setup guide](docs/DISCORD_SETUP.md). Keep `.dev.vars` out of version control.

```bash
npm run dev
```

Open **http://127.0.0.1:5174**. Local development uses an isolated D1 database; it does not copy production members or conversations. First-time registration requires an application invite, followed by artist setup. There is no production authentication bypass.

| Command | Purpose |
| --- | --- |
| `npm run check` | Check server and browser JavaScript syntax |
| `npm test` | Run the automated regression suite |
| `npm run build` | Bundle the Worker and static assets |
| `npm run deploy` | Apply remote D1 migrations and deploy through Wrangler |

Deployment requires authorization to the intended Cloudflare account. Follow the [Cloudflare guide](docs/CLOUDFLARE.md) before running remote commands.

## Validation and current scope

The automated suite covers OAuth state and invites, CSRF and access control, conversation isolation and retry behavior, onboarding, provider failures, shared caches, malformed Spotify archives, recommendation ordering, and UI state transitions. Integration tests run the application against isolated D1 databases with the actual migrations; external identity and music services are mocked for repeatable tests.

Browser checks additionally cover the onboarding-to-discovery flow and persistence after refresh. Automated UI state tests are not a full browser end-to-end suite.

The application is a deployed club beta. Current tradeoffs are explicit:

- Recommendations use rules and community frequency, with no trained model or claimed recommendation-quality metrics yet.
- Listening imports are user-initiated; Spotify uses exported files rather than direct OAuth or continuous synchronization.
- Inbox updates use polling and show the newest 200 messages; older-history pagination and push notifications are future work.
- Artist identity is primarily name-based; canonical IDs across import sources and same-name disambiguation need further work.
- Broad rollout still needs operational work around moderation, retention, and backup/restore procedures.

## Technical documentation

[Event groups](docs/EVENT_GROUPS.md) · [Onboarding](docs/ONBOARDING.md) · [Artist search and caching](docs/ARTIST_SEARCH.md) · [Spotify imports](docs/SPOTIFY_IMPORT.md) · [ListenBrainz](docs/MUSIC.md) · [Discord setup](docs/DISCORD_SETUP.md) · [Deployment](docs/CLOUDFLARE.md) · [Security](docs/SECURITY.md)

---

Built for the Slug Collective by [LuizCauet](https://github.com/LuizCauet). A student-led project, independent of official UC Santa Cruz services. Club branding and third-party music artwork belong to their respective owners; bundled cover sources are recorded in `web/music-art.js`.
