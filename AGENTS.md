# HenTie design decisions

Why the codebase is shaped this way. **Only decisions, constraints and invariants live here** — what the
code does is in the code. Read the relevant section before changing the data model, search, matching,
downloading, image handling, security, packaging, or anything that writes (see "Writes and SQLite's lock").

## What it is
A **single-user, local** web app (MPA) for browsing and managing comics: `Series` → ordered `Chapter`s,
each with page images on disk. Chapters come from pasted links, from subscriptions that follow a site's search,
or by hand; series are curated by the user and also created by auto-matching. Ships as one executable jar (plus a Windows `.exe`), reachable on
the LAN.

Stack: Spring Boot 4.1, Java 21, Thymeleaf, Spring Data JPA/Hibernate, SQLite (xerial + Hibernate
community `SQLiteDialect`), Flyway, Spring Security, MapStruct, Lombok, Apache Commons, Caffeine.
**No npm** — JS is handwritten in `static/js`, CSS in `static/css/app.css`.
Use Lombok for constructors and simple getters/setters.

## Writing comments, javadoc and this file
- **Describe the code as it is, never its history.** No "used to", "previously", "now does", "the old X".
  A rejected alternative may be named in the conditional ("a per-page name would let one call delete
  another's output").
- **Javadoc answers "why?", not "what?"**: design decisions, constraints, invariants, trade-offs, and what
  breaks if they are ignored. No implementation details. No javadoc is better than one that repeats the
  name or body. Keep `@throws` — it is the contract.
- **Javadoc stays in its own scope**: class X does not explain the design of class Y.
- **Comments say why** (or why not the obvious alternative). "What" or "how" only where the code is
  genuinely hard to follow.
- Short, plain English (B2/C1 level). Say each thing once, where it belongs.

## User instructions (the Guide page)
- **Instructions for the user live on the Guide page** (`/guide`, `templates/guide.html`, linked in the
  navbar), never in Markdown files. `README.md` keeps only what is needed before the app runs (getting and
  starting it) and building it. A message or hint that needs explaining points there (`see Guide → ComfyUI`,
  a link to `/guide#<section>`); a new feature that needs instructions gets a section there.
- **Configurable values on it come from the configuration in effect** (`GuideController`), so it never names
  a default an install has overridden.

## The premise everything follows from
- **Read and search dominate.** The user browses and searches far more than they write, so read latency
  wins every trade-off against write cost.
- **Design for ~5 million `Chapter` rows.** No unbounded scans, no whole tables in memory, no
  O(all chapters) work on a request path. Benchmark at that scale.
- Recurring consequences: values that search filters on are **materialized** on the owner row; every list
  is **paginated**; expensive work runs in **committed slices** so SQLite's single writer is never held
  for long.

## Run / build / test
```
./mvnw spring-boot:run                 # runs against ./db (real data); opens the browser
./mvnw test                            # unit + integration tests (PerformanceIT: -Dperf.enabled=true;
                                       # ComfyUiLiveIT against a real ComfyUI: -Dcomfyui.live=true;
                                       # MatchingAccuracyIT against a hand-matched library:
                                       # -Dmatching.truth=<db file> [-Dmatching.compare=<db file>])
./mvnw test -Dtest='!*IT'              # unit tests only
./mvnw test -Dtest='*IT'               # integration tests only
./mvnw test -Pe2e                      # end-to-end tests (*E2E) against the real sites, and nothing else
./mvnw clean package                   # runs all tests; -DskipTests to skip
                                       # -> target/HenTie.jar and, on Windows, target/HenTie.exe
./mvnw package -PpackageForRelease     # + target/HenTie-<version>-all-platforms.zip and, on Windows,
                                       #   target/HenTie-<version>-windows.zip
```
Releases come from the **Release** workflow (`.github/workflows/release.yml`; Actions → Release → Run workflow).
It builds and tests on Windows, and only then sets the version in `pom.xml` (its only place), commits "Release
<version>", tags it and publishes both zips, with the commits since the previous release as notes. Tags are plain
versions (`1.2`, no `v`): the update check compares them with the running version. The E2E tests are never part of
a release: the **E2E tests** workflow (`.github/workflows/e2e.yml`) runs them weekly and on demand.
DB is `./db/mydbNew.db` (WAL). Neither the file nor `./db` must exist: `config/DatabaseDirectory` creates
the folder (xerial fails with `SQLITE_CANTOPEN` on a missing parent) and Flyway builds the schema. Images
live under `app.data-dir`, served at `/data/**`. `mock_server/` stands in for a real source — paste
`mock:<id>`.

## Configuration (`app.*`, `config/AppProperties`)
- **`AppProperties` field initializers are the only place an `app.*` default is written** — not
  `application.properties`, not `@Value("${…:default}")`, not a constant. The test profile's
  `application.properties` **replaces** the main one, so a default kept only in the main file would be
  0/false/null in every test. An install overrides a value by setting it.
- Exceptions: `app.download.mock-dir` belongs to `MockDataDownloader`, and `app.download.nhentai.*`,
  `app.download.ehentai.*` and `app.download.chaika.*` to their sources' `*Properties` (a source owns its
  config), and the built-in compression modes live in `image-compression-modes.properties` (see "Image
  compression").

## Package layout (`io.github.mocchikon.hentie`)
`entity/` JPA entities, ORDINAL enums, `entity/link/` read-only search projections · `repository/` +
`repository/spec/` search predicates · `service/` business logic, with `match/` (chapter→series matching),
`download/` (download pipeline), `subscription/` (saved searches that queue downloads), `export/` (CBZ export), `compress/` (downscaling +
re-encoding, and the image compression rules that pick a download's mode), `comfy/` (ComfyUI in the image viewer), `scratch/` (temporary image files) · `scrapper/` data
sources (a real one in its own package, `scrapper/nhentai/`, `ehentai/`, `hitomi/`, `chaika/`;
`scrapper/gallerydl/` runs gallery-dl for the sources that use it; `SearchSource` is what a subscription walks)
· `dto/` view models, forms, search
criteria · `mapper/` MapStruct · `web/` controllers · `security/` · `config/` · `resources/db/migration/`
Flyway history.

## Invariants — breaking these corrupts data
- **ORDINAL enums are never reordered and never switched to `STRING`**: `Chapter.status` (`Status`),
  `Series.scoreSource` (`ScoreSource`), `Chapter.downloadStatus` (`DownloadStatus`),
  `ImageCompressionMode.encoder` (`ImageEncoder`). Existing rows hold the integer. `NONE` is first in
  `DownloadStatus` so the column's `DEFAULT 0` means "not from a download". **A new `Status` goes last and
  needs a migration**: `chapter.status` and `series.status` are `CHECK`ed (`between 0 and <last>`), which
  `ddl-auto=validate` does not see (`SchemaMigrationIT` does). SQLite cannot alter a CHECK: rebuilding `chapter`
  copies every row and needs `foreign_keys=OFF`, impossible inside Flyway's transaction. V8 moved status 2
  (favourite) into its own column and gave 2 to `UPDATED`.
- **`status` is `NOT NULL`** on `Chapter` and `Series` (field default `NEW`; services coalesce null).
- **`download_queue.priority` values are never renumbered**: 0 = the user asked for it, 1 = a subscription queued
  it; lower runs first (see "Chapter downloading").
- **`Group` maps to table `group_artists`** — `GROUP` is a SQL keyword.
- **Flyway owns the schema; Hibernate never generates DDL** (`ddl-auto=none`). `V1__initial_schema.sql`
  builds everything from an empty file (tables, indexes, FTS5 tables, triggers). There is **no
  `baseline-on-migrate`**, so a non-empty foreign database makes `migrate()` fail loudly. During
  development a change goes in a new `V<n>__*.sql`. **A migration that has shipped is never edited**: its checksum is in every installed database's
  `flyway_schema_history`, so changing it fails validation on the next start. Add the next `V<n>__*.sql` instead.
  `SchemaMigrationIT` boots with `ddl-auto=validate` and checks the FTS tables, triggers, foreign keys and
  indexes that Hibernate cannot validate.
- **Every join table has `ON DELETE CASCADE` foreign keys to both its owner and its metadata row**
  (hand-written in the migrations: the dialect emits none, and SQLite cannot add one later without rebuilding the
  table). That includes an image compression rule's conditions (`image_compression_rule_<kind>`, V7). So no delete path (Hibernate, a batch delete, native SQL) can leave a link naming a missing row,
  which the native search relies on. Hibernate still deletes an owner's links itself; the cascade then
  finds nothing, one index seek per join table. **Each FK column must lead an index**, or every parent
  delete scans the join table. **`chapter.series_id` has none on purpose**: unlinking must go through
  `SeriesService` (recompute, `deleteIfEmpty`), which a `SET NULL` would skip. A new join table needs the
  same keys and indexes (`SchemaMigrationIT` checks both). Links are inserted after the rows they name.

## Data model
- **`Series` is a free-form bucket of chapters**, curated by the user or created by matching.
  `titleFull` is the only required field and is **not unique** on either entity — the scraper produces
  duplicates.
- **A series may hold one language or many.** `Series.language` is only an optional override. Never force
  one series per language.
- **Optional overrides, else derived from the chapters** (`nativeTitle`, `language`, `score`, metadata).
  `title` (`title_pretty`) is `NOT NULL` and falls back to `titleFull`, not to the chapters. `createdDate`
  is set on creation only; series search filters on it. Series metadata are unidirectional `@ManyToMany`
  via `series_*` join tables, so the shared Tag/Artist/… rows stay untouched.
- **Everything search reads is materialized on the owner row** — the core performance decision and the
  reason `SeriesService.recomputeDerived` exists:
  - `Series.score` is the **effective** score (`score_source` says override or rounded chapter average),
    so the filter is one indexed `score >= minScore` that agrees with the displayed value.
  - `series_effective_{tags,artists,characters,parodies,groups,categories,languages}` hold override-else-derived
    values, so series facet search is the same cheap semi-join as chapter search, with no join to chapters.
  - `page_num` / `disk_size` (`NOT NULL DEFAULT 0`, indexed) count page images; on a series they are the
    sum over its chapters.
  - `recomputeDerived` runs on **every** path that changes chapter scores, metadata, language, images or
    series membership. **Anything new that changes these must go through `SeriesService` /
    `ChapterService`**, or the effective sets go stale. Display still derives on the fly (it needs
    per-value chip counts), so keep both paths.
- **Image stats are only correct if they are resynced.** The scraper writes images straight into
  `<data-dir>/<id>/`. A stale `0` breaks search silently (every row
  ties, so a `page_num` sort looks ignored). Everything goes through `ChapterService.syncImageStats`:
  upload/delete, "Rescan images", Manage → Library maintenance resync, and **opening the chapter detail
  page**. Anything new that puts images on disk must call it too.
  - **Repairs read the disk uncached** (`ImageDirectory.stats` / `pageNumbers`). The listing cache only
    knows the app's own writes, so a repair through it would recompute the old numbers. Never route a
    repair or the pipeline's "which pages are missing" through `filenames`.
  - **An unreadable directory is not "zero pages".** `stats` / `pageNumbersIn` return empty only for a
    *missing* directory; any other `IOException` throws. Otherwise a resync writes a false `0` and the
    pipeline re-fetches over pages the user replaced or deleted. `applyImageStats` keeps the stored
    numbers on error (one bad folder must not abort a sweep); the pipeline treats it as a transient
    failure.
  - **Display reads the stored columns, but the detail page repairs them before showing them**: the read-only
    `ChapterService.buildView`, then `ImageStatsService.healIfDrifted` with the count and listing the view read,
    and only after a repair the view again. So a badge can never disagree with what search filters on, and a
    chapter in sync costs no query beyond the view's. **The repair is skipped while the library is busy**
    (`WriteGate.ifFree`): a page view never waits for the write lock, and the next view repairs. The check is
    page count only: checking `disk_size` would need a `stat` per file per view.
  - **Not done on search grids or the series page** — up to 36 thumbnails per page would mean a DB write
    on the hottest read path. Chapters heal when opened; `recomputeDerived` carries it up.
- **Opening the image viewer touches no database row.** The model holds only page URLs, a counter and a
  Back link; `buildView` would load six metadata collections and every sibling chapter for nothing. So
  there is **no stats heal and no 404 for a bogus id** in the viewer — don't add those queries back.
  - **Moving to the next/previous chapter is a separate request, made only at a chapter's end**
    (`GET /chapter/{id}/neighbour`). The first press past the last page shows which chapter is next; the
    second opens it (the previous one at its last page, `page=last`). Two presses because the click zones
    cover the whole page: a tap meant for a still-loading last page must not leave the chapter. It shares
    `ChapterService.neighboursOf` with the detail page (same series, same language) and **heals the stats
    of the chapter it names** (skipped while busy, like the detail page's; the stored count comes from the row it
    loaded anyway), since it is the one route into the reader that skips the detail page.
- **Deleting a series or removing a chapter only unlinks** (`chapter.series = null`); no
  `orphanRemoval`/`REMOVE` cascade. The one exception is `SeriesService.deleteWithChapters` — its own
  danger-zone button with a confirmation that names the chapter count.
- **A series that loses its last chapter is deleted** (`SeriesService.deleteIfEmpty`). An empty series has
  no score, metadata, cover or pages, and since auto-linking puts every new chapter in a series, each user
  correction would otherwise leave a dead row. Called from every path that can empty a series; **anything
  new that unlinks or deletes a chapter must call it too.** No exemption for user-curated series. A series
  *created* empty survives, since it reaches none of those paths.

## Indexing
- **Each sort column has `(<sort>, id, status)`, `(status, <sort>)` and, on chapters, `(language, <sort>)`.**
  With single columns SQLite filters by one index and sorts every match in a temp B-tree (1.5–1.9 s at the
  last page of 1.5M chapters); a composite is walked in sort order and covers the filter (47 ms). Status
  after the id keeps the order `(<sort>, id)` and lets several statuses be filtered from the index (438 ms
  → 36 ms). Chapter language is a plain column, so without its composites each candidate row was read to
  check it (591 ms → 123 ms for tag + language by score). **A new `SortBy` needs all of them on both
  entities** (language ones on chapters), in `@Table(indexes = …)` and in a Flyway migration
  (`SchemaMigrationIT` checks).
- **`(status)` and `(language)` are the DATE sort's composites, not prefixes of the others.** SQLite ends every
  index with the rowid and DATE sorts by id, so they are `(status, id)` and `(language, id)`. An index that
  starts with the same column gives its rows in its second column's order, and SQLite sorts every match
  (last page of one language by date: 11 ms against 1.4 s; of one status: 5 ms against 0.6 s).
- **`idx_<owner>_status`, `ix_chapter__language`, `ix_<owner>__id` and `(language, series_id)` on
  `series_effective_languages` are streams for `CompoundSearchQuery`**: each gives owner ids in order, so it
  can be merged (see Search).
- **A series' chapters are found through `ix_chapter__series_match_key`**, which `series_id` leads; a plain
  `series_id` index would duplicate it.
- **`Chapter` and `Series` are `@DynamicUpdate`**: an UPDATE names only the changed columns, so SQLite rewrites
  only the indexes holding them (a status change on 20k chapters: 0.4 s against 1.2 s with every column
  named). Read indexes are cheap to keep this way; don't drop one to save write time.
- **Planner statistics are kept current on every start** (`config/PlannerStatistics`, a Flyway callback run
  after each migrate). SQLite never gathers them itself, and without them, or with ones gathered before the
  library grew, some searches sort every match (a 1-year date range, last page of 1.5M chapters: 10 s against
  0.1 s; the 300k chapters added since the last analysis, first page: 430 ms against 0 ms).
  - `PRAGMA optimize=0x10002` analyzes a table with an index that has no statistics, or one whose size changed
    10-fold. Empty tables get none, so a new library is analyzed on its first start with data. **Keep the
    mask**: the 0x10 bit of the default one (an analysis limit) re-analyzes without `sqlite_stat4` and deletes
    the table's stat4 rows.
  - A chapter or series count 25% away from the one the statistics were gathered at re-analyzes everything,
    once per quarter of growth or loss (~7 s at 1.5M chapters). The 10-fold rule alone would keep a library's
    first statistics for good.
  - **New statistics end with a schema change** (a view created and dropped), so a start that analyzed
    nothing writes nothing. ANALYZE writes rows, not schema, so pooled connections opened before it (Hikari
    fills the pool while Flyway runs) would plan without its results until replaced, 30 minutes later.
  - **It runs at startup, never in the background.** ANALYZE holds SQLite's only write lock for seconds (16 s
    for every table at 1.5M chapters), and every write would wait for it, a request giving up after its
    budget (see "Writes and SQLite's lock").
  - `PerformanceIT` runs the same pass (`flyway.migrate()`), so it measures the plans the app gets.
  - **Never run `ANALYZE` with a SQLite built without STAT4** (the winget `sqlite3` CLI is one): it deletes
    `sqlite_stat4`, and several searches go back to sorting every match. The app's xerial build has it.
  - `temp_store=MEMORY` is in the JDBC URL for the same searches; see `application.properties`.
- **Metadata join tables have both directions indexed.** `(meta_id, owner_id)` is covering and drives the
  search semi-join; `(owner_id, meta_id)` drives loading and rebuilding an owner's metadata. SQLite
  creates no index for a foreign key, so without it `where chapter_id = ?` scans the whole join table.
  A composite PK `(owner_id, meta_id)` would do the same but needs `List`→`Set`.

## Search (`repository/spec`, `service/SearchService`)
- **Facets are AND-ed, and so are several values of one facet.** How each included value (a metadata
  value, the title term, favourites only, series languages) is checked depends on its size. `SearchService.plan` probes
  each with a `LIMIT`ed count (well under 1 ms a tag) before the page runs; **never a full count first**,
  which would run before the page instead of beside it.
  - **Some value is small** (under `app.search.large-list-rows`, 30k, where both plans cost the same on
    1.5M chapters): the spec **starts from the smallest** as a non-correlated `IN` and checks every other
    value with a correlated `EXISTS`, one index seek per candidate. An `IN` list is built in full before the
    first row, so beside a small value a broad one would cost more than the search (66 ms → 0 ms; beside a
    term in every title: 198 ms → 3 ms).
  - **Every value is broad**: `CompoundSearchQuery` for page and count (below). So is **one metadata value
    (or the series languages) alone, sorted by date, with no owner filter**, without a probe: its own index
    gives the page at any size. Not a title term: FTS5 reads rowids backwards slowly, so a rare term is
    faster from its list (7 ms against 22 ms) and the probe decides.
  - **No included value**: the spec as it is, or natively for exclusions only (below).
  - Without a driver (`idsAfter`, `chapterCountInMatchingSeries`) every value is a non-correlated `IN`.
- **Broad searches run natively** (`CompoundSearchQuery`). The join-table `(meta_id, owner_id)` indexes,
  the title index and the status/language indexes all give owner ids in order, so an
  `INTERSECT`/`EXCEPT` of them is a merge that reads each entry once and builds nothing, and `ORDER BY 1 …
  OFFSET` over it skips index entries, not rows (tag on half the library, last page: 203 ms → 10 ms). The
  page returns ids; the rows are then read by primary key.
  - **The date order** merges a single status or chapter language in as one more stream when that leaves
    no filter. Otherwise every owner filter is applied over the merge, which then has to be built in full
    first, so a status stream would only make it bigger (tag + NEW + date range: 69 ms against 117 ms).
  - **Other sorts** walk the sort index with `+o.id IN (…)`. SQLite prices any `IN (subquery)` at ~25 rows
    and would start from the list, look up every match and sort them all (1.1 s → 0.13 s for a middle
    page); the unary plus leaves the list a filter only. A single status or language stays a filter there,
    so the `(status, …)`/`(language, …)` indexes can be walked.
  - **Exclusions only**: the count is all owners minus the excluded union (30 ms); the date-ordered page
    subtracts from the id stream when no row filter is left, else it stays Criteria (which stops after one
    page).
  - Exact only while every join-table row and title-index entry names an existing owner (links are removed
    by the foreign keys' cascade, index entries by the triggers).
  - **Kept in sync with the specs by hand.** `CompoundSearchIT` (with `large-list-rows=1`, so everything is
    broad) compares every page, order and total with the spec; a title under 3 characters (the `LIKE`
    fallback) is never sent native.
- **Excluded metadata uses one correlated `NOT EXISTS` per facet** in the specs (natively: one `EXCEPT`
  stream per value), for content and count. An exclusion
  keeps almost every row, so a non-correlated `NOT IN` would materialize every row carrying the value
  (~375 ms vs ~2 ms for a page); the correlated form is one seek into `(owner_id, meta_id)` per visited
  row, so a `LIMIT`ed page stops early. Series exclude on the **effective** tables. Included and excluded
  ids are **separate request lists** (`tagIds` / `excludedTagIds` …), so a link that knows nothing about
  exclusion (a detail-page chip) still means "include". Only the six metadata kinds support exclusion.
  - The search form toggles a token by **renaming its hidden input** (`tokenized-input.js`,
    `data-excluded-name`). That lives in its own `searchTokenField` fragment: on edit forms, "exclude"
    means nothing.
- **Never set `query.distinct(true)`.** Nothing joins in a row-multiplying way, and it forces an expensive
  `count(distinct id)`.
- **Semi-joins root on a read-only `MetadataLink` projection** (`entity/link/`), not the owner entity.
  Rooting on the entity emits a redundant re-join to `chapter` plus a PK lookup per match; the
  `@Immutable @Subselect` projections give a bare covering-index semi-join. They exist only for tables
  search reads (`chapter_*`, `series_effective_*`), generate no DDL, and their `@Subselect` table names
  must be kept in sync.
- **Title search matches `titleFull` and `nativeTitle` only** (`TitlePredicate`). The pretty `title` falls
  back to `titleFull`, so searching it would add a column without finding anything new. The same
  predicate backs the Add-to-series name box, so both agree on what exists. That box ranks a *bounded*
  fetch ordered by the length of the **shorter** title, because either title may be the one that matched.
- **Title search uses an FTS5 `trigram` index** created by Flyway; `TitleSearchIndex` only uses and
  repairs it. `LIKE '%term%'` cannot use a B-tree (~0.5–0.7 s over 1.5M rows vs ~10 ms).
  - **The index is what makes search case-insensitive**: SQLite `LIKE`/`lower()` fold ASCII only, so a
    scan cannot match `äöü` against `ÄÖÜ`.
  - **The lookup stays a semi-join in SQL** (`entity/link/TitleMatch`; FTS5 treats `<table> = ?` as
    `MATCH ?`). **Never resolve ids in Java**: that needs a cap, a `LIKE` fallback above it with different
    semantics, and hits SQLite's bind-variable limit.
  - **The `LIKE` fallback is only for terms under 3 characters**, which cannot form a trigram. It matches
    every case variant of the term, which is bounded because the term is 1–2 characters. There is **no
    "index missing" fallback** — Flyway creates it or fails.
  - **Sync is by SQL triggers**, so every write path (Hibernate, native SQL, a manual `sqlite3` session)
    keeps it current. The update triggers fire only when a title or the id changes (`UPDATE OF` + `WHEN`):
    unconditional, they would re-index an unchanged title on every status, page count or series change
    (182 ms against 8 ms per 20k updates), and every `recomputeDerived` its series' title. Manage →
    **"Rebuild title search index"** repairs what triggers cannot see.
  - Input is always **literal**: a `MATCH` phrase neutralizes FTS5 operators; the `LIKE` path escapes
    `%`/`_`.
- **The pagination count is cached, not skipped** (the UI shows total pages): content query plus an exact
  count cached by `SearchCriteria.filterKey()`. Result **content** is never cached.
- **On a cache miss the count runs in parallel with the content.** `SearchService.search` is deliberately
  **not** `@Transactional`: without a transaction the count gets its own connection. When a transaction
  *is* active (tests, nested calls) it counts sequentially, because a second connection could not see
  uncommitted rows. It keys off `isActualTransactionActive()`, not open-in-view. Don't add
  `@Transactional` without revisiting this.
- **A lone small value counts natively too** (no owner table, a distinct count of its links); beside other
  values the count follows the page's plan.
- **Series language search has two SQL shapes** without a driver (told apart by `query.getResultType()`).
  Language matches a large share of series, so the `LIMIT`ed content page uses a correlated `EXISTS` to
  stop early, while the count uses a non-correlated `IN` (as `EXISTS` it becomes an O(series) nested loop).
  **Don't merge them.** With a driver, both take the driver's shape.
- `galleryId` is chapter-only; the date filter runs on `chapter.uploadDate` / `series.createdDate`;
  `DATE` sorts by `id` as a cheap proxy. The card title is a user setting (`TitleDisplayMode`), falling
  back to `titleFull`.
- **A page of series covers is one query** — never load a series' chapters to pick its first one, never
  one query per card.

## Bulk delete & review mode (search results)
Three actions on their own row under the results heading — never next to Refine / New search, where a
destructive button is one mis-tap from a navigation one.
- **On a series search every delete also deletes the series' chapters** (`deleteWithChapters`), review mode
  included. These actions exist to get rid of galleries.
- **The confirmation names real counts, fetched when the button is pressed** (`/search/results/delete-count`),
  not rendered with every page. "All matching" uses the cached search count, so it matches the number
  above the grid. The page count endpoint (`delete-count/page`) **requires** ids, so it can never fall
  through to the whole-search count.
- **"Delete this page" posts the ids of the shown cards** and returns to the **same** page, which then
  holds the next results. A page past the end redirects to the last one, keeping the flash message.
- **"Delete all matching" walks the search in committed slices** (`BulkDeleteService`): not
  `@Transactional`, `long-running` form, no cap, no job. **A slice is measured in chapters** (50, or series
  up to 50 chapters together): each costs its rows and its folder, and a write in another tab waits for one
  slice (50 chapters: under a second at 1.5M; 200: two to four). Ids come from an **id keyset**
  (`SearchService.idsAfter`) in batches larger than a delete slice, so a row that fails to delete cannot
  loop the walk. Chapters go through `ChapterService.deleteAll`, which handles each touched series **once
  per batch** and recomputes only series that keep a chapter; the rest are `deleteIfEmpty`d.
- **Every chapter delete ends in `ChapterRemoval.finish`**: delete download queue rows, flush, then delete
  image folders **last** — a file delete cannot be rolled back, and after the flush only an I/O error at
  commit can still undo the rows. (Queue rows: see "The worker owns the staging folder".)
- **An unfiltered search gets no "Delete all matching"**, and the endpoint refuses one
  (`SearchCriteria.hasFilter`). `hasFilter` reads criteria **after `SearchCriteria.normalize()`**, which
  every search endpoint calls first and which drops values that match every row (null id, blank language,
  `minScore`/`minPages` < 1, every status at once). A blank title or a gallery id on a series search does
  not count. The specs, the count cache key and the native count use the same normalized criteria.
- **Review mode keeps no server state.** "Start review" stores the page's card links and the results URL in
  `sessionStorage` and opens the first with `?review=true`, which only renders the `reviewBar` fragment.
  The position is **read from the URL, never stored**, so it cannot drift. Actions post via `fetch` with
  `redirect: "manual"` and move on with `location.replace`, so Back returns to the results. The last item
  returns to the results URL. A **404** also moves on (the item was deleted elsewhere); any other failure
  reloads the item.
- **"Mark as reviewed" sets `REVIEWED`** and leaves the favourite mark as it is. It evicts `searchCount` only
  when something really changed. **"Favourite" is the same post with `favourite=true`**: reviewed and marked, never
  unmarked, so a second press changes nothing.
- **The score stays on the item** (`/score`, posted when picked; on a series it is the override, a blank one goes
  back to `DERIVED`), so the user can still review or favourite it. The page is then **reloaded**, not patched:
  the badges and the Mark-as-reviewed button would otherwise need the templates' logic again in JS.
- **Keys do what their button does** (`data-review-key`; `e` still goes through `confirm-delete`). Digits post
  the score with `markReviewed=true` and stay too (`0` is 10). Ignored with Ctrl/Alt/Meta, in a field, and
  while an action runs.

## Chapter matching (`service/match`)
Puts a chapter into a series automatically. **Two steps only**: the best existing series above the
threshold gets the chapter (with the chapter number its title implies), otherwise a new series is created
from it. So every chapter ends up in a series and families assemble themselves. Two entry points, same
code: `ChapterService.create` (in the service layer, so every way of adding a chapter gets it; toggled by
`matching.auto-link`) and Manage → **"Match chapters"** (`ChapterMatchingSweep`, unlinked chapters only).
Normalization, scoring and seeks are documented in `TitleKey`, `MatchScore`, `SeriesCandidateFinder`.
- **Matching uses `titleFull` on both entities** — the required, scraper-supplied title. The pretty `title`
  is user-editable, so a cosmetic rename would move a chapter to another family.
- **`nativeTitle` has a key of its own** (`chapter.native_match_key`, `TitleKey.nativeKey`), **compared only
  with other native keys**: a romanized title shares no word with a Japanese one, but a translation, a second
  romanization and the original all carry the same Japanese title. A chapter without a native title whose own
  title is in Japanese, Chinese or Korean is keyed by that title. **Native keys live on chapters only**, so a
  series is found through any of its chapters, whichever one started it. A native key under 4 characters
  (`総集編`, "compilation") agrees with nothing, so it is never sought: circle names, which would tell such
  titles apart, are bracketed and stripped, and these generic keys are the most crowded ones.
- **A title is parsed in parts**, split at a standalone dash, bar or tilde (`-`, `|`, `~`), and markers come off the
  tail of **each** part: `"Title 2 - Subtitle"` and `"Title 2 | Translation 2"` are chapter 2 and key like
  their siblings. Stripping only the whole title's tail would keep the number in the key and split the family.
  Numbers are also read from a bare `(5)` after the title, decimals (`3.5`), a number glued to Japanese text
  (`日記12`) or an ellipsis, `第N` (`第3-2話` is chapter 3, part 2), and the number before an arc's name
  (`2 Karaoke Hen`); a catalogue number (`DLO-19`), a range (`Ch. 1-24`, `第1-8話`) or a year in brackets
  (`(2019)`) numbers nothing but leaves the key. Other punctuation (`&`, `/`) splits nothing: as a part of its
  own, `"Him & Her 2"` would end in a stopword and keep its number. A chapter's number comes from its
  title, else from its native title (`TitleKey.chapterNum`).
- **Family members relate by token PREFIX, not key equality** — a prefix is a B-tree range seek, a
  substring is not. **Every** token prefix is sought as a base: the base of an `"A | B"` title is its
  shortest part, so dropping the short prefixes would make long titles start a duplicate series. A lone stopword or
  marker word (`after`, from `after❤`) is no base.
- **One score, one threshold** (`matching.threshold`, default 75). The artist veto is arithmetic, which is
  why the artist weight stays ≤ 0.4 and a threshold below ~71 starts merging unrelated series. **From 5
  artists on either side a disjoint set counts as unknown**: an anthology volume or magazine issue has a new
  line-up every time. **A typo is one small edit of a Latin word of 4+ letters** (two from 10): a shared start
  alone is no typo, and in Japanese one character is a word (`起きない妻` / `起きない子`).
- **Candidates are seeked, never scanned**, and every seek is capped **and ordered**, so the survivors
  never depend on the query plan. Both directions find similar titles by **walking outward from the title** on
  a spaceless-key expression index (`ix_chapter__condensed_match_key`, `ix_series__condensed_match_key`, both
  `replace(match_key, ' ', '')`; `NearestTitles`): rows starting with its first 12 spaceless letters
  (`MatchScore.MIN_SHARED_HEAD`), shorter starts of it (by equality), and the nearest ones on each side, where
  misspellings sort. So a crowded block yields the nearest titles; a block column capped by id would yield
  the oldest. These are **native SQL with `INDEXED BY`**: SQLite uses an expression index only for the exact
  declared expression, and otherwise prefers another index over every row.
- **Automatic matching and the series page make the same seeks**: by key (exact, extensions, every base), by
  native key, by artist, by nearest title. **Keep the two finders in step** — a seek only one direction makes
  is a pair "Link chapters" offers right after "Match chapters" passed it by. The difference is that
  `SeriesCandidateFinder` **skips the native, artist and nearest-title seeks once a key candidate scores
  a perfect 1** (the very key and a shared artist): the sweep stays cheap because nearly every chapter of a
  known family meets its series that way, and nothing those seeks find could beat it. A base found by prefix
  (0.98) does not skip them: a misspelled sequel meets its own series only through the artist (0.99).
- **Add to series uses the same component**, so manual and automatic agree. It adds a floor and **excludes
  the chapter's current series** (with auto-linking it would score ~1.00 for a no-op link). **The exclusion
  is part of every seek's predicate** (`SeriesCandidateFinder.rank(chapter, excludedSeriesId)`), never a
  filter on the ranking: as a key hit that series would make the other seeks look unnecessary — and they are
  the only ones that find the family of a misspelled or translated title.
- **The series page's "Link chapters" is matching turned round** (`ChapterCandidateFinder`). `MatchScore`
  is symmetric, so a chapter gets the same score as on its Add-to-series page. **All its seeks always run**:
  it is one page view, not a sweep. It looks for the native keys of the series' chapters (up to 8). The seeks
  **select a projection**, since `Chapter.series` is an eager to-one and entities would cost a query each.
  - **The scope (chapters in no series, the default, or all chapters) is part of every seek's predicate**
    (`ChapterSpecifications.linkableTo`), never a later filter — the series' own chapters would fill the
    cap. The name search uses the same scope.
  - **Linking goes through `SeriesService.addChapters`**. Moving out of another series recomputes it and
    deletes it if empty; `app.js` asks first, naming how many series would go.
- **The sweep's order is its algorithm.** Walking unlinked chapters by `(match_key, id)` makes a family
  arrive **together, base first**: the base creates the series, the siblings match it moments later — no
  clustering, no lookahead. A backfill pass first computes missing keys.
  - **Deliberately unbounded and not a background job.** Each slice commits on its own, so the user can
    keep working in another tab. No per-run cap, no job/progress machinery.
  - The persistence context is cleared after every chapter (candidate lookup can load thousands of
    `Series`). `recomputeDerived` runs **once per touched series per slice**, not per chapter (that would
    be quadratic in family size). Since scoring reads effective artists, artists linked but not yet
    materialized are passed as `pendingArtists`; without them a fresh series looks artist-less and the
    artist veto does not fire. **The artist seek takes its series from `pendingArtists` too**:
    `series_effective_artists` does not hold them yet, and a family's siblings usually share its slice.
- **Match keys are rewritten on every title write** (chapter create/update/retitle, series save) — on a
  chapter both keys, since the native key may come from `titleFull`. **Anything new that writes a title or a
  native title must do the same.**
- **An auto-created series is bare** — `status = NEW`, no overrides — so everything stays `DERIVED` and
  grows with its chapters. Matching ignores language.
- **Auto-linking defaults to `app.match-auto-link-default`**, so the tests can turn it off (see Tests).

## Chapter downloading (`scrapper/` + `service/download`)
Turns pasted links into chapters with images. **`scrapper/` knows how to fetch, `service/download`
decides what to keep** — a `DataDownloader` never touches the database, and the filesystem only in a folder
the pipeline hands it (gallery-dl's run folder, see "gallery-dl").
- **A new source is one class**, of one of two kinds: a **`PageDownloader`** fetches one page at a time from
  the addresses `GalleryData.pageUrls` lists (nhentai, chaika, mock), and the pipeline owns the loop, the
  retries and where each page goes; a **`GalleryDlDownloader`** has gallery-dl fetch many pages into a folder
  (hitomi, e-hentai) and gives `GalleryData.pageCount` instead. `ChapterDownloadService` switches on the kind.
  `DataDownloaderRegistry` asks every bean whether it `accepts(link)`; two sources sharing a prefix fail at
  startup.
- **Each source parses its own links** (`mock:<id>` is a folder, a real source is a URL). `accepts` and
  `resourceId` must agree, and **neither goes over the network**: a link whose id needs a request to find
  (an e-hentai page link, a chaika gallery link) is refused at enqueue, and the Download page says which
  link to paste.
- **A page's file extension comes from the source** (`PageDownloader.pageExtension`, the address's own by
  default): a chaika page address names the archive, not the page.
- **The chapter page links a gallery id to the source's website through `pageLinkTemplate`**, not `link`:
  `link` is what the pipeline fetches from (`mock:<id>` is no web page). A source without a website returns
  null. Only an id `linkFor` accepts gets a link, so a hand-edited id never points somewhere odd.
- **Gallery ids are namespaced by source** (`mock` + `12` → `mock:12`), so two sources can both count from
  1 under the unique `chapter.gallery_id`. Renaming a prefix orphans everything already downloaded.
- **Crash recovery is two pieces of state, no resume logic.** The **queue row** survives until the very
  last step, so a killed app re-runs the item from the top on next boot; every step recognizes what an
  earlier run did. The row has **no status column** — an "in progress" flag before a power cut would lie.
  Its only states are pending (`error is null`) and stopped (`error is not null`): failed, a rejected
  duplicate when `rejected_duplicate` is set, or a merged duplicate when `merged_duplicate` is set.
- **`chapter.download_status` decides what a re-run may touch** — a page count cannot tell "download cut
  short" from "user deleted a page". Only `PENDING` lets the pipeline back in, and it fetches **only
  absent page numbers**, never overwriting a file (except the lossless re-download, see "Image
  compression"). `SUCCESSFUL` means the pages belong to the user — including a lenient retry that is
  missing pages on purpose — so re-queueing is a clean no-op. `NONE` never came from the pipeline and its
  images are never touched. Every skip path still calls `syncImageStats`. The status is **not** on
  `ChapterForm`: an edit must never promote a half-downloaded chapter.
  - **A chapter is `PENDING` before its first page lands**, also one filled from empty (`NONE`, or
    `SUCCESSFUL` with every page deleted). Otherwise a crash or a failed attempt would leave it half-filled for
    good. The lossless re-download is exempt: its queue row repeats the whole replacement.
- **An incomplete download is finished from its chapter page** ("Download again", `DownloadService.resumeDownload`),
  offered only for a `PENDING` chapter whose gallery id names a known source and that has **no waiting row** (the
  running item keeps its row, so that also covers a download in progress; the page says "In download queue"
  instead). A failed row is retried strictly with its own choices; without a row a new one continues in the
  chapter's recorded mode (the pages already there keep one mode), else Settings' mode. A paste, "Download all
  favourites" and subscriptions reach a `PENDING` chapter too (see "Subscriptions").
- **Nothing becomes `SUCCESSFUL` without pages.** A source listing no pages is a **transient** failure (it
  may serve metadata before images), so the item ends in the Failed list with the chapter still
  `PENDING`, where the user can see and retry it.
- **The worker owns the staging folder of the item it runs.** Remove goes through `DownloadWorker.remove`,
  because only the worker knows what is in flight: an encoder may be reading a page there, and a lossless
  re-download keeps every page there until it publishes. For the in-flight item the folder is left alone, and
  `ChapterDownloadService` checks its row still exists **before each page** fetched one at a time (a gallery-dl
  run only once it ends) **and before finishing**: a download called off keeps what landed, but never finishes
  its chapter, since a partial set marked `SUCCESSFUL` could never be completed. The chapter is found by
  **gallery id**, never `download_queue.chapter_id` alone (written only by `recordFailure`).
  - **Deleting a chapter cancels its download** (`ChapterRemoval` deletes the queue row). A page landing meanwhile
    goes into the folder the delete just removed, so the worker deletes that folder again once it stops: nothing
    else ever would. The checks also confirm the **chapter** still exists, for a delete path that forgets the row.
- **Chapters are created through `ChapterService.create`**, like a hand-added one, so pretty title,
  canonical language, match key and auto-linking cannot drift. Metadata arrives as names;
  `MetadataService.resolveOrCreate` matches them case-insensitively and creates only what is new.
- **A download never fails over how its source spells things.** A language the app does not know is taken for
  Japanese, e-hentai's language for a gallery without one, and logged (`GalleryImportService`). Refusing it would
  keep the gallery from ever being downloaded; keeping it as sent would make it a facet of its own. A source picks
  the first language the app knows and ignores the rest. Any name is accepted; the pipe refusal is for typed names
  only. The one refusal for the data itself is a gallery without any title.
- **The pipeline is not `@Transactional`**: it spans minutes of network and disk work. Each DB touch is its
  own short transaction.
- **Each page lands in `data/<id>/` as soon as it is whole**, so a crash, an abort or a failed attempt loses only
  the pages in flight: the chapter is `PENDING`, and the next attempt fetches what is still absent. A page stored
  as fetched never touches staging; one to compress waits there only until its encoder is done, and moves in from
  the encoder's thread (`ImagePostProcessor.Processed`). So such an attempt discards staging before and after
  itself, looking in **every** folder staging could have used (`ScratchSpace.everyRoot`).
  - **Only a replacement (the lossless re-download, an upgrade) stages every page until the end** (see "Image
    compression"). Its folder is kept in `StagedRun`, because the automatic choice follows RAM disk free space, and
    an in-process retry inherits what it staged; its first attempt in a process discards staging, which a killed run may have torn.
  - **A page appears whole or not at all**, because the next run fetches only absent page *numbers*: a torn page
    under its own name would read as complete for ever. Fetched bytes are written as `<n>.<ext>.part` (no page
    name) and renamed; a file is moved by an `ATOMIC_MOVE` on the same filesystem, otherwise copied to a `.part`
    beside the target and renamed. **Every page is fsynced before its rename**, since nothing that writes one
    (staging, gallery-dl, an encoder) syncs it: after a power cut the renamed page could be empty. A plain
    `Files.move` across filesystems copies onto the final name — the torn page this avoids. Don't simplify it.
  - **Only the worker's thread touches the database**; the encoder's thread and gallery-dl's move files only.
    Hence the compression mode is recorded before fetching (see "Image compression"), and a gallery-dl run is not
    checked for a removed row between its pages.
- **"Avoid duplicated titles from other sources" is an opt-in check, per paste and per subscription**
  (`download_queue.avoid_duplicate_titles`, copied from `subscription.avoid_duplicate_titles`). A gallery **new to
  the library** is refused when a chapter with **exactly** its `titleFull` **and its language** comes from a
  **different** source (another prefix, or no gallery id), **or when `downloaded_gallery` holds that title and
  language from a different source**: the record outlives the chapter, so a gallery deleted after coming from one
  site cannot return through another. The gallery's language is the one the import would store (unknown → Japanese),
  so both sides compare canonical values. Same-source pairs are never compared (their ids already tell them apart). A
  gallery found by id is not checked, so a `PENDING` download can always finish. It runs **before** `importChapter`,
  which creates metadata rows. A refusal is **permanent** but is **not a failure**: the row carries
  `rejected_duplicate` and is listed under **Rejected duplicates**, apart from the Failed list, whose retry and delete
  actions leave it alone. The list's own **"Retry allowing duplicate title"** clears the check and the mark (bulk:
  "Retry all allowing duplicate title"); retrying one row with the check kept only clears the mark, as the row is
  pending then. Re-pasting **replaces** the flag, and Retry never turns the check on. Each row links to the source's
  own gallery page (`DataDownloaderRegistry.linkFor`, since the stored link may be the short form the Download page
  names) and to `duplicate_chapter_id`, the chapter that refused it, linked where the message names it; a past
  download whose chapter is gone has no chapter link. V6 fills that column for rows refused before it existed, from
  the "Chapter N" their message starts with, and only while the chapter still exists. The lookups are equality seeks
  on `ix_chapter__title_full_gallery_id` and `ix_downloaded_gallery__title_full_gallery_id`, the language checked on
  the few rows of one title; the prefix is compared with `substring` (not `LIKE`), derived via
  `DataDownloader.galleryId("")`. The Failed, Rejected and Merged lists are walked on partial `(priority, id)`
  indexes, one per list (V4, V11). A rejected or merged duplicate is not counted against a subscription's failed
  limit: it says nothing about the source.
  - **"Merge metadata" replaces the refusal with a merge** (`merge_duplicate_metadata`, only with the check: the
    form shows it beside a ticked check but sends it hidden too, so `DownloadChoices` and the subscription save drop
    it without the check). The gallery's six metadata kinds go through `resolveOrCreate`, as an import's do (rules,
    aliases, plain tags), and are **added** to the clashing chapter (`ChapterService.addMetadata`: nothing removed,
    titles, score, pages and status untouched, series recomputed and search counts evicted only on a real
    addition). Only a **chapter** that has the title and language is merged into: a past download's chapter may
    have been retitled since, and one deleted has nothing to receive it, so both still refuse. Nothing is
    downloaded, so the merge creates no chapter, no `downloaded_gallery` row and no download statistics (no page
    was fetched), and the image pipeline never runs.
  - **The queue row is the record of a merge**: it stays stopped (`error` holds the message, which starts with the
    "Chapter N (" the list links), marked `merged_duplicate`, and is listed under **Merged duplicates** with links to
    the source's gallery and to `duplicate_chapter_id`. While it is there a subscription does not queue the gallery
    again; once removed, a re-check may queue and merge it again, which adds nothing new. "Download anyway" is the
    retry allowing the title. Rejected duplicates offer **"Retry and merge metadata"** (bulk too), shown only where
    the message names a chapter: a past download alone would be refused again. A merge recorded on a row rewritten
    meanwhile (a paste) records nothing, as `complete` does.
- **`downloaded_gallery` records the chapter's `title_full` and canonical `language`** when the download is
  recorded. Both serve the duplicate check after the chapter is gone, and both come from the chapter, so the
  library check and the past-downloads check compare the same values. V4 fills them from the chapter for rows that
  already existed.
- **Failures**: `app.download.max-attempts` attempts with growing backoff, staying at the queue head.
  `PermanentDownloadException` / `GalleryNotFoundException` skip the remaining attempts. Successful rows
  are **deleted**; `downloaded_gallery` is the permanent record. A `LoginRequiredException` marks the row
  `needs_login`, which puts it back to waiting once the site accepts the account (see "The e-hentai source").
- **A page that fails is fetched again before the attempt fails** (`app.download.page-retries`, 5, every
  `page-retry-backoff-millis`, 1 s), in `ChapterDownloadService`, the same for every source. A source never
  retries on its own, except to sit out its site's 429. Without it one dropped connection would cost an
  attempt, and three of them a whole gallery. **An interrupt is told by the thread's flag**, not the
  exception's type (a socket timeout is an `InterruptedIOException` too): it is not retried, and lenient mode
  does not skip it as a missing page, since every page after it would fail the same way.
- **"Retry ignoring image errors" is persisted and assigned, not OR-ed.** Persisted because the retry runs
  later on the worker; assigned so a plain retry or re-paste returns to strict mode. Lenient mode is only
  ever an explicit user action, so a network blip never quietly produces a chapter missing pages. A
  skipped page **keeps its position** (a gap), so it can drop into its slot later.
  - **It skips a failed fetch, never a failed write.** Keep fetch and write in separate `try` blocks:
    together, a full disk would skip every page and still mark the chapter `SUCCESSFUL`.
- **One worker thread**, started on `ApplicationReadyEvent` — that start *is* the resume. Single-threaded
  because matching runs on create and SQLite has one writer; no job framework. `processNext()` is public
  as the test seam. Pause is a **persisted** setting (the user's choice survives a restart).
  - **Stopping waits 10 s for the item in flight and never interrupts it.** An item still running then dies
    with the JVM (a daemon thread) and runs again on the next start. **Once `stop()` has run, a failure is
    not recorded**: the pools and the database close under the item, and counting that failure could use up
    the link's last attempt.
- **The queue runs in `(priority, id)` order**: everything the user asked for (a paste, favourites, a lossless
  re-download) before what a subscription found, each oldest first. The waiting list shows that order. A paste
  of a gallery a subscription queued **claims** its row (priority 0, no subscription) along with the paste's
  choices; a retry keeps a row's priority. `gallery_id` is indexed: every enqueue looks its gallery up.
  - **A subscription's rows of a source that refuses every download meanwhile wait instead of failing**
    (`DataDownloader.refusingUntil`, e-hentai's cooldown): `nextPending` skips them, and one that fails into the
    cooldown is not counted. Otherwise a routine image limit would put a subscription's whole backlog on the
    Failed list, and the subscription would list more to fail the same way. A pasted row still fails at once,
    saying why.
- **"Abort current download" interrupts the worker's thread** (`DownloadWorker.abortCurrent`), which every step
  answers (a fetch, gallery-dl, which is killed, a backoff; the pipeline also checks the flag before each page and
  before finishing). The item goes to the Failed list as a **permanent** failure whatever the interrupt broke, staging
  is discarded, and the flag is **cleared before recording it** (it would fail those writes; the pipeline's own
  tidying up sets it aside the same way) and after the item, so it never reaches the next one. The pages that
  landed stay, with the chapter `PENDING`, as after a crash. **"Clear all"**
  deletes every waiting row and aborts the running one, whose staging the worker discards itself; its row is gone, so
  it does not land on the Failed list. **Failed, rejected and merged rows stay**: they wait for the user's retry or removal.
- **Progress is `[done/total]` for the current batch** — successful rows are deleted, so no lifetime total.
- **The queue page's three lists are capped (`DownloadQueueService.LIST_LIMIT`) with no pagination — don't add
  it.** Counts are exact; only rows are cut, and the page says so. The queue empties itself: the waiting list is
  in execution order, bulk actions cover **every** matching row, and paging a self-refreshing list makes no sense.
- **A failed or rejected row's Retry and Remove post in place** (`app.js`, `queue-in-place` forms, `inPlace` →
  204, like the page delete), so working down a long list keeps its scroll position. Each list's own count
  follows; a retry then reloads the page shortly (a reload keeps the scroll), since the row is waiting now. A
  list emptied this way reloads at once: the cap may hide more rows.
- Queueing redirects to the **queue**, the only page that shows the outcome. Unrecognized links are refused
  at enqueue. Re-pasting a failed or rejected link revives its row **by parsed `gallery_id`, not link text** (the
  registry accepts many spellings of one gallery, while `link` is UNIQUE under BINARY collation). The link
  is stored trimmed. The page refreshes every 3 s **only while there is something to watch**.

### Download speed (`service/download/DownloadStatistics`)
The queue page's Speed table: pages saved, downloaded and compressed per second, and seconds per chapter, over the
last 10 minutes and since start. The Guide's Download speed section explains it.
- **In memory only, never in the database**: a speed describes this run (the sites, the mode, the machine), and
  the worker would otherwise write on every page.
- **Every rate is per second of the time spent on that step, never of wall-clock time**, so an idle queue does not
  make downloads look slow. Busy time is added as it passes (at each stop and read), so a running download counts in
  the recent span. Compressing is busy while **any** page is with an encoder: encoders run in parallel, so it is
  throughput, not one page's time.
- **A page counts where its step ends**: downloaded when its bytes are here (gallery-dl: when it prints the file),
  compressed when the encoder hands it back, saved when it is in the chapter's folder (a replacement: at the publish).
- **Saving and seconds per chapter time the whole attempt, metadata included, but only an attempt that fetches
  pages**: one that finds its gallery already in the library is no slow chapter. A failed attempt's time and pages
  count; only a finished one counts as a chapter.
- **The recent span is a ring of 10-second buckets**, so it costs the same however long the app runs. A
  compression run's pages that never answered are given up at `close()`, or processing would never look idle again.

### Download all favourites (`service/download/FavouritesDownloadService`)
Queues every gallery in the user's favourites on a site that the library does not have yet. A source offers
it by also implementing **`FavouritesSource`**; the Download page lists those.
- **On the request thread, page by page**, behind a long-running button like the sweeps; no background job.
  Each listed page is queued in its own transaction and the worker kicked, so downloads start while the rest
  is listed, and a crash part-way loses only what pressing the button again redoes. Its writes wait like a
  sweep's (`WriteGate.background`). The time goes into the site's rate limit (nhentai: 15 pages a minute).
  **One listing at a time** (a `tryLock`): a second is refused, not queued.
- **The library is checked before anything is queued** (`GalleryImportService.holdings`). A chapter with the
  gallery id is left out unless it is `PENDING` (then queued, to finish it), and so is a gallery in
  `downloaded_gallery` whose chapter was deleted since: the user removed it, and a bulk action must not bring
  it back (pasting its link still does). Queueing everything would fetch every gallery's details again, at
  the API's rate, only to find its chapter there. A chapter in the library is queued only for an upgrade the
  choices allow ("By rules", or the checkbox; see "Image compression rules"), decided from what the library knows.
- **The same choices as a paste.** The button submits the paste form (`formaction`), so its Image Compression
  mode and duplicate-title check apply, and the rows go through `DownloadQueueService.enqueue` (a failed row
  is queued again, a waiting one counts as waiting).
- A refusal (no API key, no such source, already listing) returns to the Download page, since nothing was
  queued. Anything else goes to the queue page, saying what was listed, queued and left out, and where the
  listing stopped if a page failed; what was queued before that stays queued.

### gallery-dl (`scrapper/gallerydl`)
hitomi's pages and e-hentai's are fetched by gallery-dl (<https://codeberg.org/mikf/gallery-dl>; the GitHub
mirror no longer has these extractors and its releases carry no binaries). It knows each site's image
servers, fallbacks and limits, and follows the sites when they change, which a hand-written source would have
to repeat. **`GalleryDlTool` is the only class that starts it; `GalleryDl` is how a source uses it.**
- **Bundled in `bin/` (`win/gallery-dl.exe`, `linux/gallery-dl.bin`) or from `PATH`** (Settings, its own toggle,
  not the image tools'); `app.gallery-dl.command` replaces both (a Python module, the tests' fake). No macOS
  build exists, so macOS is `PATH` only. Settings shows the version (checked in the background, never waited
  for: a one-file executable takes seconds to start on Windows) and updates the bundled copy with its own
  `-U`; **an update and a run exclude each other** (a read/write lock; an update is refused while a download
  runs and waits for a version check, a run is refused while an update runs). The worker retries a download
  refused that way without counting an attempt, like a lock error.
- **Every run gets `--config-ignore`**: a user's gallery-dl configuration could set an archive that skips
  files, post-processors, other file names or credentials. Everything a run needs is on its command line,
  and every value there comes from a whitelist or a validated id — the URL is built by the source, never
  taken from the pasted text. **`-v`**, because it prints a line per HTTP request: the only sign of life during
  e-hentai's walk through the pages before the first wanted one, so the **idle timeout**
  (`app.gallery-dl.idle-timeout-seconds`) can be short and still never stop a working run.
- **Metadata is one `-j --range 1` run** (JSON on stdout: the Directory message, with `count`), never per page.
  `-j` always exits 0 and reports an error as `[-1, {error, message}]`.
- **Pages are one run** with `--range` for exactly the missing pages (`1-3,7`), into **a run folder inside the
  chapter's staging folder** (`-D`, `-f {num}.{extension}`). gallery-dl writes `.part` files and prints a
  file's path only once it is whole; each printed page is **moved** on at once: into the chapter's folder, or
  into staging for the encoder when the download compresses. The run folder is per run, so a gallery-dl left
  running by a killed app writes only where nothing reads; discarding staging removes it.
- **Failures are read from the exit status bits and gallery-dl's words** (`GalleryDl.classify`), the only
  things it reports, words first: a ban and a refused account share a bit. A failed page is no failure of the
  run (gallery-dl goes on); the pipeline sees it as missing. An error the extractor logs ends the run there, so it
  fails the attempt, never skips pages; so does a status without an error line (a kill). **Exit bit 128 (a failed write) is never a page to
  skip**, in lenient mode either. Permanent kinds (not found, refused, ban, image limit, no GP, unsupported, not
  runnable — including Windows' missing Visual C++ runtime) fail the item at once.
- **Nothing it starts outlives its run.** A one-file executable is a bootloader with the real program as its
  child, so a stop kills the **children first** (the bootloader then exits and removes what it unpacked).
  Its temp folder is the app's own (`<data>/.gallery-dl`, via `TMP`/`TMPDIR`); each run records pid + start
  time there, and the next start kills a recorded run **only if the start time matches**, then empties the
  folder. A graceful stop kills running runs.
- **The Download page's choices** (`GalleryDlOptions`): originals and the delay, on the queue row like the
  compression mode (re-paste replaces, retry keeps; a lossless re-download takes Settings' defaults). The form
  starts at Settings' defaults every visit; an unreadable delay is shown on the form with the links kept, never
  replaced. The Download page hides each of them (JS, hidden not disabled) until the pasted text contains a
  `GalleryDlDownloader.linkMarkers` of a source that reads it (`offersOriginals`; the delay every source), **which
  every link it accepts must hold**, or its choices are hidden from it. **The delay maps per source**: e-hentai gets
  `--sleep-request` (each image needs one page/API request there, which its ban counts), hitomi `--sleep`
  (its extractor makes one request per gallery, so a request delay would never fall between images).
- **A login reaches gallery-dl only as a cookies file** (`GalleryDl.cookiesFile`, `--cookies`, with
  `cookies-update=false`), owner-only in its temp folder and deleted after the run, never on the command line, where
  other programs and the debug log would see it. **No browser's cookie store is read**: it would be a second login
  the app cannot check, Chromium browsers on Windows encrypt it beyond gallery-dl's reach, and gallery-dl quietly
  falls back to e-hentai.org when it holds no exhentai login, where a gallery e-hentai hides looks missing.

### The e-hentai source (`scrapper/ehentai`)
e-hentai.org and exhentai.org are **one source**: a gallery has the same gid and token on both, so a link from
either is `ehentai:<gid>/<token>`. The token is in the id because nothing can be fetched without it.
- **Metadata from the JSON API** (`EhentaiApi`, `gdata` with `namespace=1`), one gallery a request, paced at
  1.25 s (the API's documentation: "4-5 sequential requests usually okay before having to wait for ~5
  seconds"; evenly spaced, never more than 4 in any 5 s). No cookies: metadata needs none. Titles carry HTML
  entities. **A gallery without a `language:` tag is Japanese** (e-hentai's convention, `EhTags`, shared with
  chaika); `cosplayer:` counts as an artist, `reclass:` is dropped, and tag namespaces are left for
  `MetadataService.canonical`.
- **Pages through gallery-dl with the e-hentai account from Settings**, the one exhentai subscriptions search
  with, so a subscription queues only while exhentai accepts what its downloads will send. **The account decides the
  domain**, not the pasted link: with it exhentai.org (it also has what e-hentai hides), falling back **once** to
  e-hentai.org when exhentai refuses it; without it e-hentai.org. `link()` is always e-hentai.org. `igneous` goes to
  exhentai only when Settings has one; otherwise exhentai sends gallery-dl through the forums for it, as a browser.
- **A gallery only an accepted account may see fails as `LoginRequiredException`**: e-hentai.org refuses it without
  the account, or hides it after exhentai refused the account. The row is marked `needs_login` (its Failed-list
  message says to fix the account in Settings) and **goes back to waiting by itself** once exhentai accepts the
  account: `EhentaiDownloader` publishes `LoginAccepted` the first time a search or download is accepted after none
  was (one per account; in memory), and `DownloadWorker` revives the source's marked rows. When nothing else would
  ask exhentai (no subscription running), `DataDownloader.checkLogin` asks for its front page once, in the
  background: after a Settings save and at startup while marked rows exist. Never during a cooldown. Marked rows
  still count against a subscription's failed limit: they are failures until the account works, and revived they
  free the limit.
- **The chapter page links to the domain the pages came from** (`chapter.source_site`, from `GalleryDl.Outcome.site`,
  through `DataDownloader.pageLinkTemplate(site)`): a gallery from exhentai may be hidden on e-hentai, and one from
  e-hentai (no account, or exhentai refused it) may not open on exhentai. Written by the pipeline whenever
  a run delivered pages, so it follows the last fetch; not on `ChapterForm`. A subscription's head and tail link to
  its own site.
- **A ban or a used-up image limit starts a cooldown** (`app.download.ehentai.cooldown-minutes`, in memory):
  every e-hentai item then fails at once, saying until when, without asking the API or starting gallery-dl —
  requests during an IP ban can extend it. Other sources keep running. Subscriptions' searches share it: a ban
  either one meets stops both, and a subscription's rows wait for its end (see "Chapter downloading").
- **Search pages for subscriptions** come from `EhentaiSearchPages`, the only class that fetches the site's HTML
  (see "Subscriptions").
- Without the Multi-Page Viewer gallery-dl walks image pages from 1 even under `--range`, one paced API request
  per page before the first wanted one (no image download). Partial runs are rare (a `PENDING` resume), so it
  is accepted.

### The hitomi source (`scrapper/hitomi`)
Entirely through gallery-dl: hitomi computes image addresses from a script that changes every few hours.
`link()` is `/galleries/<id>.html`. **hitomi serves no originals** (webp/avif only, `-o format=webp`), so
"Download originals" means nothing here; it has no login. Its type maps to the categories the other sources use
(`artistcg` → `artist cg`); an `anime` gallery is a video and refused. gallery-dl already formats its tags (`Big Breasts ♀`). **A gallery
without a language is Japanese**, as on e-hentai; game CGs and image sets often have none, so it is said here rather
than logged by the import as a language it does not know.

### The chaika source (`scrapper/chaika`)
panda.chaika.moe archives e-hentai galleries as zip files; its metadata is e-hentai's (`EhTags`, after
putting back the spaces it writes as `_`).
- **Pages are read straight out of the remote zip with byte ranges** (`ZipIndex`): the tail for the end
  record, the central directory, then one range per page. So a partial download fetches only what it misses,
  never the whole archive (often hundreds of MB), and every page goes through the per-page pipeline. **A
  server that answers a range with `200` is refused** and its answer dropped unread (a transient failure), or
  every page would download the archive.
- **Sizes, offsets and CRCs come from the central directory**, never local headers (zero when written as a
  stream); every page is checked against its CRC and size. ZIP64 is read; encrypted entries and methods
  other than stored/deflate are refused. Pages are the image entries in **natural order** (`9.jpg` before
  `10.jpg`): chaika's names have gaps and come in no order.
- **A page address carries where the page is** (`#n=…&o=…&c=…&u=…&m=…&crc=…`, a fragment, never sent), so
  fetching a page needs nothing from reading the index; `pageExtension` reads the name from it.

### The nhentai source (`scrapper/nhentai`)
nhentai's API v2 (`https://nhentai.net/api/v2/docs`, changes at `/api/v2/changelog`). `NhentaiApi` is the
only class that speaks HTTP to it; `NhentaiDownloader` turns the answers into `GalleryData`.
- **Hand-written on `java.net.http` and Jackson**, not a client generated from nhentai's OpenAPI file: three
  endpoints (gallery, favourites, image servers) do not justify the generator, its dependencies and the
  `jre.modules` they would need.
- **Links**: `nhentai.net/g/<id>` with any scheme, subdomain, case or tail (a page, a query), and
  `nhentai:<id>`, the form the Download page names. Leading zeros are dropped, so one gallery has one gallery
  id. `link()` is always `https://nhentai.net/g/<id>/`, whatever `base-url` says, so it parses back.
- **Only page images, by the path nhentai gives.** A gallery also lists a cover, a thumbnail and a thumbnail
  per page; none is fetched. A path is relative and goes on a server from `GET /api/v2/cdn` (**the pages take
  turns over all of them from a random start**; the list is cached an hour, keyed by `base-url`, and kept when
  a refresh fails). The servers' limits are separate, so one gallery, large enough to exhaust one server, would
  otherwise stall on 429s. nhentai asks for exactly this and bans clients that request paths it never gave, so
  **never build a path** (another extension, a guessed number). A page without a path fails the gallery, since
  pages are numbered by position. An empty or text/JSON answer from an image server is a failure, not a page.
- **Rate limits are nhentai's published ones, per endpoint** (`NhentaiProperties`): gallery details 20 a
  minute without a key and 45 with one, favourites 15; images have no published number, only bans for rates
  "well beyond normal browsing", and are paced **per server** at 125 ms (measured: one server takes about 50
  requests in a burst, then roughly 9 a second; 125 ms caps a server at 8 a second even when a request costs
  nothing). `RequestPacer` spaces requests evenly, which keeps within a
  limit however the site counts its minute; the interval is picked per call, by whether a key is sent.
  - **A 429 is sat out, not failed**: as long as `Retry-After` (or a rate-limit reset) says, else a minute;
    at most 15 minutes a wait and 5 waits a request. It holds that endpoint's or image server's pacer back for
    **every** caller. The limits count per IP, so the user browsing nhentai meanwhile shares them, and a 429 is
    normal.
- **The API key** (Settings, `apikey.nhentai`) is read per call. It goes to the API only (`Authorization: Key
  …`), **never to the image servers**, whose addresses come from nhentai's answers; for the same reason the
  API client follows no redirect. A 401 is worded to send the user to Settings.
- **nhentai's data quirks are handled here**, where the data is read. "translated", "rewrite" and the like are
  filed as languages, so the language is the first tag `LanguageService` knows; without one (a "speechless"
  gallery) the first tag is kept for the import's log, and the import takes the gallery for Japanese. A name with
  an alias (`"focalors | lady furina"`) is passed on as sent: `MetadataService` handles it for every source (see
  "Metadata management").
- **Search for subscriptions** (`GET /api/v2/search`, `sort=date`): 10 a minute without a key and 20 with one,
  its own pacer. Its pages move as galleries come and go, so a walk continues from a cursor that carries an upload
  time (see "Subscriptions"); times come from the galleries' own details, usually two requests a page.
- **Page by page, against nhentai's advice.** nhentai offers whole-gallery archives
  (`POST /api/v2/galleries/{id}/download`, a few per 5 minutes) and asks apps not to rebuild galleries from
  image-server pages. The pipeline works per page (absent pages only, lenient gaps, page
  replacement), so this source does too, at a reader's pace. If nhentai starts enforcing it, the archive
  endpoint is the way out.

## Subscriptions (`service/subscription`, `scrapper/SearchSource`)
A subscription is a saved search on a site (nhentai, e-hentai, exhentai) whose galleries are queued for download on
their own: everything the search has, newest first, then each new upload. **`scrapper/` lists, `service/subscription`
decides** — a `SearchSource` never touches the database. Manage → Chapters → Subscriptions.
- **The walk is a head and a tail** (`newest_gallery_id`, `oldest_gallery_id`): every gallery the search listed
  between them has been handled. A **backfill** extends it downwards a page at a time; a **check** reads the newest
  page every polling interval (during a long backfill too); more than a page of new galleries leaves a
  **catch-up** (top, cursor, stop) that later steps carry down, and only then does the top become the head — so a
  crash part-way never leaves a gap under the head. **A check during a catch-up stops at its top** and raises it,
  leaving more than a page for the check after the catch-up; starting the catch-up over would count its pages twice
  and lose a re-check's stop. A re-check waits for a catch-up to end. **A re-check's catch-up moves the head up to its
  top once a page reaches the head** (everything from the tail to the top is handled then), and a check raising its
  top raises the head too: a top above the head is how a catch-up still listing new galleries is told from one only
  listing the recent past again (see the runner's phases), without a column. The transitions are pure
  (`SubscriptionWalk`).
- **Positions, never pages.** Both sites list newest first, and every comparison is by position (e-hentai's gid,
  nhentai's id), so a head, tail or stop whose gallery was deleted works all the same. e-hentai lists in strictly
  descending gids; a page that does not is an error, never trusted. nhentai sorts by upload time, and lists the
  galleries of one second in no order of their ids (checked on the site: 5785, 5786, 5784, 5783, all uploaded at
  17:01:04), so its pages are sorted by id. Its ids follow upload times otherwise; the cursor checks that where it
  reads times.
- **A walk continues from a cursor, never a page number** (pages move while the site changes), and one request
  continues it however long the app was off: there is no seeking and no probe limit.
  - e-hentai: `next=<gid>` lists exactly the galleries below any gid (checked on the site), so the cursor is the
    gid.
  - nhentai has page numbers only, so its cursor carries an upload time (`NhentaiSearchCursor`): the search
    narrowed with `uploaded:>Nh`, N just under the age of the second the walk stopped in, lists everything below
    the cursor on its first page, **in one answer**, so nothing can slip between two requests. Checked on the site:
    nhentai answers the value 1 with nothing, so a cursor under ~2 h old (only near the top) reads the plain search
    from page 1, and the daily re-check lists that range again anyway; it reads hours only up to somewhere between
    4000 and 6000 (every larger number lists the same galleries), so a cursor older than 4000 h is counted in days,
    which keeps up to a day of galleries above it. The server's time comes from its `Date` header. **Don't go back
    to page numbers or a seek:** two pages fetched one after the other only meet if nothing was deleted between
    them.
  - **nhentai's cursor stands above a whole second, never inside one**: below the page's lowest gallery uploaded
    after the second the page ended in, naming the galleries of that second it had. A page can end inside a second
    whose other galleries, with higher ids, are on the next page; a cursor below the page's last gallery would pass
    them over for good. A page that is all one second keeps the cursor where it was and adds itself to what it had.
    When the narrowed search needs more than one page to reach the cursor, those pages rely on nhentai listing a
    second the same way every time (checked on the site); between steps nothing but ids and times is relied on.
- **A page that cannot be read is an error, never an empty page**: the walk would take it for the end of the search
  and stop listing for good. Only e-hentai's "No hits found" is an empty result; a missing `nexturl`, an empty
  results list, a blank exhentai page, a captcha or login page all fail the step.
- **One transaction per page** (`SubscriptionService.applyPage`): its queue rows, the walk moving past them, the
  counters and the checkpoint commit together, so a crash repeats at most one page and a repeated page queues
  nothing twice. The network (the page, nhentai's cursor) runs before it, outside any transaction. The row is read
  afresh there, and the page is **dropped** if the subscription is gone, paused, or its `revision` changed (another
  site or query, "Start over"): a page fetched for the old walk must never move the new one. Never `save()` a
  detached `Subscription`; it is `@DynamicUpdate`, so an edit and a step never undo each other's columns.
- **Never queued**: a gallery in the library; one in `downloaded_gallery` without a chapter (downloaded and deleted
  since); one with a queue row of any kind (a paste's choices stay its own; a failed row waits for the user); one
  the site marks blacklisted. Removing a row is not remembered, so a re-check or another subscription may queue it
  again; a paste always downloads. **A `PENDING` chapter is queued** (`Holding.UNFINISHED`, counted as queued) unless
  a row of any kind is there: nothing else would ever fetch its missing pages, and a waiting row means it is being
  finished. **The other exception is an upgrade** (see "Image compression rules"): a gallery in the library that the
  rules give a better mode than its pages have, and allow to upgrade, is queued again, decided from the chapter's
  stored mode and metadata, so passing the library costs no request to the site. Counted in `upgrade_count`, each
  time one is queued.
- **Every row it queues is "By rules"**: a subscription has no mode of its own (V7 dropped
  `subscription.compression_mode`; rows queued before keep theirs). Its search cannot know a gallery's metadata, and
  a favourite artist's gallery must get the artist's mode whichever subscription finds it first.
- **Its rows run after what the user asks for** (priority 1, see "Chapter downloading"). Deleting a subscription
  keeps them (`ON DELETE SET NULL`, the priority stays); pausing stops only the listing. **A subscription's own
  priority** (`subscription.priority`, 0 highest, 1 default) **orders its walk, not those rows** (see the runner), so
  rows queued before a higher priority's phase began still download first, at most `queue-ahead` per subscription.
- **"Turn all subscriptions off" is a persisted setting of its own** (`subscriptions.off`), never a pause of each
  subscription: turning them on again must leave the ones the user paused paused. The runner checks it before every
  step (`runNext`), so its threads keep running and turning it on is only a kick. Like a pause, it stops only the
  listing; queued rows still download.
- **Listing follows the downloads**: beyond its check a subscription lists only while fewer than
  `app.subscriptions.queue-ahead` (50) of its rows wait and fewer than `failed-limit` (50) failed. A broad search
  would otherwise fill the queue with rows chosen before an edit, and downloads that fail at once (no gallery-dl,
  an account the site refuses) would page a whole site into the Failed list. Edited choices apply to what is queued from
  then on.
- **Re-checks catch tags added after upload**: every `recheck_every_hours` a check stops not at the head but at the
  head as it was `recheck_depth_hours` ago. The search lists no upload times, so `subscription_checkpoint` keeps
  the head with a time when it grows (at most one an hour), pruned past the one a re-check stops at.
  - **"Ago" counts from when the re-check was due, not from now** (`SubscriptionWalk.recheckCutoff`), so a re-check
    after the app was off still lists what was uploaded just before it stopped.
  - **A catch-up's checkpoint takes the time its top was seen** (`top_seen_at`), not the time it ended, which may be
    days later and would send the next re-check down the whole catch-up again.
  - **A check after the walk lost sight of the search** (no top seen for longer than the depth: the app off, the site
    failing) **deletes the older checkpoints**, once its own stop is taken. What it finds was uploaded over that whole
    time and is listed in one go; a re-check reaching below it would list a year again. The price: what was uploaded
    just before the walk came back and tagged after it is not listed again.
- **Counters count a gallery the first time it is listed** (above the head or below the tail); one listed again
  counts only if it gets queued.
- **The runner** (`SubscriptionRunner`): one platform daemon thread per `SearchSource`, so a site sitting out a 429
  never holds up another. It starts on `ApplicationReadyEvent` when `app.subscriptions.enabled` — that start is the
  resume — and `runNext()` is the test seam.
  - **Phase first, then priority** (`SubscriptionWalk.Phase`, `SubscriptionService.ORDER`). A walk has left a
    **check** (one due, or a catch-up still above the head), a **re-check** (one due, or a re-check's catch-up that
    reached the head) or a **backfill**, in that order of importance. Each thread steps its source's subscriptions
    in that order, then by priority, one page each, in turn among equals. So a long backfill never delays another
    subscription's new galleries. A check and a re-check both due are one step, which lists the new galleries too,
    so it counts as the check.
  - **A higher priority holds back a lower one in the same phase or a less important one, on every site**
    (`SubscriptionService.Turn`), also while it waits for its own downloads (`queue-ahead`). Otherwise the lower
    one would list in its gaps, and the shared queue would download its galleries between the higher one's. So
    after days off, priority 0 lists all its new galleries before priority 1 looks for its own. Each step wakes the
    other threads, since the phase it ended may free theirs.
  - **A subscription that cannot go on by itself holds back nothing**, or one stuck subscription would stop every
    one below it: paused, its last step failed (until a step works), its site not asked (`refusingUntil`, parked,
    not ready) or `failed-limit` reached. Parked sites are a bean of their own (`ParkedSites`) because the page
    words the same decision. The page names the subscription a held one waits for.
  - A failed step backs the subscription off: doubling from `retry-after-failure-seconds`, up to its polling
    interval, worked out from stored columns so a restart waits too. A source refusing every download
    (`refusingUntil`, e-hentai's cooldown) is not asked at all, for any of its sites; a `RetryLaterException` parks
    its site in memory, uncounted; a lock error is never counted; nothing is recorded once `stop()` ran. A site that
    is not ready (exhentai without the account) is said once, not written every round, and such an uncounted problem
    is cleared once over even when no step is due.
- **exhentai searches with the e-hentai account's cookies from Settings** (`ipb_member_id`, `ipb_pass_hash`,
  optionally `igneous`), which its downloads send too (see "The e-hentai source"). exhentai sends a visitor
  without `igneous` through the forums to get one: `EhentaiSearchPages` follows redirects by hand, only between e-hentai's own hosts, keeps what
  they set in memory per account, and asks for the search again. Search pages go out with a browser User-Agent
  (`app.download.ehentai.browser-user-agent`) and one pacer for both domains (`search-request-interval-millis`,
  5 s, as gallery-dl paces e-hentai).
- **Another site's address is refused** (`QueryStrings.isAddress`), by every source: it would be searched for as
  text and find nothing, for good. A bare `host.tld` without a path stays text (a search may hold `vol.2`).
- **Queries are the source's** (`normalizedQuery`): nhentai's search text (a pasted search address gives its `q`,
  another page's address is refused; `uploaded:` is refused, the walk adds its own); for e-hentai the part after "?" (a pasted address, a tag page, or
  plain search text as `f_search`), keeping only `f_*` filters and `advsearch`, dropping paging and `inline_set`
  (it changes the account's display settings), every value encoded afresh. Another site or query starts the walk
  over.
- **A new search site is one source implementing `SearchSource`**; its site keys are stored on subscriptions, so
  never renamed, and unique across sources (checked at startup).

## Image compression (`service/compress`, `bin/`)
Downscaling with **ImageMagick** and re-encoding to **JPEG XL** (`cjxl`) or **AVIF** (`avifenc`), for
downloaded and uploaded images. Default mode is **None**: bytes are stored as they arrived.
- **`service/compress` knows how to run the tools; everything else decides when.** `ImageCompressor` does
  one file, `ImageCompressionService` many, `ImageToolLocator`/`ImageToolRunner` are the only code that
  starts a process. `ImagePostProcessor` is the download package's interface to it.
- **A mode is referred to by a key**, never a name or position: built-ins by enum constant (`LOSSLESS`),
  user modes as `custom:<id>`. So a stored choice survives a rename and a new built-in cannot repoint
  queued downloads. **A key that no longer resolves means None**, so deleting a mode in use is allowed.
  - **What may be stored is a whitelist** (`ImageCompressionModeService.storableKey`, applied in
    `DownloadQueueService.enqueue` and `SettingsController`): the `CUSTOM` dropdown sentinel is blocked
    only by JS, and SQLite does not enforce `VARCHAR(n)`. Custom keys are canonicalized on the way in. A queue
    row may also hold `RULES` (`storableDownloadKey`), which is no mode (see "Image compression rules").
- **`chapter.compression_mode` is the key of the mode that last re-encoded the chapter's pages; null while
  the pages are original.** It drives the "Compressed: <mode>" label and the lossless re-download
  offer. It is written **only when a run replaced a page** (`Summary.replaced() > 0`) by upload,
  per-chapter button and sweep; **anything new that re-encodes pages must record it**
  (`ChapterService.setCompressionMode`). A download records it **before fetching** and takes it back
  (`ChapterService.restoreCompressionMode`, only while the chapter still names that mode) when its attempt
  re-encoded no page. A deleted custom mode reads "a mode since deleted". Not on `ChapterForm`.
  - **Never written late.** Nothing rebuilds it from the files, and a rerun finds no input left in an
    encoded page, so a crash between the files and the label shows compressed pages as full quality for
    good. A download writes it before its first page could be re-encoded (the pages land from the encoder's
    thread, which never touches the database), the sweep after each chapter (not per slice). A label ahead of
    its pages is harmless: a lossless re-download corrects it. A crash before a download re-encoded its first
    page leaves one.
- **"Re-download in lossless quality" is a queue row with `replace_pages`** in the Lossless mode, offered only
  for a chapter whose recorded mode Lossless beats (`ImageCompressionModeService.isBetter`, as for an upgrade) and
  whose gallery id names a known source. **Lossless, not None**: it keeps the source's pixels at a fraction of the
  size, and None is rarely wanted (a paste in None with "upgrade" does it). An upgrade (see "Image compression
  rules") runs the same replacement; what follows holds for both unless it says re-download.
  `DataDownloaderRegistry.linkFor` rebuilds the link via `DataDownloader.link` and returns it only if it parses
  back to the same gallery id. **A Lossless chapter is not offered**: the download would only swap equivalent
  files. Rows queued in None before keep re-downloading in full quality.
  - **Only pages the chapter has, by canonical name** (`ImageDirectory.canonicalPageNumbers`: `3.jpg`, not
    `03.jpg`), so a deleted page stays deleted and no page ends up twice. A `PENDING` or empty chapter also
    gets its absent pages.
  - **A re-download is always strict and replaces in the row's mode**, whatever the chapter's recorded one is by
    then; the gallery's existing row is re-used. Retry keeps the flag; a paste clears it.
  - **Nothing is replaced before every page has arrived** (and been re-encoded, for an upgrade: in place in
    staging, which is the data folder's, never a RAM disk, since a whole gallery waits there), and **the new page
    goes in before the old comes out** (`ImageService.publishReplacingPages`) — a crash leaves both, which the
    listing counts once and the still-queued row fixes. An old version that cannot be deleted fails the item.
    Only a retry in the same process **and the same mode** inherits staging (`StagedRun`).
  - **It never creates a chapter** (no chapter for the gallery → permanent failure).
  - Afterwards the chapter records the mode **if it re-encoded any page**; otherwise it clears
    `compression_mode`, but only if no page was skipped **and no `.jxl`/`.avif` survives** the publish. The
    folder is read under the run lock; a failure to record is logged, not a failed item. Written after the
    publish: a label behind its pages names a worse mode, which costs at most one more upgrade.
  - **Its publish takes the run lock** (with clearing the mode), and is refused as a transient failure
    while a run holds it — checked before fetching too, since a sweep holds it for hours.
- **The three built-in modes are not rows.** They always exist, are not editable, and live in
  `image-compression-modes.properties` — **a separate file because the test profile replaces
  `application.properties`**; `ImageCompressionModeIT` checks the shipped values. "Custom" in the dropdown
  is **not a mode** (it opens the form); its label is reserved like the built-in names, and so is "By rules".
- **One user-started run at a time** (`ImageCompressionService.exclusively`, non-blocking `tryLock`).
  Upload, per-chapter button and sweep take the lock; a second one is **refused, never queued** (the pool
  is already full, and a sweep holds it for hours). The sweep holds it for the whole walk. A refused
  **upload still saves the images** uncompressed and says so. **Downloads don't take the lock**: they
  compress staged files only, and every intermediate has its own name. (Exception: the lossless
  re-download's publish.)
- **Uploads and the per-chapter button take the mode picked on the chapter's page; downloads carry theirs on
  the queue row** (it runs later and must survive a restart), or "By rules" for the rules to decide. Both forms
  **start at the Settings mode**, never at the last choice, via `storableKey` (a deleted mode starts at None).
  The chapter pages offer no "Custom" (it navigates away, losing a new chapter's form) and no "By rules"; the mode
  is a request parameter, **not on `ChapterForm`**: it is a choice for one upload, not a chapter value, and
  `toForm` would fill it with the chapter's recorded mode.
  On the edit page one dropdown serves both: "Compress images" submits the upload form (`form` + `formaction`)
  url-encoded, so a selected file is not sent with it. A request without the field gets the Settings mode. Re-pasting **replaces** the row's mode. Pages an earlier
  attempt saved stay as they were saved: a mode chosen afterwards applies to the pages still missing.
- **Any failure keeps the original image and logs it** (missing binary, codec error, timeout, unknown
  mode). A download never fails because of a codec, and a page is never lost to one.
- **The timeout works only because tool output is drained on its own thread** (`ImageToolRunner`). Reading
  to EOF before `waitFor` would block until the tool exits and disable the timeout for exactly the tool
  that hangs. Don't move the read back.
- **Running a mode twice re-encodes again — on purpose.** There is no "already compressed" marker; a mode's
  format list decides its inputs. The downscaling built-ins list only `JPG,PNG,WEBP`, and `Lossless` lists
  `JPG,PNG`, so repeating them is a no-op.
- **Order per file is fixed** (`ImageCompressor`): format filter → decoder (JPEG XL only) → ImageMagick (only
  with arguments) → encoder → reduction thresholds. **ImageMagick always writes PNG**, and inputs the encoder
  cannot read (WebP for both; GIF for AVIF) take a **lossless PNG detour**. Nothing lossy in the middle. The
  ImageMagick input gets `[0]` so an animated GIF yields one PNG.
  - **A JPEG XL page is decoded by `djxl` to PNG first, on every platform** (`ImageCompressor.DECODERS`): no
    encoder reads JPEG XL, and the bundled Linux ImageMagick has no JPEG XL support (Windows' has). Relying on
    ImageMagick would make a JPEG XL → AVIF mode work on Windows only. A format the app accepts that some
    bundled ImageMagick cannot read needs a decoder there too.
- **A mode may limit ImageMagick's arguments to images taller than a height** (`image_height_limit`, null =
  every image; the built-in modes leave it null). The image's header is read only when the limit is set; an
  unreadable size counts as "no limit", and the condition **never skips the lossless PNG detour**: a small
  WebP still has to be converted or it could not be encoded at all. At the limit itself the image is not
  "above" it.
- **A result that is not smaller is always rejected**, whatever the thresholds. Both at 0 means "no
  particular saving required"; above that each applies only when set.
- **The result is checked against the format's signature** (`ImageEncoder.producedValidFile`) *before* the
  size check — an empty file is the "smallest" result and would replace the page. It catches missing or
  broken headers, not a file truncated at the end (that needs a full decode).
- **The replacement keeps the base name with the encoder's extension** (`3.png` → `3.jxl`), then deletes
  other images with **that base name** only — never `03.png` (a different page) or `3.json`. An interrupted
  run leaves both, so **`ImageDirectory.list`/`stats` skip a file superseded by an encoder output with the
  same base name**. `jxl` is in `IMAGE_EXTENSIONS` so the app's own output is listed.
  - **The encoder's output is fsynced before it takes the page's name** (`ImageService.publishPage`): the
    original is deleted next, and a power cut could keep the rename but not the bytes.
- **Intermediates go in the compression work folder** (`ScratchSpace.compressionWork()`, `<root>/<chapterId>`)
  for every kind of run. A run resolves the folder once and removes its `<id>` folder (and the root)
  **only if empty** afterwards.
  - **Every intermediate is named per call** (`<base>.<uuid>…`). The folder is per chapter, so a download
    and a sweep on the same page would otherwise share a file and delete or tear each other's output —
    and the run lock does not cover downloads.
  - **It is never inside the staging folder.** The "remove if empty" cleanup could otherwise delete a
    staging folder that `stagePage` has just created but not yet written into. `ScratchSpace` refuses two
    areas sharing a root.
  - **`discardStagedPages` leaves the work folder alone** (a sweep may be using it); `deleteAll` removes
    it. Leftovers from a killed process are cleared at startup (`ScratchSpace.removeLeftovers`).
- **Downloads hand over each page as it arrives** and get it back on the encoder's thread, re-encoded or kept
  (even after an unexpected failure, or it would never reach its chapter), to move it into the chapter's folder
  at once. `ImagePostProcessor.Run` wraps the fetch loop and `close()` waits for the rest. It must close on
  **every** exit (try-with-resources), or an encoder could still be writing while staging is discarded.
- **Compression never runs inside a transaction** (seconds to minutes per page, one SQLite writer).
  `ChapterImageService` saves, compresses, then calls `ChapterService.rescanImages` on another bean so its
  `@Transactional` applies. The sweep commits per slice.
- **An upload compresses only the files just uploaded** — re-encoding existing pages would lose quality
  each time. The per-chapter "Compress images" button and the library sweep redo existing pages.
- **Binaries are resolved per platform**, bundled (`bin/win/…`, `bin/linux/…`, `app.image-compression.bin-dir`)
  or from `PATH` (a Settings option). The layouts differ (ImageMagick is a folder on Windows, one AppImage
  on Linux) — that is what `ImageToolLocator` is for. Nothing is cached, so a changed setting or a newly
  added binary works without restart. A missing `PATH` tool surfaces as a failed process start, which
  keeps the original.
- **`cjxl` is `INPUT OUTPUT [OPTIONS]`, `avifenc` is `[OPTIONS] INPUT OUTPUT`** — so `ImageEncoder` builds
  the command line, not the caller. **A mode's arguments are passed through unchanged**: the JPEG switches
  are part of the mode, not added to the command line. `ImageCompressionModeService.save` appends the missing
  ones to a user mode, and the built-in modes name them in `image-compression-modes.properties`.
  `--lossless_jpeg=1` at quality 100 keeps a JPEG lossless; below 100 `=0` makes cjxl decode and re-encode it,
  since cjxl otherwise transcodes every JPEG losslessly whatever quality is asked for.
  `--allow_jpeg_reconstruction=0` stops storing the metadata that only rebuilds the source JPEG byte for byte,
  which nothing in the app does. An AVIF user mode gets `--jobs 1` the same way unless it names `--jobs`/`-j`:
  the pool already runs one encoder per processor, and avifenc's own threads would slip past the CPU cap.
- **Its own thread pool** (`ImageCompressionConfig`), sized to the machine: long CPU-bound tasks must not
  take threads from anything latency-sensitive. **Settings caps how much of the processor it uses**
  (`image.compression.cpu-percent`, default 100%): a resizable semaphore in `ImageCompressionExecutor`
  limits the tasks running at once, so a lowered percentage also holds back pages already queued.
  `app.image-compression.threads` is the pool's 100% size (0 = one per processor).

### Image compression rules (`ImageCompressionRuleService`, `/compression-rules`)
A rule names metadata values and a mode. A download queued **"By rules"** (`download_queue.compression_mode` holds
`BuiltInCompressionMode.RULES_KEY`) gets its mode from the rules: every subscription row, and a paste that picks it.
Linked from Manage → Image Compression and from the Subscriptions page; the Guide's Image compression rules section
explains them.
- **"By rules" is no mode.** Only a queue row stores it; `resolve` treats it as nothing (the pipeline asks the rules
  first); Settings never offers it, because **Settings' mode is the fallback** when no rule matches.
- **The decision**: a rule matches when the chapter carries **every** value it names; one naming none matches every
  gallery (a default at a high priority number). Only the matching rules with the lowest priority number count;
  among them the **best quality** wins, the older rule on a tie (never the order rows come in), and upgrading is
  allowed when **any** of them allows it. No match: Settings' mode, no upgrade. A rule whose mode was deleted applies
  None, as every key that no longer resolves.
- **Quality** (`image_compression_mode.quality`; the built-ins' in `image-compression-modes.properties`, None a
  constant 0): 0 is the best, like a priority. None and Lossless are 0, so a Lossless chapter is never upgraded to
  None, for the reason it is not offered a re-download. A mode's quality is the user's judgement;
  V7 gave existing modes 1, a new one's default.
- **Decided after the import, from the chapter** (`ChapterDownloadService` step 5): its metadata are what the
  metadata rules and canonical names made of the source's, so a rule names what the library calls a value. The
  row keeps `RULES`: nothing rewrites it, so `requestChanged` sees no change and a retry decides again.
- **Conditions are ids**, one join table per kind (`image_compression_rule_<kind>`,
  `MetadataType.getCompressionRuleJoinTable`), both directions indexed. A rename keeps a rule; a merge moves its
  conditions onto the target (`MetadataService.reassignRuleConditions`), one condition fewer for a rule that named
  both. **`condition_count` is what a chapter must match, not a cache of the rows**: removing a value takes its
  condition along by the cascade but leaves the count, so "artist X and tag Y" never quietly becomes "artist X"
  (and decides galleries the user never named); the rule matches nothing and its page says so. **Never recompute
  the count from the rows.** A merge lowers it only by the duplicate it drops.
- **A decision is one native query, pinned** (`cross join`, `INDEXED BY` on V7's `(meta_id, rule_id)` indexes):
  from the chapter's links to the rules naming each value, so it costs what the rules naming its values cost, not
  what all rules cost (10,000 rules: well under a millisecond with one per artist, 6 ms when all share a tag).
  Unpinned, statistics skewed by a value many rules name made SQLite scan the rules' conditions (up to 15 ms).
- **The rules page is paginated and filters by a value**: a rule per favourite artist runs into thousands. A page's
  conditions load in one query per kind, their names in one per kind.
- **A typed name the library lacks is added** (`MetadataService.add`, refusing a ruled-out name or a pipe), so a
  rule can name an artist before any of their galleries is downloaded. One refused row saves nothing: the
  transaction rolls back the values the others added.

#### Upgrades
- **An upgrade downloads a finished chapter's pages again in a strictly better mode**
  (`ImageCompressionRuleService.plan`: the new mode's quality below the recorded one's; null recorded = original
  pages, which nothing beats; a mode since deleted counts as the worst). A "By rules" row takes the rules' answer; a
  row with a mode picked by hand its own `download_queue.allow_upgrade`, the Download page's checkbox (hidden for
  "By rules", and never stored on such a row). A `PENDING` chapter is never upgraded: it fills its gaps in the
  decided mode, as a resumed download does.
- **It is the lossless re-download's replacement, in the mode the plan picked** (see "Image compression"). An automatic upgrade
  that finds no canonically named page to replace finishes quietly with a log line; failing would fill the Failed
  list with something nobody asked for by hand.
- **Who queues one**: a subscription listing a gallery `IN_LIBRARY` (`wantsUpgrade`, from the stored mode and
  metadata, asking the rules only about compressed pages), a paste "By rules" or with the checkbox, and "Download
  all favourites" with those choices. Everywhere else a gallery in the library stays left out.

### Serving JPEG XL to a browser that cannot show it
- **The URL never changes** (`/data/{chapter}/{page}.jxl`); `JxlTranscodeInterceptor` decides per client
  which bytes to send. Rewriting URLs would spread browser-support logic everywhere and break shared links.
- **An interceptor, not a filter**, so it runs after Spring Security — no decoding for unauthenticated
  requests.
- **Support is detected by a cookie, and an unknown client is assumed unable.** `app.js` decodes a tiny JPEG
  XL and records the answer; until then the server sends PNG, which always renders. A Settings dropdown
  (Automatic / Always / Never) overrides it.
- **Decoded copies are cached — required, not an optimization**: a results page asks for up to 36
  thumbnails at once. The cache is `ScratchSpace.transcodeCache()`, pruned oldest-first past
  `transcodeCacheCapBytes()`, and evicted per chapter/page on delete or re-compression. **Housekeeping only
  deletes files shaped like its own entries** at `<root>/<digits>/`, and a chapter folder only once empty,
  because the root sits inside a folder the user chose.
- **Every `.jxl` response carries `Vary: Cookie` + `private`**, decoded or passed through, since one URL has
  two bodies. `Vary` comes from the interceptor; `private` **must** be on the `/data/**` resource
  registration, because the resource handler overwrites `Cache-Control` set by an interceptor. The
  lifetime is **1 hour** (`JxlTranscodeInterceptor.CACHE_TTL`), short because the Settings dropdown changes
  the answer without any request header changing.
  - **An entry is named after the exact source version** — `3.jxl.<mtime>-<size>.png` — and valid if it
    exists; never "newer than the page" (a copied file can keep an older timestamp). Older versions are
    deleted once the current one is cached.
  - **Entries are not synced** (an fsync per decode would slow the hottest read path), so a power cut can
    leave one empty, zeroed or cut short: this cache and ComfyUI's serve only a whole PNG
    (`CacheFolder.isWholePng`).
  - **The decoded variant uses an `ETag` (the entry name) and no `Last-Modified`.** A `Last-Modified` would
    be the decode time, and after switching delivery to Never the resource handler would answer the PNG's
    revalidation with 304 forever. Each variant carries a validator only its own path honours. 304s and
    `HEAD` are answered **without decoding** (`JxlTranscoder.cacheEntry`).
  - **Decodes are bounded and de-duplicated**: one per processor (a semaphore, not the compression pool),
    a request for a version being decoded waits for it, and each decode writes to its own temporary name
    (a shared name let concurrent requests tear the file). Prune skips temporary files younger than any
    tool may run.
- **No decoder is not a failed request**: the `.jxl` is served and the log says why.

### Reader prefetching
The viewer requests the page being read first, **alone**, then **the next pages** (`viewer.pages-ahead`,
default 6) **with the previous page after the first four** (after all of them when fewer) — **one request
in flight**, and the plan is dropped whenever the reader moves. With a ComfyUI workflow a page can take
seconds or minutes of server work, so a queue from an earlier position would sit in front of the page the
user jumped to. A token invalidates the old chain; a stored image in flight finishes, a processed page's
request is **aborted**. **Don't turn this into a queue.** The server applies the same rule.
- **The order is the likelihood of being wanted**: reading on is likeliest, going back one page next.
- **0 prepares only the page on screen**, not even the previous one — for a slow ComfyUI.
- **One setting for every kind of preparing** (JPEG XL decode, ComfyUI run), because it is one plan. The
  plan is sent with every processed-page request, hence the cap of 100.

## Temporary image files (`service/scratch`)
Download staging, compression intermediates, the JPEG XL decode cache and ComfyUI results each have **their
own folder** (`ScratchArea`), resolved by `ScratchSpace`: the Settings value, else automatic. There is **no
property for the folders** — a property fallback would make a cleared field mean "whatever the properties
say", and a bad value there would block every Settings save. `app.storage.*` only steers the automatic
choice. They are separate because they differ: staging only benefits from RAM for a compressed download,
intermediates always do, and the two caches live for weeks and need **their own size cap** each (a quarter
of an automatic RAM disk each), so one cannot prune the other away.
- **Automatic = a RAM disk if usable, else a dot-named folder in the data folder** — except **uncompressed
  staging always stays in the data folder** (gallery-dl's folder), and so does a replacement's, so moving a page
  on is a free atomic rename (whether `ImagePostProcessor.start` gives a run decides).
- **RAM disk detection is Linux-only** (`RamDiskDetector`): only there is it standard, identifiable
  (`tmpfs`) and size-limited. Windows/macOS RAM disks look like NTFS/APFS; the user sets folders by hand.
  `ramfs` is rejected (no limit). Candidates: `/dev/shm`, then `/tmp` (never aged out by
  `systemd-tmpfiles`). Detected once at startup.
  - **The app writes only into its own `hentie-<user>-<hash of data folder>` folder**
    (`ScratchSpace.libraryFolderName`), created `0700`; an existing one is accepted only if it is a real
    directory, **owned by this user** and owner-only — the mounts are world-writable, and root can write
    into another user's `0700` folder. An unresolvable `user.name` disables the RAM disk. Per data folder
    because chapter ids are unique only within one library.
  - **The check runs on every use** (`RamDisk.ensurePrivate`), since `/tmp` can be cleaned while the app
    runs. A missing folder is recreated owner-only; one that cannot be made private sends every area to
    the data folder. It is **one `lstat`**, because every thumbnail asks.
- **Memory is bounded three ways.** (1) A free-space floor (`app.storage.ram-disk-min-free-mb`) checked at
  startup **and at the start of each download/compression run**; below it the run uses the data folder.
  (2) Each cache on an *automatic* RAM disk is capped at a quarter of the mount, whatever its setting says;
  cache location does **not** follow free space (moving it would orphan it). An explicit folder is taken
  at its word. (3) Leftover numbered folders in staging/work roots are deleted at startup
  (`removeLeftovers`) — safe because the worker starts on `ApplicationReadyEvent`. Moving a cache in
  Settings clears its old folder.
- **A folder chosen in Settings is a parent, never the area's root.** The area lives at
  `<chosen>/hentie-<user>-<hash>/<staging|work|transcoded|comfyui>`. Cleanup deletes `<root>/<chapterId>`
  recursively, so rooting at the chosen folder would reach the user's own `D:\2024`, a plain `D:\staging`
  could adopt an existing folder, and without the hash two libraries would clear each other. **The app
  deletes only inside folders it named itself.** Moving the data folder orphans the old folder — the safe
  direction.
- **No delete follows a link** (`ImageService.deleteRecursively`, used by every recursive cleanup). A
  symlink is removed as a link. A **Windows junction** looks like a directory to the JDK, so it is detected
  by its real path differing from its location (the `isOther` flag alone also marks OneDrive folders).
  Don't go back to `Files.walk`.
- **Explicit folders are validated as a set; overlaps are refused**: none may equal the data folder, sit in
  a chapter folder, or overlap another area's root — **including its automatic roots and explicit roots it
  had earlier in this process** (`everyRoot`). **Paths are compared as written and as resolved**
  (`toRealPath`), since symlinks, junctions, `subst` and 8.3 names give one folder several spellings. A
  folder must be creatable and writable; it is created only after the overlap check passes, and a refused
  save removes the empty folders it created. A refused save changes none of the four folders but saves the
  rest of the form, without "Settings saved.". `ScratchSpace.update` is `synchronized`. A bad value at
  **startup** is logged and ignored, so the user can still reach Settings to fix it. Nesting under a
  non-numeric name is harmless.
- A run keeps the folder it started with. **A replaced explicit root stays in `everyRoot` for the rest of
  the process**, so discards still reach pages staged there.

## ComfyUI processing (`service/comfy`)
The viewer can show pages through the user's own ComfyUI workflows. **Viewer-only: nothing in `data/` is
ever written** — a result is a cached derivative. The Guide page's ComfyUI section explains it to the user. **`ComfyUiClient` is the
only class that speaks ComfyUI's protocol; `PageProcessingService` decides what runs when**;
`WorkflowCatalog` lists and checks workflows, `ComfyResultCache` keeps results, `ComfyUiLauncher` owns the
process.
- **Nothing assumes where or how ComfyUI is installed.** Workflows are read through ComfyUI's `/userdata`
  API from a folder of its user directory (default `api_workflows`). The address is a Settings value (blank
  = `app.comfyui.default-url`, which must be valid or startup fails) and may include a path (reverse proxy),
  so request URLs are appended, never resolved. The start script is the user's own, run in its own folder;
  the app never builds a ComfyUI command line.
- **Workflow contract** (`ApiWorkflow`): an *Export (API)* file; Input = node titled "Input", else the only
  Load Image; Output = node titled "Output", else the only Save/Preview Image. Everything else runs as
  exported, **seeds included — which is what makes caching correct**. Only the output's branch runs
  (`partial_execution_targets`). A workflow's **version is the SHA-256 of its file**.
- **Each workflow file is read once per (size, mtime)**; the listing is trusted for 5 s and **kept when
  ComfyUI stops answering**, so cached results are still served. Cache lookups use the (TTL-bound) listing
  so a re-exported workflow never serves old results.
  - **A listing older than 5 s still answers while a background refresh runs** (`WorkflowCatalog.listing`)
    — with ComfyUI down each refresh costs ~2 s on Windows. Only the first listing, the first after
    `invalidate()`, and the one a job runs from (`currentListing`) are waited for.
- **Scheduling mirrors the reader's prefetch rule.** One dispatcher hands ComfyUI one prompt at a time: the
  page being *read* before any *prefetch*, the latest request first, and a job nobody asked about for
  `app.comfyui.abandon-after-millis` is dropped. **Never hand ComfyUI a queue.**
- **A viewer wants only what its latest request asks for** (`PageProcessingService.Asker`). Each viewer
  sends an id and a sequence (`viewer`/`seq`); a request replaces that viewer's earlier interest, a lower
  `seq` changes nothing, and an answer (page or failure) ends the interest in what may *start*. The server
  cannot see a viewer give up, so without this every page turned past would stay wanted and run first.
  Requests without a viewer count per page and are never replaced (tests and scripts rely on this).
  Repeating a request only keeps it wanted.
- **The running page is stopped as soon as nobody wants it** (`PageProcessingService.stopUnwanted`): removed
  from ComfyUI's queue and interrupted, by prompt id. Nobody wants it once every asker has asked for another
  page that needs processing, or left (**`POST /comfyui/leave`**, a beacon on `pagehide` and on picking
  None). Two things do **not** count as moving on:
  - **a cache hit for a page in the asker's `plan`.** Every request carries the plan (the page on screen
    plus what comes next); without it, collecting ready pages would stop and restart the page prefetching
    is for. A plan that no longer includes the running page stops it.
  - **silence.** A sleeping tab still wants its page; silence only keeps pages from *starting*.
  Each job runs on **its own thread**, because stopping is `Thread.interrupt()` and must never reach the
  next job; the dispatcher takes the next job only after that thread ends. **Once the result is in, the job
  is committed and never stopped** (`RunListener.finished`), and any earlier interrupt is cleared — an
  interrupt during the write would fail storing a finished page.
  - **A job's future is completed under the lock, together with `running = false`**, or a dispatcher could
    start the failed job again.
  - **`/interrupt` is sent only when `/queue` lists the prompt as running.** Older ComfyUI versions ignore
    the prompt id and would stop the user's own generation. The prompt is deleted from the queue first, so
    it cannot start after the check.
- **Every processed-page request the reader moved on from is aborted** (`AbortController`), all of them on
  `beforeunload`. A browser has six connections per server; a few page turns with open 15 s polls would
  fill them and block the page on screen.
- **"Show this page as stored" (`s`) is a peek, not a mode**: it swaps the image only, ends on page turn, and
  processing continues. Keys with Ctrl/Alt/Meta are left to the browser.
- **Requests long-poll, never wait for the whole run.** `/comfyui/pages/…` waits at most 20 s, then answers
  202 with progress; the viewer asks again (which also keeps the job wanted). So processed pages are
  *fetched* into object URLs — an `<img>` cannot handle 202, progress or errors. The stored page shows
  meanwhile; only the next page is kept in memory, further pages are warmed server-side (`warm` → 204).
  **The page on screen polls every second** (for the progress line); prefetches let the server hold the
  request. **The first request is answered at once and the second sent straight after**, so "Queued" is
  corrected within a second instead of leaving no line for a second. A failure is kept 10 s for every
  poller, then forgotten so a new request retries.
- **The percent is based on time once the workflow has run before**: node step counts are uneven (upscaler
  tiles). The estimate is elapsed time vs the median and 75th percentile of recent runs (last 5, in memory;
  runs under 1 s are ComfyUI's cache and ignored), shown as "~3-4 s left". Node progress is the fallback
  (first run, or slower than any recent run: "taking longer than usual").
  - **Earlier runs are scaled to the page's pixels** (`Progress.Estimate.of`, `sizeExponent`): time ~
    pixels^k, with k learnt as the **median log-log slope over pairs of runs at least 1.5x apart in
    pixels**, clamped to 0–2 (a median, so one slow run does not skew it). Default k = 1 (right for
    upscalers).
  - **Time comes from the latest 5 runs, k from the last 30**, kept **per workflow version**. The size is
    read from the image header (`ImageSize`, by hand since ImageIO reads neither WebP nor AVIF); an
    unreadable size leaves that run unscaled and out of k.
- **Disk writes are minimized** — the user's explicit requirement. Uploads are named by content, so ComfyUI
  writes a page once for all workflows. The output node becomes `SaveImageWebsocket` when installed
  (checked via `/object_info`, trusted 30 s), else `PreviewImage` (temp folder, never `output/`). Results go
  to the `COMFYUI_RESULTS` scratch area and are sent **`no-store`** so the browser keeps no disk copy. A
  JPEG XL page is sent as the transcode cache's PNG.
- **The result cache key is exactly what a result was made from**: `<page>.<mtime>-<size>.<name
  hash>-<version hash>.png`, valid if it exists. Both caches share `scratch/CacheFolder` housekeeping and
  implement `PageDerivedCache`; every path that deletes or renames pages evicts through
  `ImageService.evictDerived`, so **a new page-derived cache implements the interface**.
- **The launcher starts ComfyUI at startup when enabled, never a second one, and stops only what it
  started.** Skipped when something already answers. A PowerShell script runs through PowerShell,
  anything else directly (`CreateProcess` handles `.bat` quoting correctly, `cmd /c` does not); stdin is
  closed so a trailing `pause` returns; `PYTHONUNBUFFERED` for live output. **Output is always drained**
  (an undrained pipe blocks the child) into the last 200 lines shown on Settings, colour codes stripped —
  the one place a failed start can explain itself, since the app's log carries ComfyUI's output only at
  DEBUG. Stopping kills the **process tree**, listed before killing. The launch is recorded as **pid +
  start time**, and the next start stops a leftover **only if the start time matches** (pids are reused).
  That and autostart run on their own thread so they do not delay other startup listeners.
  - **A start script exiting with 0 while starting is not ComfyUI exiting** — it may start ComfyUI in the
    background. If the address answers → `DETACHED` (nothing to stop it with); no answer by the startup
    timeout → `EXITED`. Until then the state is `STARTING`, so viewers wait and Start does not launch a
    second one.
  - **Nothing the app writes may become the start script** (`ComfyUiLauncher.problemWith`, on save and on
    every start): with login off, anyone on the LAN can upload a "page". A script in the data folder or a
    scratch root (`ScratchSpace.isInAppFolder`, compared as written and resolved) is refused; outside
    Windows the script needs its executable bit (no app-written file has one) and runs directly, never via
    `/bin/sh`.
- **A refused connection costs ~2 s on Windows**, so `ComfyUiClient` remembers a refusal for 3 s; the
  launcher's readiness probe bypasses that.
- **The websocket is closed with the handshake, not aborted** — aborting makes ComfyUI on Windows log a
  `ConnectionResetError` per page into the console shown in Settings.
- **ComfyUI Settings fields are refused one by one**: a bad address, folder, workflow or missing script
  keeps its old value with a reason; the rest are saved, without "Settings saved.".

## CBZ export (`service/export`, `web/ExportController`)
"Export CBZ" on the chapter and series pages saves a CBZ through the browser. The Guide's Exporting CBZ files section
explains it.
- **The browser picks the destination, never the server.** The app is used from phones on the LAN, so a server
  folder would be the wrong machine's. Chromium's `showSaveFilePicker` is called **at the click** (browsers allow it
  only right after one), hence the popup fetches the outline (file names) when it opens; elsewhere a plain
  download.
- **Progress comes from the server** (`ExportProgress`, in memory, keyed by an id the popup sends with the download),
  since a plain download shows the popup nothing, not even why it failed. A refusal is recorded there too. Cancel
  goes there as well: the browser does not end a download it saves itself, and an ended request is noticed only at
  the next write, which may wait minutes for ComfyUI.
- **Streamed into the response, never built in a file first**: a series can be gigabytes. Everything from the
  database is read before the first byte in one read-only transaction, so no connection is held while pages go
  out. **An archive is finished, never closed, and not at all after a failure**: closing writes the central
  directory, so an export cut short would arrive as a valid file missing pages. Refusals that can come before the
  first byte (unknown workflow, a page ComfyUI fails on) are JSON with a message.
- **Only PNG and JPEG go in as they are**; the rest become PNG (JPEG XL through the viewer's decode cache, the rest
  through ImageMagick, first frame). A page that cannot be converted goes in as it is with a log line: one page a
  reader cannot show beats no export. A ComfyUI failure fails the export instead.
- **A workflow export processes each page during the download and writes it at once**, never in a pass ahead of
  it: results waiting in the results cache would be pruned once an export outgrows it, and processed twice. The
  download asks as a prefetch under an `export-<uuid>` asker it leaves at the end or on cancel, so a reader's page
  goes first. **Don't add an export queue or job**: the request is the export. The cost is a download that sends
  nothing while a page is processed (Firefox gives up after 5 idle minutes).
- **Pages are stored entries** (images do not deflate); each is read twice from one open file for the CRC, since a
  cached decode or result may be pruned between two opens. A CBZ inside the series ZIP is deflated at level 0.
- **Entry names sort as reading order** (`001.png`, `<chapter>-<page>` in one series file), and a series exports the
  language picked on its page, as the page shows it. `ComicInfo.xml` is written in the schema's element order with
  only the values that exist.

## Update check (`service/UpdateCheckService`)
A yellow "Update Available" badge beside the logo when GitHub's latest release of `MocchiKon/HenTie-Stash` is
newer than the running version. The Guide's Updates section explains it.
- **Nothing it does may fail the app** — no network, a rate limit, a removed repository, a bad answer or a bug
  here. A failed check logs at DEBUG (an offline machine must not fill its log); a 404 (no release yet, repository
  removed) means no badge. The check catches `Throwable` and runs on a thread of its own; the HTTP client is made
  on first use, so startup never depends on it.
- **Once per start, never periodically**, on a daemon thread, so startup and pages never wait for GitHub; the
  navbar reads the answer kept in memory. A release published while the app runs shows from the next start.
- **Settings → "Check for new versions"** (`updates.check`, seeded by `app.update-check.enabled-default`).
  Turning it off hides the badge at once; turning it on takes effect at the next start.
- **The running version is Maven's** (`build-info` goal → `BuildProperties`), so it is there under
  `spring-boot:run` and in the tests too. Without it nothing is compared and no badge shows.
- A tag that is no version is never newer; a release beats its own `-SNAPSHOT`, other qualifiers are not ordered.
- **The link is the release's `html_url` only if it is an http(s) address**, else the Guide section.
- Off by default in the test profile; `UpdateCheckWebIT` turns it on against a fake.

## Score & status
- **Score is an integer 1–10 end to end** (DB `Short`, form/search `Integer`); the backend only narrows and
  clamps, never scales. The 0.5–5 half-star UI is presentation only: `<select>` values are 1–10 and views
  divide by 2. "Minimum rating" is `score >= minScore`.
- **Favourite is a flag, not a status** (`favourite` on `Chapter` and `Series`, on both forms): a favourite is
  still new, reviewed or updated, and no status change touches the flag. The detail pages' button posts the
  **new value**, never "toggle", so the same click from a second tab changes nothing; `app.js` posts it in place
  (`inPlace` → 204) and flips the button, so the page and a review keep their place. It replaces a badge.
- **"Favourites only" is an included value to search, like a tag** (`OperandKey.FAVOURITE`): its list is
  `ix_<owner>__favourite`, `(favourite, id)`, so the planner probes it, starts from it when it is small
  (`FavouritePredicate`), merges it as a stream when it is broad, and walks it alone by date. It is no row filter:
  favourites are usually few, and a row filter would have the native page walk the whole sort index for them.
- **A favourite artist is a mark on the `artist` row** (the heart in its chip, `ArtistController`, posting the new
  value in place like the favourite button). Search asks for **anything carrying one**, so `favourite_artist` is
  **materialized on `chapter` and `series`** and searched exactly like `favourite` (`OperandKey.FAVOURITE_ARTIST`,
  `ix_<owner>__favourite_artist`, `FavouritePredicate.buildArtist`). Asking the join table instead
  (`id in (select … where artist_id in (favourites))`) would be a union of many ranges with no id order: no stream to
  merge, and a temp B-tree built before the first row.
  - **The flag is kept by SQLite triggers (V9), never by the app**, like the title index: artist links change through
    Hibernate's collections, the native merge and removal, foreign-key cascades and a manual `sqlite3` session, and a
    trigger sees all of them. App-side upkeep would need every one of those paths to remember. The entity columns are
    `insertable = false, updatable = false`; an entity loaded before a change holds the old value, so read the row.
  - **A series follows its effective artists** (`series_effective_artists`), so it agrees with artist search on
    series: an artist override without the favourite leaves the series unflagged.
  - **Each trigger rewrites an owner only when its flag is wrong** (`set x = not x where x <> exists(…)`). A missing
    artist row counts as a possible favourite (`coalesce(…, 1)`): a cascade from an artist's delete removes the link
    after the row is gone. Marking an artist rewrites the flag of each of its chapters and series in the click's
    transaction (`PerformanceIT.benchmarkFavouriteArtists`).
  - **A merge keeps the mark** (`MetadataService.mergeRow`): a favourite merged into another artist makes it one.
  - A new table linking artists to an owner that search filters by favourite artist needs triggers of its own.
- **`status` is required on `Series`** (no "None" in the UI, `@NotNull` on the form). The new-series form
  preselects `REVIEWED`; auto-created series get `NEW`.
- **`UPDATED` is for series only** (`Status.CHAPTER_VALUES` is what chapter forms offer, and `ChapterService`
  stores `NEW` in its place). It marks a reviewed series that a new chapter joined since.
- **A series becoming `REVIEWED` promotes its `NEW` chapters to `REVIEWED`** (`SeriesService`: create, update,
  "Mark as reviewed"), one bulk `UPDATE` on `chapter (series_id, …)`. Only on the change: saving a reviewed
  series again touches no chapter.
- **A `NEW` chapter joining a `REVIEWED` series makes it `UPDATED`**, in `addChapters`/`addChaptersDeferred`, so
  linking by hand and matching alike. A new series is not reviewed yet, so it stays `NEW`. On the series form
  the picked status wins: changing it in the same save that links chapters decides for them; leaving it as it
  was lets them join like anywhere else. **Anything new that links chapters to a series must go through these.**

## Writes and SQLite's lock (`config/WriteGate`)
SQLite has one writer. **No user action may end in a 500 because the write lock was taken**, whoever holds it
(the worker, a sweep, a bulk delete, ANALYZE, a `sqlite3` session): a short wait is invisible, a long one is a
clear "busy, nothing was changed" answer, and background writers wait instead of failing.
- **Every write transaction first takes its turn at the write gate**, a fair lock in the app. Two app writers
  must never meet inside SQLite, where they fail rather than wait: a transaction that reads before it writes
  (every Hibernate one) gets `SQLITE_BUSY` at once, or `SQLITE_BUSY_SNAPSHOT` if another writer committed after
  its first read, and `busy_timeout` helps neither. **Fair**, because SQLite's busy handler polls, so a loop of
  short commits would take the lock back before a waiting request woke up. With the gate a request waits for
  at most one unit of a background loop.
- **Then SQLite's lock, taken by the transaction's first statement**, a write that changes nothing
  (`WriteGateDialect`, the transaction manager's JPA dialect, `TransactionConfig`). `busy_timeout` does help a
  statement that writes first, so the one statement that can meet a writer outside the app is this one, before
  any work; nothing later in the transaction can fail with a lock error. The gate comes before the pooled
  connection, so a waiting writer holds none. Read-only transactions skip both: WAL readers never wait. Not
  xerial's `transaction_mode=IMMEDIATE` (it begins the next transaction right after every commit, so each
  commit would take the lock again, read-only ones too) nor its `explicit_readonly` (upgrades only at the first
  statement, after any file work before it, and leaves `query_only` set on the pooled connection).
- **How long a write waits depends on its thread**; `RequestWritesFilter` marks request threads:
  - **A request's first write waits `app.writes.request-wait-millis`** (10 s), then fails with
    `LibraryBusyException` before anything changed. 10 s is longer than any slice of a loop and shorter than the
    few single transactions that hold the lock longer (below).
  - **After its first turn, a request waits as long as it must**, since it may have changed something: a
    request never stops half-way for waiting. **An action that changes something before its first write
    transaction calls `WriteGate.claimTurn()` first**, so a busy library refuses it while nothing has changed:
    uploads and per-chapter compression (`ChapterImageService`), dividing, the Settings save (password file).
    **Anything new of that kind must claim too**, unless its write can leave the request: ComfyUI start/stop
    writes its launch record on a thread of its own, so a busy library neither refuses nor delays it.
  - **`WriteGate.background(activity, …)` waits as long as it must**: the sweeps, the bulk deletes, merge,
    remove, the title index rebuild, deleting a series with its chapters. They run on request threads, but the
    user started them and watches a spinner. `activity` names them in busy messages and the log.
  - **A thread that serves no request always waits as long as it must, unasked**: the download worker, the
    subscription runner, and anything scheduled need nothing. **Except during shutdown**, which another
    program holding the lock must not stall for good: a write there goes through `WriteGate.withinRequestBudget`
    (ComfyUI's launch record).
  - **`WriteGate.ifFree(…)` does not wait at all**, not even behind a queued writer: for repairs a GET may skip.
- **The rule for background writers** (worker, sweeps, subscriptions): write in **short transactions** (a slice
  of a second or two at most, since a request waiting for the gate waits for one), **never around network or
  disk work that can run before or after**, and **always through
  the transaction manager** (a `@Transactional` method on another bean, or a `TransactionTemplate`). Autocommit
  JDBC would bypass the gate; `TitleSearchIndex` runs its rebuild in a transaction for that reason. Where a
  transaction must cover disk work (the resync's folder scans, `ChapterRemoval.finish`'s folder deletes), the
  slice is small: 100 chapters for the resync, 50 for bulk deletes.
- **Enforced by the transaction manager**: a write joining a read-only transaction is refused
  (`validateExistingTransaction`; it would bypass the gate, and Hibernate would not flush it), and so is a write
  transaction begun inside another on the same thread (`REQUIRES_NEW`): its first statement would wait for the
  lock the suspended one holds. **A begin that fails releases the gate in the manager** (`doBegin`): Spring
  never cleans up a failed begin, and a gate left held would stop every write until a restart. **Never write
  inside a read-only transaction by other means** (native `executeUpdate`, `JdbcTemplate`) — nothing catches
  that.
- **The answer to a refused write** (`GlobalExceptionHandler`): 503 with `Retry-After`, the error page with the
  message and a Go back button, or `{message, retryAfterSeconds}` for a `fetch()` sending
  `Accept: application/json`. `app.js`'s fetch posts (review actions, in-place page delete, chapter number)
  show the message and leave the page as it is. Any lock error or `LibraryBusyException` in a cause chain, under
  any wrapper (error code 5 or 6, `SqliteLocks`; never by exception type, which differs per API), gets the same
  answer, logged at WARN. The handlers match `LibraryBusyException` and `SQLException`, which Spring finds anywhere
  in the cause chain, and rethrow an `SQLException` that is no lock error to its usual handling.
- **The download worker never counts a lock error as a failed attempt**, and retries it without a limit; its
  writes wait anyway, and the next item would fail the same way.
- **Long single holds stay atomic** (1.5M chapters): the title index rebuild (14 s warm, 32 s cold; FTS5
  `rebuild` cannot be sliced, since between slices the triggers would delete rows the index does not hold yet,
  corrupting an external-content index), merging or removing a tag on much of the library (13–30 s), deleting a
  series with thousands of chapters, and an import merging a row its gallery's alias already has (once per alias,
  as long as that row's links take; see "Metadata management"). A request writing meanwhile gets the busy message
  after 10 s. A commit also runs SQLite's automatic checkpoint, which the gate waits for (up to 10 s after such a
  transaction). Holds longer than a request's budget are logged at INFO.
- **`busy_timeout=60000` in the JDBC URL covers what the gate does not**: Flyway and ANALYZE at startup, readers
  during a crash recovery. Each write transaction sets its own for its first statement (the request's remaining
  budget, 0 for `ifFree`, a minute at a time with a log line for background writers) and puts the connection's
  back.

## Caching (Caffeine, `config/CacheConfig`)
⚠️ **`@Cacheable`, `@CacheEvict` and `@Transactional` only work on calls through the bean's proxy — never
on self-invocation.** Each rule below prevents a silently dead cache.
- **A `@Cacheable` read that its own class also calls goes in a separate bean** (`MetadataCatalog`,
  `ImageDirectoryCache`). Don't use self-injection, and never put a cached list method back on
  `MetadataService`.
- **A method reached by self-invocation must not rely on an annotation for correctness.** Evict
  **programmatically** through `SearchCountCache`, which also evicts only on real change.
  `SeriesService.deleteIfEmpty` is called from inside `SeriesService`, so a `@CacheEvict` there would be skipped.
- **Every public entry point that self-invokes a `@Transactional` method must itself be `@Transactional`**,
  so the self-call joins an open transaction.
- **`@Transactional` on `@PostConstruct` never works** (runs on the raw bean, before the proxy exists), and
  a self-injected proxy there is also unproxied.
- `CacheUsageIT` checks every cache in `CacheConfig` is actually **filled** by its owner.

Per cache:
- **`metadata`** — per-type lists for autocomplete, the Manage filter and id→label. Evicted on
  add/rename/remove/merge. **A read cache for the UI, never a source of ids to write**: it can be filled
  inside a transaction that rolls back and name a row that does not exist. Hence `resolveOrCreate` queries
  by name and `MetadataNameFolder` uses `MetadataCatalog.allFresh`.
- **`imageList`** — per-chapter listing, **validated against the directory mtime on every read**, because
  images appear without the app writing them. An unchanged mtime is trusted only once ~2.1 s older than
  the listing (file-time granularity: ~15.6 ms on Windows, 2 s on FAT). Also evicted by the app's own
  writes and by "Rescan images" (which catches pages overwritten in place). Worth it: one `stat` per card
  instead of one `readdir`.
- **`languages`** — distinct chapter languages.
- **`searchCount`** — exact total per search **filter** (page/size/sort not in the key). **Eviction keeps it
  correct**; the 10-minute TTL is only a safety net. Evicted on chapter/series create/update/delete,
  metadata merge/remove, and programmatically when an image-stats resync **actually repairs** something.
- `SettingsService` keeps its own in-memory map.

## Metadata management (`MetadataService`, `dto/MetadataType`)
- **Names are stored in lower case** (`MetadataService.normalize`: trim + lower-case). Lookups fold case
  anyway, so two capitalisations only ever *looked* like two values. **Anything that writes a name must go
  through `MetadataService.canonical`** (or `MetadataService`), which `add`, `rename`, `resolveOrCreate` and the
  rules use.
  - **Tags lose e-hentai's namespaces, for every source** (`canonical`): `female:x` → `x ♀`, `male:x` → `x ♂`,
    and `mixed:`/`other:`/`location:`/`temp:` are dropped, so a tag from e-hentai, chaika, hitomi (gallery-dl
    writes `X ♀`) or typed by hand is one row. Only those namespaces: a colon may belong to a name. It is
    idempotent (an existing symbol is kept). **Not for search needles**: a half-typed `female:ha` must still
    filter.
  - **A name with aliases is the name before the pipe, for every kind but categories** (`canonical`,
    `aliasesOf`): `focalors | lady furina` is stored as `focalors`, and each alias becomes a rewrite rule to it
    (`recordAliases`) on import. It is how e-hentai shows a tag with one of its aliases, and nhentai stores that
    display as the name (beside a plain `focalors` of its own); e-hentai galleries carry the first name only. Only a
    pipe with whitespace on both sides separates, and only between names, so `|||naka|||` stays whole. A name may
    have several aliases.
    - **A typed name may not contain a pipe** (`add` and `rename` refuse any, `PipeInName`): aliases from the
      Manage page would merge rows inside a quick request. A merge with "Add rule" does the same by hand.
    - **Aliases are recorded before the names are resolved**, so a gallery that also names the alias alone gets
      one row. An alias is ruled to wherever its name lands, a rule on the name included; a tag's alias is ruled
      on its plain name, so its versions follow. A rule already on an alias stays (the user's, or an earlier
      alias's). A row the alias already has is **merged in** with the rule, since a ruled-out name has no row.
      Nothing is recorded for a name a rule drops: a block on the alias would outlive the user taking the name back.
    - **Only the sites' aliases are joined.** Names that are not marked as aliases stay apart: e-hentai keeps
      `saber` and `artoria pendragon` as separate tags on purpose, as different versions of one character.
      Joining them is the user's merge.
  - **An imported gendered tag brings its plain tag along** (`resolveOrCreate`, `plainTagOf`): `halo ♀` is
    stored with `halo`, so searching `halo` finds a gallery whether its source tags by gender (e-hentai, chaika,
    hitomi) or not (nhentai). **Stored, not expanded at search time**: one link more per gendered tag keeps every
    searched value one index range, which the plans under "Search" depend on; `halo` as `halo OR halo ♀ OR halo ♂`
    would be a union to build and a distinct count. **Detail pages hide a plain tag beside its version**
    (`plainTagsCoveredBy`), since it says nothing new there; the series page hides it only when every chapter
    carrying it carries a version too, as otherwise its count shows chapters no version does. Edit forms, search
    and autocomplete show both; a version picked by hand on a chapter or series form brings its plain tag too
    (`MetadataService.withPlainTags`), created when an old version-only row lacks it.
  - **A tag is managed through its plain name**, so a version never drifts from the plain tag search finds it by.
    The Manage page lists and picks plain tags only (`recent`, `autocompleteManaged` behind `/manage/options`).
    Rename, merge and remove of `halo` do the same to `halo ♀`/`halo ♂`: `ring` renames them to `ring ♀`/`ring ♂`;
    a merged version goes where an import would now put it (the target's version, which it becomes if missing).
    The new name must be plain, and a rename is checked for every version before anything changes. `add` of a
    gendered tag adds its plain one too. **"Remove ♀/♂"** (`removeGender`) merges both versions into the plain tag.
  - **Name matching is decided in Java, never by the database.** SQLite `lower()` folds ASCII only, while
    `fold` is `Locale.ROOT` full Unicode; matching in SQL would fork `Ärger`/`ärger` into two rows. So
    `findByNames` / `idsOfName` OR a raw-name equality (seeks the UNIQUE index) with the `lower()` predicate
    (for pre-fold rows), then confirm each hit with `fold`.
  - Backfill: Manage → **"Rewrite metadata names"**. **Two spellings are two rows, so folding is a `merge`,
    not a `rename`** — links move across all three join tables and rules follow. It drives
    `MetadataService.mergeSpellings`/`respell`, which work **per row** (a version's spellings are merged in its
    own group, not with its plain tag), groups by canonical name onto **one** survivor (`female:halo` into
    `halo ♀`), records **no rules**, reads uncached, and reports rows a rule blocks as `blocked`.
- **Generic over six kinds via `MetadataType`** (tag, artist, character, parody, group, category: entity, name
  property, FK column, and **four** join tables: `chapter_*`, `series_*` override, `series_effective_*`, and the
  image compression rules' `image_compression_rule_*`).
  **Merge/remove must touch the first three** — the effective one's FK would otherwise block the delete and series
  search would go stale. **A merge moves the rules' conditions too**; a removal leaves them to the cascade, on
  purpose (see "Image compression rules"). After native join-table changes, `em.flush(); em.clear();` before deleting the entity
  row. Both evict `searchCount`.
  - **A new kind reaches further than the services, which loop over `MetadataType`**: its three tables in V1
    and its image compression rule table as in V7 (keys and indexes as under "Invariants"), the `Chapter`/`Series` collections (effective one included), a
    `MetadataLink` projection per owner, the form, `SearchCriteria` (`filterKey`, `hasFilter`, `normalize`),
    both specs and `CompoundSearchQuery`'s switches, `recomputeDerived`, the views' chip groups, the import
    (`GalleryData`, `GalleryImportService`) and the templates. `CategoryIT` checks one kind end to end.
- **A type can hold thousands of items, so the Manage page renders only the most recent**, with a filter box
  that queries. `app.js` rebuilds rename/delete forms client-side, so **anything the template puts in those
  forms must be built there too**: CSRF token, hidden `createRule` field, `long-running` and `blocks-writes`
  classes.
- **Renaming onto a name another item holds is refused** (`NameTaken`) — the columns are UNIQUE and SQLite
  would fail at commit with a useless 500. Checked **first**, on the **normalized** name, ignoring the row
  itself. It is not turned into a merge: that is the Merge form's job, and it cannot be undone.
- **Merging an item into itself is a silent no-op** (a rule there would block the name for ever).

## Metadata rules (`MetadataRuleService`, `entity/MetadataRule`)
Delete, merge and rename fix only existing rows, so the next download would bring the name back. A
**rule** keeps that decision: one row per ruled-out name, written when the section's "Add rule" checkbox
is ticked (default on; clearing it makes a rename a one-off).
- **Only the folded name is stored** (matching is case-insensitive). No `created_date` — rules order by id.
- **Rules match on the NAME and apply in exactly one place**: `MetadataService.resolveOrCreate`, where every
  import turns names into rows. Blocked names are dropped, rewritten ones become the target's id, and the
  result is a **set** (a rewrite can land on a value the gallery already has).
  - **Chapter/series create and edit do NOT run rules** — they take ids the user picked from existing rows.
- **The target is an ID** (null = drop the name), so renaming the target carries the rule along and rules
  are **one hop deep** (no chains, no cycles). Two staleness cases are fixed in `MetadataService`,
  **regardless of the checkbox**: removing a target turns its rules into blocking rules; merging a target
  away retargets them to the survivor. A rule whose target vanished anyway drops the name.
- **A tag's rule covers its versions** (`MetadataService.fatesOf`). A version without a rule of its own is
  dropped with its plain tag, or becomes the target's version (`halo ♀` under `halo → ring` is `ring ♀`, created
  if missing). That version's own rule then applies too; it is the one second lookup, and nothing is followed
  further.
  - **"Remove ♀/♂" rules are on the versions' names** (`halo ♀ → halo`, `halo ♂ → halo`) and belong to the tag:
    a rename moves them to the new names (a one-off rename too), a merge retargets them like any rule, a removal
    turns them into blocks. So the gender stays removed whatever the tag is called.
- **Invariant: a ruled-out name has no row.** Delete/merge/rename free the name they record, and an alias's row is
  merged into its name; `resolveOrCreate` never creates one; `add` and `rename` **refuse** a ruled-out name
  (`RuleConflict`), and a version is ruled out by its plain tag's rule too. Exception: a rule pointing at the row being renamed — the rename proceeds and the
  rule is deleted. A case-only rename records nothing. Recording is an **upsert** on (type, name).
- A refused action **redirects to the section title**, so the message at the top is visible; the message
  names the metadata kind.
- **Removing a rule takes a name back** (the rules page). Rules are only created by delete/merge/rename,
  "Remove ♀/♂" and aliases (see "Metadata management") — no add form. A removed alias rule comes back with the
  next name that has that alias, and a row added under the alias meanwhile is merged in. The page shows each
  target's **current** name. **No rule counts** on the Manage page or tab bar — six queries for a number nothing
  uses.
- **One "Add rule" checkbox per section, not per form** (a checkbox belongs to one form, and one per row
  broke the layout). Each form carries a hidden `createRule` that `app.js` keeps in sync; it renders `true`
  so a browser without JS submits the default, and a request without the field means `false`.
- No `searchCount` eviction — a rule changes no existing row.

## Security
- **Password-only login**: the form sends a fixed hidden `username=user`; the BCrypt hash is in a text file
  next to the app (`app.password-file`), **not** in the DB.
- **There is no default password.** A missing or empty password file means no password, and startup turns
  login off (persisted, logged) — deleting the file is the simple reset, hence its self-describing name. A
  default would have to be shown where a forgetful user finds it, which protects nothing.
- **Login is off on a fresh install and can never be on without a password** (a lockout nothing could
  undo). `SettingsService.setLoginRequired(true)` throws without one; `isLoginRequired()` is false without
  one whatever the setting says. Ticking "Require login" without a password shows password fields; the
  save takes the password from them, or keeps login off and says why, without "Settings saved.". Every
  password form has a repeat field; BCrypt's 72-byte limit is refused, not truncated.
- **The e-hentai account's cookies** (Settings, for exhentai subscriptions and e-hentai downloads) are kept in the
  database like the nhentai API key, checked field by field (they go into a request header and a cookies file), and
  sent only to e-hentai's own hosts: the app's searches follow redirects by hand, never off them, gallery-dl gets
  them in a file scoped to e-hentai's domains, and nothing logs them.
- **Too many wrong passwords in a row shut the app down** (`FailedLoginGuard`, `app.security.max-failed-logins`, 3;
  0 never; a Settings checkbox, on by default). The count is in memory and a login resets it: a restart is what a
  guesser must wait for, and the user's own typos never add up. Counted only while login is required. The login
  page says how many are left. The last attempt is **forwarded** to a page (`/login/shut-down`, public, but shown only
  once the guard tripped): once shutdown starts, no redirect would load.
- `LoginToggleFilter` applies the toggle at runtime by injecting an authenticated token when login is off,
  instead of rebuilding the filter chain. So **Logout** is gated on the `loginRequired` model flag, not on
  `sec:authorize`.
- Always public: `/login`, `/css/**`, `/js/**`, `/images/**`. Everything else, **including `/data/**`**,
  needs auth when login is on. CSRF is on for all forms.

## Images (`config/WebConfig`, `service/Image*`)
- Served from the filesystem by a resource handler (streaming, HTTP range, long cache).
- **`ImageDirectory` reads the disk; `ImageDirectoryCache` remembers a read.** The type a caller injects
  shows whether it may get a remembered answer. Code that needs the disk as it is now injects
  `ImageDirectory`; rendering goes through the cache.
- **A page name from a request reaches the disk only through `ImageDirectory.pageFile`** (delete, JPEG XL
  decode, ComfyUI). One guard for every case (empty name, root-only path, `InvalidPathException`); a name
  containing a folder is refused, not stripped.
- **Pages are the numerically named files** in `data/{chapterId}/`, sorted numerically; the lowest is page
  1 and the card thumbnail. **Non-numeric names (a scraper's `thumbnail.jpg`) are ignored.**
- **A source file next to the encoder output that replaced it is one page** (`3.png` + `3.jxl`;
  `ImageDirectory.partition`), so an interrupted compression cannot double-count `page_num`.
  - **The match is BASE NAME + encoder extension, never page number alone.** `3.jpg` next to `03.jpg` or
    `3.png` are both pages — nothing says which is unwanted, and repairs delete what is superseded.
  - **Encoder output sorts first** (`jxl`/`avif` lead `PAGE_ORDER`), so one pass sees it before its
    sources.
  - **Only explicit repairs delete superseded files** (`ImageDirectory.supersededVariants` →
    `ImageService.removeSupersededPages`, from "Rescan images" and `compressChapter`); otherwise they sit on
    disk while `disk_size` under-reports. Listings, stats scans, grids and the detail self-heal never
    delete.
- **Allowed upload types come from one place** (`ImageDirectory.IMAGE_EXTENSIONS`); the upload input's
  `accept` is derived from it.
- **One upload may carry a whole chapter, so the multipart part count gets no limit of its own**
  (`server.tomcat.max-part-count`): each selected image is one part, and Tomcat's default of 50 rejects the
  upload with 413 before any controller runs. A chapter's 256 MB request limit is the practical bound, and
  `max-swallow-size` matches it so a rejected upload reaches the browser as the 413 page instead of an empty
  response.

## Frontend & CSS (responsiveness is a hard requirement)
Usable from ~360px phones to wide desktops, and **the page body never scrolls horizontally**. Check a
narrow width after any CSS/template change.
- **Every colour is a custom property in `:root`; nothing below that block writes a hex, `rgba()` or colour
  keyword.** So similar things cannot drift apart and a retheme is one block. Names are **semantic**
  (`--danger-bg`, `--chrome-bg`, `--text-on-accent`, `--star`); an alias says so (`--danger: var(--accent)`).
  `--black`/`--white` are the only literal names. A missing colour gets a **new semantic variable**.
  (`transparent`, `currentColor`, `inherit`, `none` are not colours.)
- **Don't size layout with fixed `px`** — use `%`, `rem`, `dvw/vw`, flex/grid, `max-width`, `min()`/`clamp()`.
  `px` is for borders, hairlines, small icons. Card grids use
  `repeat(auto-fill, minmax(clamp(...), 1fr))`.
- **Cap inputs with `max-width`, never a fixed `width`**; don't let an input fill the whole row.
- **`clamp()`/`min()` trap**: a bound larger than the viewport is only safe on **`max-width`**. On `width`,
  `flex-basis` or `min-width` it forces overflow. Hence `.container` is `width: 100%` + large `max-width`.
- **Mind the base `input[type=text]` specificity `(0,1,1)`**: a single-class selector like `.token-input`
  loses to it. Qualify past it (`.token-field input.token-input`), and use `align-items: center` on wrapping
  flex rows mixing controls of different heights.
- Flex children holding text need `min-width: 0` to shrink.
- **Controls that only make sense together go in a non-wrapping wrapper** (`.btn-pair`), because a wrapping
  row can break between any two children. Render it only when it has a child (an empty flex item still
  takes a `gap`). **Merely adjacent buttons use `.btn-row`** — `.btn-pair`'s `nowrap` pushes the page
  sideways on a phone.
- **Long titles without spaces are real**: titles and captions use `overflow-wrap: anywhere;
  word-break: break-word`, their flex parents `min-width: 0`. Test with a 250+ character title.
- **Chapter-number inputs use `step="any"`** (numbers are `main + sub/100`, dated issues `year.month`), or
  native validation blocks the whole series form. The rendered `value` must use a period, never a locale
  comma, and at least two decimals when there are any (`ChapterNumber.format`: part 10 is `2.10`, never `2.1`).
  **The server accepts plain digits only** (`ChapterNumber.problem`; any number of them, with any number of
  decimals), on the form and the inline Update alike: binding to a number would also take `NaN`, `Infinity`,
  `-3` and `1e3`. A number a double cannot hold exactly is refused, never saved rounded.
- **The detail `<h1>` prints `titleFull` in three spans** (`dto/TitleParts`): the pretty title in the middle,
  the bracket decoration muted around it; nothing is muted if the pretty title is not contained. **The spans
  stay on one source line without whitespace** — Thymeleaf would render a newline as a space.
- **A field that belongs to some values of a select carries `data-shown-for`** (space-separated values; the select
  has `data-shows`): `app.js` hides it while another is chosen. Hidden, never disabled, so it is still sent and a
  switch back finds it as it was; without JavaScript everything shows. The subscription form hides gallery-dl's
  choices and the other sites' help that way. Those choices are one fragment (`components :: galleryDlOptions`),
  shared with the Download page.
- **A form whose POST works through the whole library has `class="long-running"`** (library maintenance,
  metadata merge/remove, delete-series-with-chapters). `app.js` adds a spinner, disables the button on the
  **next tick** (a disabled control is not submitted) and adds a `role="status"` note that **the app stays
  usable in another tab** — true for reads, which never wait, and for writes, which wait for one slice at
  most (see "Writes and SQLite's lock"). A form that is **one** long write (merge, remove, rebuild the title
  index, delete a series with its chapters) also has `blocks-writes`, so the note says a change saved
  meanwhile waits for it and may be refused. No background job, progress bar or polling. The listener is
  registered **after** `confirm-delete` and returns on `e.defaultPrevented`.
  - **In a form whose other buttons are quick, the class goes on the one long submit button** ("Download all
    favourites" beside "Queue downloads"), and the spinner and note follow it. `data-busy-note` on the
    button or form replaces the note where the wait has another cause than the library's size.
- `:root`/`body` set `color-scheme: dark` so native controls render light-on-dark.
- **Card captions expand over the cards below** (absolute position, higher `z-index`), so the full title
  shows without changing card height. Touch-hold and focus trigger it; `title` is the fallback.
- **The image viewer centers with the `margin: auto` flex trick** in all `ViewMode`s: centered when smaller,
  top-left and scrollable when larger, avoiding the `align-items: center` + `overflow` clipping bug.

## Chapter create / edit
Manage → Chapters offers **Download** (many links, one per line), **Add manually**, **Subscriptions**,
**View download queue**.
- `titleFull` and `language` are **required** on manual create; a blank or unknown language is a field
  error, never defaulted. The value is stored via `LanguageService.canonical`, because language is searched
  by exact value. **Anything new that writes a language must canonicalize.**
- **A blank `title` is derived from `titleFull` minus bracket decoration, keeping the numbering**
  (`Comic Hero 2024-06 [Digital]` → `Comic Hero 2024-06`). Clearing it on edit re-derives it.
- `chapterNum` is not set on create (series-only). `uploadDate` is today on create, never editable.
  `nativeTitle` is nullable without fallback. `status` defaults to `NEW`.
- **A chapter linked by hand is numbered from its title**: Add to series, "Create series from this chapter",
  Link chapters and "Add chapter by id" all use `SeriesService.attachChapters`, which gives a chapter
  without a number the one `TitleKey` reads from its title (`Comic Hero 3` → 3). A number the chapter
  already has is kept.
- `ChapterController` id routes are `{id:\d+}` so `/chapter/new`, `/download`, `/queue` never parse as ids.
- **Deleting a page on the edit page removes its thumbnail in place** (`app.js`, `page-delete` forms), so
  the scroll position stays. The request carries `inPlace`; only a **204** counts as done (a redirect may be
  an expired login). Anything else falls back to a plain post, which (like no-JS) redirects to `#page-<n>`.
- **Library maintenance** holds the five whole-library repairs (page counts & sizes, title search index,
  lower-case metadata names, match chapters, compress images), each a `long-running` form.

## Dividing a chapter (`service/ChapterDivisionService`)
**"Divide into separate chapters"** turns a compilation into one chapter per part: the user marks the first
page of each inner chapter, each mark starts a part up to the next mark, and pages before the first mark
stay. One submit creates all parts.
- **Marks, not a page selection** — one pass instead of one round per chapter. So a part is always
  contiguous and the part that stays is always the leading run.
- **Parts are created through `ChapterService.create`** from the original's form: language, native title,
  rating and all metadata are copied; the title is the typed one; the **status is the one picked on the
  page** (preselected with the original's); **matching decides the series**. The gallery id is **not**
  copied (unique), so a part is `NONE` to the pipeline. `uploadDate` is today (`DATE` sorts by id). A part
  without a posted title (no JS) gets the original's; a blank one is refused.
- **Remaining pages are never renamed; a part's pages are numbered from 1.** For a downloaded chapter the
  names are the source's page numbers, which a lossless re-download relies on. `ImageService.movePages`
  never overwrites; it numbers after what the target holds.
- **Refused before anything changes** (`refusal`, also shown before the form): a `PENDING` download (a
  re-queue would fetch the moved pages again), a **waiting** queue row (a lossless re-download works out
  its pages at start), and an unknown language. Moves run under the **compression run lock**, refused if
  taken, so no encoder writes output back into the old folder. Superseded sources are removed first.
- **Part by part, every page always in exactly one chapter.** Per part: create and **commit** the chapter
  (its folder is named by id), move pages, sync stats. `movePages` renames atomically and moves pages back
  if one fails, so a part gets all its pages or none; the division then deletes that part's chapter (unless
  pages it could not move back are in it), stops and reports. The original's stats and compression label
  are synced **in a `finally`**; its new title is applied **only once every part was made**. After a crash,
  the detail page heals page counts.
- **Moves retry briefly on a file held open** (Windows sharing violation): djxl opens a page without
  `FILE_SHARE_DELETE` while the interceptor decodes it, and the divide page shows every page as a thumbnail.
- **The compression label follows the files**: a part holding `.jxl`/`.avif` takes the original's mode; the
  original loses its mode once no encoder output remains.
- **The form names pages by file name, never position** (a position may mean another page after an edit; a
  missing name is refused). Titles bind as a map keyed the same way (`titles[31.jpg]`), so each stays with
  its part and a title with commas is not split. A refused post, or a division that stopped part-way,
  re-renders the page with marks and titles. Unmarking hides a divider and **disables** its input, so
  re-marking restores the typed title and only real parts send one.
- **Nothing joins chapters back**, so the submit asks first, naming each part's pages, title and status.

## Input length / DB constraints
- **SQLite does not enforce `VARCHAR(n)`.** The guard is client `maxlength="255"` **and** server
  `@Size(max = 255)` on every `String` form field. `SQLSTATE 22001` handling stays only as a safety net for
  another engine.
- **The one duplicate-checked unique value is `gallery_id`**, checked **before save** and thrown as
  `DuplicateValueException(field, msg)` for a per-field error. `web/GlobalExceptionHandler` turns any
  remaining `DataIntegrityViolationException` into a friendly error page.
- **Never branch on DB error message text — it is locale-dependent.** `web/SqlStates` keys off **SQLite
  result codes** (its `SQLException` has a null SQLSTATE); base code `19` is split by SQLite's message,
  which is stable English. Standard SQLSTATEs are a secondary net. Column names are safe to match, but the
  echoed INSERT names every column, so prefer the pre-save check.

## Tests
**Integration-first** (`@SpringBootTest`, **file-based SQLite under `./target`**, profile in
`src/test/resources`). Not in-memory: `jdbc:sqlite::memory:` gives each pooled connection its own empty
database, which breaks `SearchService`'s second-connection count. Unit tests only for non-trivial pure
logic. **The schema comes from the real Flyway migrations** — `TestSchemaConfig` wipes and re-migrates
(dropping objects itself, since `flyway.clean()` cannot drop FTS5 shadow tables). Prefer **AssertJ**. Aim
for good coverage.
- ⚠️ **`app.match-auto-link-default=false` in the test profile.** Otherwise every chapter-creating suite
  would pay for matching and reach `addChapters` with the chapter already filed, changing what it tests and
  what `PerformanceIT` measures. Matching suites turn it on themselves. Restore
  `AppProperties.isMatchAutoLinkDefault()`, **not** a literal `true` (the settings cache is shared).
- ⚠️ **Every test context starts with a password and login required** (`TestLogin`). A suite that changes the
  password, deletes the file or turns login off must call `TestLogin.restore()`.
- ⚠️ **`app.security.max-failed-logins=0`**, or a few wrong-password tests across the run would end the test JVM.
  `FailedLoginShutdownIT` sets it again in a context of its own, with `AppShutdown` replaced.
- ⚠️ **`app.storage.ram-disk-candidates=` (empty)**, so Linux machines with tmpfs behave like everywhere else;
  `ScratchSpaceTest` covers the automatic choice with a plain folder. A suite that sets a folder in Settings
  must clear it (`ScratchSpace` is a singleton).
- ⚠️ **`app.download.worker-enabled=false`**, so the live worker does not race the suites. Tests call
  `DownloadWorker.processNext()` — the method the loop calls. The profile points the mock source at a
  fixture each test writes (no binaries in the repo) and zeroes the retry backoff.
- ⚠️ **Image Compression tests use the REAL binaries in `bin/`** (`app.image-compression.bin-dir=./bin`).
  Mocks would only repeat our assumptions about the tools. So a platform missing a tool must skip: each such
  test starts with an assumption naming the tool (Linux has no `cjxl` in `bin/` yet). Fixtures are real
  images made with `ImageIO` (`TestImages`). A suite that changes `bin-dir` or a compression setting **must
  restore it**.
- ⚠️ **`hibernate.hbm2ddl.jdbc_metadata_extraction_strategy=individually`**, because `SchemaMigrationIT` uses
  `ddl-auto=validate` and the default `grouped` strategy fails on the empty column types of FTS5 (shadow)
  tables. Production (`ddl-auto=none`) does not need it — a future `validate`/`update` would.
- Suites that create metadata through repositories **clear the `metadata` cache in `@BeforeEach`**.
- ⚠️ **`app.download.nhentai.base-url=http://127.0.0.1:1`, every nhentai limit off** — no suite reaches
  nhentai or waits out its rate limits. nhentai suites run against **`FakeNhentai`** (JDK `HttpServer`; it is
  its own image server, so every request is visible) and **must restore `base-url` and the API key**.
  `RequestPacerTest` covers the pacing. `app.download.page-retry-backoff-millis=0`, so failure tests do not
  sleep.
- ⚠️ **`app.gallery-dl.command` starts `FakeGalleryDl`** (a `main` in the test classes, run by this JVM's
  `java`), so no suite starts the real gallery-dl or reaches a site through it. It behaves as the fixture a
  suite writes says (`FakeGalleryDl.set`: pages, failures, exit status, stderr, `-j` output, per host) and
  records every call's arguments (`FakeGalleryDl.calls`) and the cookies file it got (`cookiesOfCall`). A suite
  calls `FakeGalleryDl.reset()` first.
- ⚠️ **`app.download.ehentai.api-url` and `app.download.chaika.base-url` point nowhere, unpaced** — suites point
  them at a fake API and **`FakeChaika`** (which answers byte ranges and records them) and restore them. A
  suite that starts e-hentai's cooldown clears it (`EhentaiDownloader.clearCooldown`). Which account exhentai last
  accepted is remembered too, so a test that needs `LoginAccepted` uses a member id no other test uses.
- ⚠️ **`app.subscriptions.enabled=false`**, so no runner races the suites; they call
  `SubscriptionRunner.runNext()`, and a failed step may be tried again at once (`retry-after-failure-seconds=0`).
  The search limits are off, and **e-hentai's search addresses point nowhere**: suites point them at
  **`FakeEhentai`** (`next=<gid>` as the site pages, a ban mode, an exhentai that wants the account's cookie) and
  **`FakeNhentai`**'s search (a list that may change before every search; `uploaded:` read as nhentai reads it,
  against the real clock, since the JDK's server always sends its own `Date` header). A runner suite commits every step, so it is not `@Transactional`, removes what it made, and
  restores the addresses, limits, Settings' e-hentai account and the cooldown. Upload times there sit half an hour
  off the whole hours, or a gallery would be on the filter's edge.
- ⚠️ **A suite that commits image compression rules deletes them** (`ImageCompressionRuleRepository.deleteAll()`):
  a leftover rule without conditions decides every download "By rules" in the suites after it.
- **`*E2E` suites talk to the real sites and run only with `-Pe2e`** (the profile replaces surefire's includes),
  so the default build passes offline and never touches a site. One sets the real configuration back for itself
  (`NhentaiDownloadE2E` copies `new NhentaiProperties()` over the test profile's) and restores it afterwards.
  They assert everything they read, so an edit on the site fails them; the expectations then follow the site.
- ⚠️ **`app.comfyui.default-url=http://127.0.0.1:1`** — nothing answers there, so no suite reaches a real
  ComfyUI on the developer's machine. ComfyUI suites run against **`FakeComfyUi`** (HTTP API and websocket on
  raw sockets; the JDK `HttpServer` cannot upgrade to websocket). A suite pointing Settings at a fake **must
  reset the address, folder and default workflow**, and call **`PageProcessingService.forgetAll()` before closing
  the fake**: the service is shared, and a page a test left wanted runs in the next test, against its fake and
  page files, and answers that test from the cache. `ComfyUiLiveIT` is opt-in (`-Dcomfyui.live=true`,
  optionally `-Dcomfyui.live.url/.workflow/.script`).
- ⚠️ **`app.writes.request-wait-millis=300`**, so the busy tests (`WriteGateIT`, `BusyLibraryWebIT`,
  `DownloadWriteGateIT`) run fast. **A `@Transactional` test holds the write gate and SQLite's lock for the whole
  test**, so a contention test must not be one: its holders are other threads (`GateHolder`) and connections
  (`SqliteLockHolder`), and it removes what it committed.

## Shutdown
- **Nothing may depend on a graceful stop.** Task Manager's End task, a power cut, or closing the console
  window (Windows kills the process a few seconds later) run no `@PreDestroy`, so every path must survive
  being killed at any point: SQLite transactions, committed slices, the download queue row, staging.
- **The graceful stops are Ctrl+C in the console and Settings → Shut down.** Requests get a minute
  (`spring.lifecycle.timeout-per-shutdown-phase`), the subscription runner 5 s (interrupted: a step has nothing
  half-done outside its one transaction), then the download worker 10 s (see "Chapter downloading").
- **Shut down runs `SpringApplication.exit` on its own non-daemon thread, a second after answering**
  (`AppShutdown`). Closing the context waits for running requests, so on the request thread it would wait
  for itself. The server takes no new request once shutdown starts, so the browser needs that second to
  fetch the page's stylesheet, and the endpoint answers with a page, not a redirect. `ShutdownWebIT`
  replaces the bean: the real one would end the test JVM.

## Packaging
- `spring-boot-maven-plugin` builds the fat jar (`finalName=HenTie`). The **`windows-exe` profile**
  (active on Windows) wraps it into `HenTie.exe` with Launch4j. It is a **console** program
  (`headerType=console`), so its window shows the log and Ctrl+C in it stops the app gracefully.
- **The exe runs without an installed Java**: the same profile `jlink`s a runtime into `target/jre` (~50 MB)
  from the JDK running Maven, and Launch4j looks in `jre\` beside the exe first, then for an installed Java
  21+. Launch4j cannot embed it, so **`jre/` ships next to the exe**, like `bin/`. `start.bat` prefers it too.
  **The module list is `jre.modules` in the POM**: what `jdeps` finds in the fat jar, plus modules only
  loaded by name at runtime, which `jdeps` cannot see. A new dependency may need a module added, or it fails
  only on a machine without Java (`NoClassDefFoundError` for a `java.*`/`jdk.*` class).
- **The exe icon is built from `static/images/logo.svg` at package time**, never committed, so it cannot
  drift from the logo. `src/tools/IconGen.java` runs as a single-file program from antrun, with JSVG only on
  that plugin's classpath (not in the app). Sizes under 96 px zoom in on the head, in frames anchored at the
  drawing's top-left: a logo laid out differently needs new frames. It lives in `src/tools/`, not
  `src/build/`: `.gitignore`'s NetBeans `build/` rule would hide it.
- **Release zips** (`packageForRelease` profile, `src/assembly/`): **windows** = exe + `jre/` + `bin/win`, no
  Java needed; **all-platforms** = jar + `start.bat` + `start.sh` + all of `bin/`, needs Java 21+. The
  Windows one is built only on Windows (`release.skipWindowsZip`), and the profile is declared after
  `windows-exe` so it zips after the exe and runtime exist. **The all-platforms descriptor sets `start.sh`'s
  LF endings and the `0755` modes** rather than trusting the checkout: a Windows checkout has neither.
- **`bin/` ships next to the jar, not inside it** — tens of MB of platform executables, resolved at runtime
  (`app.image-compression.bin-dir` and `app.gallery-dl.bin-dir`, default `./bin`). Without it the app still runs
  and compression keeps originals (logged); "use the … installed on this system" is the alternative.
- **gallery-dl is the unmodified standalone release from Codeberg** (`bin/win/gallery-dl.exe`,
  `bin/linux/gallery-dl.bin`, checked against the release's `SHA256SUMS`), kept under its upstream name because
  its `-U` replaces itself in place. **It is GPL-2.0, so `gallery-dl-LICENSE.txt` and `gallery-dl-SOURCE.txt`
  (the release's source) ship beside each copy.** The Windows exe needs the Microsoft Visual C++
  Redistributable; without it the start fails with a message saying so. There is no macOS build.
- **Logging is Logback** (`logback-spring.xml`): Boot's console plus `logs/hentie.log` beside `db/` and `data/`,
  rolled daily and at 10 MB, uncompressed, **capped at 10 days and 100 MB**, since the app runs unattended and a failing loop
  would fill the disk. `logging.*` properties override it. Tests read `logback-test.xml` (console only), so a
  test run writes no `logs/` into the repository.
- `BrowserLauncher` opens the browser on `ApplicationReadyEvent` (not when headless or
  `app.open-browser=false`). `start.bat` is the no-tooling Windows launcher.
- **MapStruct and Lombok are both in `maven-compiler-plugin`'s `annotationProcessorPaths`** (`lombok`,
  `mapstruct-processor`, `lombok-mapstruct-binding`) — keep that order, or MapStruct won't see Lombok's
  accessors.
