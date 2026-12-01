# Movie Release Tracker

A site that tracks upcoming US/North America **wide theatrical releases** and archives
the release date plus basic info. Inspired by [schema.org/Movie](https://schema.org/Movie);
JSON-LD output is planned for later.

## Status
Planning complete, no code yet. The site is private for now. Users and public
launch are a later phase.

## Scope
- **In:** US/North America wide releases, using the first day of general theatrical release
- **Out (for now):** previews/early screenings, limited releases, actor lists, public API,
  user accounts

## Fields
`name`, `datePublished` (release date), `genre`, `duration`, `director`, `image`, `url`

Wikipedia's list gives name, date, distributor, and sometimes director. Genre, duration,
and director are meant to come later from Wikidata. Those fields are often missing for unreleased films, so they are nullable.

## Data source decisions
- **Primary source:** Wikipedia's "List of American films of YYYY", fetched through the
  official Wikipedia API (`action=parse`), not scraped.
- **IMDb calendar: rejected.** It sits behind an AWS WAF bot challenge (HTTP 202, empty
  body), and IMDb's terms prohibit scraping. We are not working around it.
- **Possible later move:** IMDb's paid AWS Data Exchange, if the project grows.
- **Not adding for now:** theater-site checks, TMDB.
- **Wide-release detection:** heuristic (major studios/distributors = wide) plus a manual
  override.
- **Archiving:** keep raw fetched payloads and log release-date changes over time.

## Stack (locked in)
- Spring Boot 4.1.x
- Java 25
- PostgreSQL
- **Jsoup**: parse the Wikipedia HTML table (it doesn't expand `rowspan`, so we write that)
- **Spring `RestClient`** to call the API; **Jackson** is handled by Spring automatically
- **Spring JDBC (`JdbcClient`)** with plain SQL instead of JPA, to keep every step visible
- **Flyway** for versioned SQL migrations
- **Docker** to run Postgres locally
- **Thymeleaf** for server-rendered pages (and the JSON-LD block), added after the data pipeline works

## Optional / proposed
- **Caffeine** caching and a **CDN**, added later if traffic or load calls for it
- A **React/Node** frontend, possible later by adding REST endpoints to Spring Boot; not part of the plan now

## Open questions
- Image source: the plan is to host local copies, but the source of the images is undecided.
  Wikipedia's posters are non-free and can't be reused, so this needs an answer before the
  image step. Keep the original URL next to each file.
- Image hosting and any data republishing need revisiting before the site goes public.

## Build order
1. Spring Boot project connects to Postgres (Docker); Flyway creates a `movies` table
2. Fetch the Wikipedia page and save the raw HTML
3. Parse into movie records and print them
4. Insert into Postgres
5. Later: change tracking, daily scheduled job, Wikidata enrichment, wide-release
   heuristic, image download, Thymeleaf site with JSON-LD, monitoring (alert on zero
   parsed results)