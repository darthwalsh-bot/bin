# Tech stack file: `.my-tech-stack.md`
- One file per repo: YAML frontmatter is the data, markdown below it is the blurb, GitHub renders it
- Curated architectural choices + status fields source can't infer; not a copy of `package.json`
- Aggregated locally across repos for queries; no hosted inventory dependency

## Why bother now that AI agents can crawl the stack?
A modern coding agent can derive the full stack manifest of any repo from `README.md` / `package.json` / `pyproject.toml` / `*.csproj` / `Dockerfile` / `*.yml` in seconds. So `.my-tech-stack.md` is a cache of that derivation, plus the parts derivation can't know, read by humans and dashboards.

Use cases:
- A **public-facing rollup** across many repos (status, deprecation dates, owners).
- **Status fields the source can't infer** — `status: maintenance`, `deprecated: 2028-01-01`, billing tier.
- **Cross-repo consistency checks** — "every active repo must declare a CI provider (or pre-commit hooks)".
- **Queries by ancestor** — canonical IDs with the taxonomy (parent links) kept once in `bin`: `firebase-realtime-database -> firebase -> google-cloud`. "Uses Google Cloud", "uses Firebase", and "uses Realtime Database specifically" are all one query, no spelling drift. (RunTheGlobe is Cloud Firestore, not Realtime Database — the distinction is the point.)

Workflow that uses both: keep `.my-tech-stack.md` for the curated/business metadata, and have an agent skill that reviews it against what it finds in the repo so the manifest doesn't go stale. See also [[techstack.current]] for my hand-curated cross-language comparison.

## Schema sketch
Author as a mapping by role. A value is a scalar ID, a list of IDs, or an object when there's a version/note; the exporter normalizes all three to one row per repo/component/role/tech. A tool with two roles (ruff) is listed twice — explicit beats clever. Roles are a schema `enum` (a typo'd role shouldn't silently become a new one); IDs are pattern-checked and validated against the taxonomy.

e.g. `bin/.my-tech-stack.md`:
```yaml
---
schema: 1
status: active
kind: scripts-and-notes
platforms: [windows, macos, linux]
uses:
  language: [powershell, {id: python, version: ">=3.13"}]
  formatter: ruff
  linter: ruff
  package-manager: uv
  test: [pytest, pester]
  toolchain: mise
  ci: github-actions
  dependency-updates: renovate
---
# bin
Scripts for windows / mac / linux, and also documentation for me.
```

Multi-component repos nest one level: `components: {web: {uses: {...}}, functions: {uses: {...}}}`.

Name/schema notes:
- Not StackShare's `techstack.yml`: different schema, so different name (see below).
- `.my-tech-stack.md` is distinctive enough to register a JSON Schema `fileMatch` in SchemaStore later; start with a `$schema` URL. Tradeoff to test: editor schema association is weaker for frontmatter in `.md` than for a plain `.yml`. Fallback is `.my-tech-stack.yml` + a generated `.md`.
- Keep each file to ~5-10 architectural choices plus the non-inferable fields.

## Aggregation
No clones needed: one aliased GraphQL request via `gh` fetched a file blob for all 87 public repos in ~6s (rate-limit cost 1/5000/hr); a missing file returns `null`, and the same query carries `isArchived`, `pushedAt`, and blob `oid` for caching. Run under my own `gh` auth to include private repos. Export JSON + long-format CSV (`repos`, `repo_tech`) for analysis; derived, never hand-edited.

Archived repos don't get unarchived for this: keep an override with the same schema in `bin` under `stack/overrides/`. Repo-local file wins; the exporter warns if both exist, so overrides can't silently diverge.

## e.g. stack for https://github.com/darthwalsh/dotNetBytes
```yaml
---
schema: 1
status: maintenance
kind: web-app
url: https://dotnet.carlwa.com
uses:
  language: [csharp, javascript]
  framework: {id: aspnet-core, version: "10"}
  test: mstest
  packaging: docker
  hosting:
    - {id: fly-io, note: backend}
    - {id: cloudflare-pages, note: frontend}
  ci: appveyor
---
# dotNetBytes
Visual disassembler for .NET assemblies.
```
(The old sketch here had a GCP Function on dotnet6 — long gone. That staleness is the failure mode the agent review is for.)

More demo extractions (status = curated guess):
- RunTheGlobe: alpha; JS + Leaflet, Firebase Auth + Cloud Firestore, Firebase Functions on Node 22, Secret Manager, Strava API; plus an offline MapPainter tool on .NET 5.
- Austerity: dormant; Node + Express + `ws`, vanilla JS, Jasmine, Renovate; Azure hosting is gone.

# StackShare
https://stackshare.io/tech-stack-file (now 404)

Acquired by FOSSA 2024-08-01; Enterprise sunset; no SchemaStore entry for `techstack.yml` — the file format is orphaned. Relaunched Dec 2025 as hosted detection instead: `npx stackshare` scans and publishes to their site, and FOSSA has a hosted "Tech Stack Management" inventory coming. That hosted dependency is what `.my-tech-stack.md` avoids.

- [x] Tried `npx stackshare scan --dry-run --json --all` (v0.0.5, 2026-12-19) on bin / dotNetBytes / RunTheGlobe / Austerity: no login needed for dry-run, JSON out, writes no file. Detection is a seed, not a source of truth — missed PowerShell/ruff/uv in bin, Fly.io/Cloudflare/AppVeyor/MSTest in dotNetBytes, and any Firestore-vs-Realtime-Database distinction in RunTheGlobe; false positives included ASP.NET Core + Netlify Functions in RunTheGlobe and ktlint in dotNetBytes. No markdown rendering and no data-file input either (commands are only `login`/`logout`/`scan`; output is terminal/JSON or a hosted post) — the old GitHub App's `techstack.yml` -> `techstack.md` rendering did not carry over, so `.my-tech-stack.md` frontmatter rendering on GitHub is what avoids building a renderer.
- [x] Installed on three cloudish repos: https://github.com/settings/installations/54196617
- [x] draft email to tell them about 404: https://web.archive.org/web/20240816185658/https://github.com/marketplace/stack-file

### GitHub app not working...?
- [x] Waiting on https://stackshare.io/stack-file-management 🛫 2024-08-27

Sent email to stackshare@fossa.com based on their website Contact us:

---

> Hi Stack Share @ FOSSA,
> 
> I was talking to my sister about wanting a standardized YAML manifest file of which tools each of my github projects uses, and came across [https://stackshare.io/tech-stack-file](https://stackshare.io/tech-stack-file) which sounds like the _perfect_ solution!
> 
> The github app doesn't seem to be working though...?
> 
> I tried installing [https://github.com/apps/stack-file](https://github.com/apps/stack-file) a week ago, and added it to a few github repos, and [https://stackshare.io/stack-file-management](https://stackshare.io/stack-file-management) still shows it is stuck on the first step.  
> 
> `![image.png]()`
> 
> 
> Something is wrong with the demo at [https://stackshare.io/tech-stack-file](https://stackshare.io/tech-stack-file) too.
> 
> I tried running a few different github repos in the section "Get a sample tech stack file for a public GitHub repo", and all gives the same error: "Server error"
> 
> 
> Anyways, I'm quite interested in getting this tool to work, so any support is appreciated!
> 
> Do you have a github repo for the tech-stack-file project with issue tracker or source code? I'm happy to roll my sleeves up and help if that's possible :)
> 
> Thanks,
> Carl Walsh
> 
>   
> PS Some of the links go to the link [https://github.com/marketplace/stack-file](https://github.com/marketplace/stack-file) gives 404 error
> (i.e. go to the very bottom [https://stackshare.io/tech-stack-file](https://stackshare.io/tech-stack-file) where it says "Generated via [Stack File](https://github.com/marketplace/stack-file)")

----

but this email bounced
FROM: mailer-daemon@googlemail.com

> We're writing to let you know that the group you tried to contact (stackshare) may not exist, or you may not have permission to post messages to the group. A few more details on why you weren't able to post:  
>   
>  * You might have spelled or formatted the group name incorrectly.  
>  * The owner of the group may have removed this group.  
>  * You may need to join the group before receiving permission to post.  
>  * This group may not be open to posting.  
>   
> If you have questions related to this or any other Google Group, visit the Help Center at [https://support.google.com/a/fossa.com/bin/topic.py?topic=25838](https://support.google.com/a/fossa.com/bin/topic.py?topic=25838).  
>   
> Thanks,  
>   [fossa.com](http://fossa.com/) admins

### Email not working...?
- [x] pinged them on twitter https://x.com/carlfwalsh/status/1829890127663153469 ✅ 2024-08-31
- [x] Sent them a shorter email without a picture, didn't seem to bounce ✅ 2025-04-26
- [ ] follow up on other support channels?

# PoC
- [ ] PoC take a note of different firebase projects, using whichever API
[Code search results](https://github.com/search?q=org%3Adarthwalsh+firebase+NOT+language%3AJSON+language%3AHTML&type=code&l=HTML)  
[Code search results](https://github.com/search?q=org%3Adarthwalsh+firebase+NOT+language%3AJSON+language%3AJavaScript&type=code&l=JavaScript)  
[Code search results](https://github.com/search?q=org%3Adarthwalsh+firebase+NOT+language%3AJSON+language%3APython&type=code&l=Python)  
[Code search results](https://github.com/search?q=org%3Adarthwalsh+firebase+NOT+language%3AJSON+language%3APowerShell&type=code&l=PowerShell)
