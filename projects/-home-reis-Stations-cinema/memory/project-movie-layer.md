---
name: project-movie-layer
description: "Movie/TMDB layer — DB-backed (TmdbMovie) read model + cron ingest, mirroring the velox movie pattern"
metadata: 
  node_type: memory
  type: project
  originSessionId: e186d972-5622-4a16-8be4-e97890cba234
---

## Shift: TMDB movies are now DB-backed (like velox)
The `/app/movie` flow was refactored from reading TMDB live to reading the DB (`TmdbMovie` table), populated by a cron — same shape as the velox movie/screening flow (cron writes, routes read). See [[project-architecture]], [[project-velox-layer]].

## `TmdbMovie` model (prisma) — aligned to `IMovie`
Columns mirror `IMovie` types (the earlier schema had String id/runtime/userRating + non-null director — all fixed): `id Int @id`, `title`, `poster`, `trailer String?`, `cast Json`, `director String?`, `genre String`, `runtime Int`, `ageRating String? @map(age_rating)`, `userRating Float @map(user_rating)`, `popularity Float`, `releaseDate DateTime @map(release_date)`, + createdAt/updatedAt. `@@map("tmdb_movies")`.
- **`cast` is Json** (deliberate: minor, non-searchable detail — a cast table would be overkill). DBO casts it back to `IMovieCast[]`.
- **`genre` was added to `IMovie`** too (`genre: string`), so it's a first-class entity field (join of TMDB `genres[]` names, e.g. 'Action, Drama').
- **`popularity` is DB-only** (NOT on `IMovie`): an internal ordering column so the listing matches TMDB's popularity order.

## Repository (`IMovieRepository` / `MovieRepository`, `repository/movie/`)
NOT velox — this is the no-integration movie repo (the mis-named `VeloxMovie*` scaffold under `repository/movie/` was renamed to `Movie*`). PrismaService-based.
- `findMany({ fromDate, toDate }: IMovieRepositoryFindManyInput)` → `IMovie[]`: `where releaseDate between`, `orderBy popularity desc`. (ISO-string dates; Prisma accepts them for DateTime filters.)
- `findOne(id: number)` → `IMovieDetails | null`.
- `upsertMany(movies: IMovieRepositoryUpsertInput[])` → one `$transaction` of `upsert` by id (idempotent cron refresh). `IMovieRepositoryUpsertInput = IMovie & { popularity }`. `_toRow` maps `cast` → `IPrisma.InputJsonValue`.
- **`MovieDBO`** (`dbo/MovieDBO.ts`) maps a row → `IMovieDetails`; only non-trivial field is `cast as IMovieCast[]`. Row typed via `IMovieDb` (= `Omit<IMovie,'cast'> & { cast: unknown }`).

## Use case (`MovieUseCase`, global) — reads DB, releasePhase preserved
Now injects `MovieRepository` (+ `DateUtil`); no longer `TmdbIntegration`. The **releasePhase system is unchanged** — it resolves a phase to a date window and queries the repo:
- `nowPlaying`: now-45 .. now · `upcoming`: now+1 .. now+30 (was inverted +30..+1, user fixed) · `premieres`: lastSunday .. nextSunday.
- `findMany`: resolve window → `repo.findMany` → `_formatMovieListing` caps to first 8 with a poster → `IMovieListing[]` ({id,title,poster}).
- `findOne`: `repo.findOne` → `NotFoundException` if null.
- `upsertMany`: delegates to repo (used by the cron; cron → UC → repo boundary).
- The TMDB→domain mapping (old `_formatMovieDetails`, placeholder `releaseDate: new Date()`) was **removed from the UC** — it lives in the cron now.

## Cron (`MovieCron`, `scheduler/movie/`) — TMDB ingest
`updateDatabase()`: `TmdbIntegration.findMany(window -45..+30)` (one window covers all 3 read phases) → for each listing `TmdbIntegration.findOne(id)` via `pLimit(2)` → `_formatMovie(listing, details)` → `MovieUseCase.upsertMany`. Mirrors `VeloxScreeningCron`.
- `_formatMovie` (TMDB→`IMovie`+popularity): director = crew `job==='director'` ?? null; cast = first 5 of `credits.cast` (image = `profilePath ?? DEFAULT_CAST_IMAGE`); ageRating = BR `releaseDates` certification ?? null; trailer = `videos.results[0]?.key ?? null`; **genre** = `genres.map(name).join(', ')`; **popularity** from the LISTING; **releaseDate** = `new Date(listing.releaseDate)`. **Poster-less movies are skipped** (poster is required).

## `TmdbIntegration.findMany` — now paginated
Fetches the first `MAX_SEARCH_PAGES = 2` `/discover` pages (~20 each → ~40 movies), stopping early via `total_pages`; flattens. `_searchMoviesEndpoint(input, page)` injects `&page=${page}` (was hardcoded `page=1`). NOTE: the `dateQuery` has a suspicious `$&release_date.gte=...` (leading `$`) — preserved as-is (pre-existing; possible typo to verify).

## Scheduling (`CronModule`)
`CronModule` imports `VeloxCronModule` + `MovieCronModule` (providers) and exposes `static startCron()`: returns `ScheduleModule.forRoot()` when `process.env.SANDBOX !== 'true'`, else returns `CronModule` (inert no-op) so the scheduler doesn't run in sandbox. `AppModule` imports both `CronModule` (instantiate providers) and `CronModule.startCron()` (conditionally activate scheduler). **`@Cron(...)` is still COMMENTED in both `MovieCron` and `VeloxScreeningCron`** → nothing fires until uncommented, even with the scheduler active.

## Pending
- **Migration** not run (TmdbMovie type alignment + new `popularity` column) — `prisma migrate dev` (reset fine; cron-populated table).
- `@Cron` commented (choose cadence to activate).
- Coverage still page-limited (2 pages / ~40 movies for the whole -45..+30 window); fuller coverage = more pages or per-phase discover calls.
