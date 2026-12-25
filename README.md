# Hi there, I'm Mark 👋

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Profile-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/marcoroesler/)
[![Website](https://img.shields.io/badge/Website-markgo.dev-4285F4?style=flat-square)](https://markgo.dev)

[<img src="https://api.boot.dev/v1/users/public/c4214263-61b5-40b1-9281-8a452cf6856d/thumbnail" height="150" alt="Boot.dev Stats" >](https://www.boot.dev/u/markrosemaker)
[<img src="https://leetcard.jacoblin.cool/MarkRosemaker?theme=dark" height="150" alt="LeetCode Stats" >](https://leetcode.com/u/MarkRosemaker/)

I write Go. Most of what you'll find here is a toolchain that turns an API, documented or not, into a typed Go client: it records real calls, infers an OpenAPI specification from them, and generates the code and its tests. The [API libraries](#api-libraries-for-go) are what it produces. A robot of my own keeps every repository maintained.

## From real traffic to a typed Go client

| Step | Repository | What it does |
|---|---|---|
| Record | [cassette](https://github.com/MarkRosemaker/cassette) | Records HTTP calls as JSON cassettes and replays them in tests, with credentials masked before anything is written. |
| Infer | [openapi-enrich](https://github.com/MarkRosemaker/openapi-enrich) | Builds up an OpenAPI specification from observed traffic: paths, parameters, bodies, response schemas and string formats. |
| Shape | [openapi-flatten](https://github.com/MarkRosemaker/openapi-flatten), [openapi-compress](https://github.com/MarkRosemaker/openapi-compress), [openapi-merge](https://github.com/MarkRosemaker/openapi-merge) | Names every inline schema, merges the duplicates, and reconciles schemas inferred from separate samples. |
| Edit | [openapi-edit](https://github.com/MarkRosemaker/openapi-edit), [openapi-compare](https://github.com/MarkRosemaker/openapi-compare) | Renames a schema and every `$ref` to it; tells whether two schemas accept the same JSON. |
| Generate | [openapi-codegen](https://github.com/MarkRosemaker/openapi-codegen) | Generates idiomatic Go: types, a typed HTTP client, an `http.Handler` server scaffold, and tests. |

Underneath it all is [openapi](https://github.com/MarkRosemaker/openapi), which parses, validates, formats and writes OpenAPI specifications in Go. For WebSocket APIs, the same idea is growing for AsyncAPI: [asyncapi](https://github.com/MarkRosemaker/asyncapi), [asyncapi-enrich](https://github.com/MarkRosemaker/asyncapi-enrich) and [asyncapi-flatten](https://github.com/MarkRosemaker/asyncapi-flatten).

## API libraries for Go

[go-api-libs](https://github.com/go-api-libs) holds the Go clients that toolchain generates. Each is generated from real requests and responses and tested against them, and each ships its OpenAPI specification on its own, for any language's generator.

[Notion](https://github.com/go-api-libs/notion) ·
[Toggl](https://github.com/go-api-libs/toggl) ·
[Habitica](https://github.com/go-api-libs/habitica) ·
[TMDB](https://github.com/go-api-libs/themoviedb) ·
[PixelLab](https://github.com/go-api-libs/pixellab) ·
[Retro Diffusion](https://github.com/go-api-libs/retrodiffusion) ·
[pkg.go.dev](https://github.com/go-api-libs/go-pkgsite) ·
[RDAP](https://github.com/go-api-libs/rdap) ·
[OpenSky Network](https://github.com/go-api-libs/opensky-network) ·
[GamerPower](https://github.com/go-api-libs/gamerpower) ·
[Free Public APIs](https://github.com/go-api-libs/freepublicapis) ·
[Planomy](https://github.com/go-api-libs/planomy) ·
[BelkaVPN](https://github.com/go-api-libs/belkavpn) ·
[Remote OK](https://github.com/go-api-libs/remote-ok-jobs) ·
[Jobicy](https://github.com/go-api-libs/jobicy)

More are on the way, one API at a time.

## Maintained by a robot

[devtool](https://github.com/MarkRosemaker/devtool) brings every repository here up to a standard and keeps it there. It writes each one's README, Makefile and CI, and updates its dependencies every six hours. It also formats, lints and tests each repository, and commits what changed. Each public repository is held to 80% test coverage. The machinery behind it is [devtool-engine](https://github.com/MarkRosemaker/devtool-engine), and [gorepo](https://github.com/MarkRosemaker/gorepo) and [ghrepo](https://github.com/MarkRosemaker/ghrepo) handle the Go and GitHub side.

## Small Go packages

- [errpath](https://github.com/MarkRosemaker/errpath): error messages that say where in a data structure the problem is, such as `components.schemas["Pet"].allOf[0]: invalid schema`.
- [ordmap](https://github.com/MarkRosemaker/ordmap): a map that keeps its keys in the order they were added, so a JSON file read and written back keeps its order.
- [jsonutil](https://github.com/MarkRosemaker/jsonutil): JSON in the form an API uses, such as dates as Unix time and durations as seconds, for `encoding/json/v2`.
- [yaml](https://github.com/MarkRosemaker/yaml), [json2yaml](https://github.com/MarkRosemaker/json2yaml), [yaml2json](https://github.com/MarkRosemaker/yaml2json): YAML the way `encoding/json/v2` does JSON, keeping key order.
- [sharded](https://github.com/MarkRosemaker/sharded): a concurrent map over 256 shards, so goroutines seldom wait for each other.
- [oauth2local](https://github.com/MarkRosemaker/oauth2local): signs a person in to a service such as Google from a command-line program.
- [fsutil](https://github.com/MarkRosemaker/fsutil), [iowriters](https://github.com/MarkRosemaker/iowriters), [tagjson](https://github.com/MarkRosemaker/tagjson), [logutil](https://github.com/MarkRosemaker/logutil): small helpers for files, writers, struct tags and logging.

And for practice: [my LeetCode solutions](https://github.com/MarkRosemaker/leetcode), each with the problem text and table tests, on [LeetCode's data structures for Go](https://github.com/MarkRosemaker/leetcode-ds).

## About me

- 💼 I'm looking for new opportunities to apply my skills and contribute to impactful projects.
- 💬 Ask me about Go, code generation, OpenAPI, and automating the boring parts of software.

[Get in touch](https://markgo.dev/contact).
