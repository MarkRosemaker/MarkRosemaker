# Hi there, I'm Mark 👋

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Profile-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/marcoroesler/)
[![Website](https://img.shields.io/badge/Website-markgo.dev-4285F4?style=flat-square)](https://markgo.dev)

[<img src="https://api.boot.dev/v1/users/public/c4214263-61b5-40b1-9281-8a452cf6856d/thumbnail" height="150" alt="Boot.dev Stats" >](https://www.boot.dev/u/markrosemaker)
[<img src="https://leetcard.jacoblin.cool/MarkRosemaker?theme=dark" height="150" alt="LeetCode Stats" >](https://leetcode.com/u/MarkRosemaker/)

## About Me

Welcome to my GitHub profile! I'm a Go programmer, dedicated to building high-quality software and contributing to the open-source community. Here, you'll find a collection of my public repositories, showcasing my work and contributions.

💼 I'm looking for new opportunities to apply my skills and contribute to impactful projects: find me on [LinkedIn](https://linkedin.com/in/marcoroesler) or through [my website](https://markgo.dev/contact).

💬 Ask me about Go, software development, and open-source contributions.

## What I'm building

Most of what you'll find here is a toolchain that turns an API, documented or not, into a typed Go client: it records real calls, infers an OpenAPI specification from them, and generates the code and its tests. The [API libraries](#api-libraries-for-go) are what it produces, and a robot of my own keeps all 129 of my repositories maintained, across three GitHub accounts, unattended. All of it is free to use in your own work.

Much of what I build is private, too, such as the Telegram bot that reports each of that robot's runs, and the apps built on these libraries.

## From real traffic to a typed Go client

| | Step | Repository | What it does |
|---|---|---|---|
| | Record | [cassette](https://github.com/MarkRosemaker/cassette) | Records HTTP calls as JSON cassettes and replays them in tests, with credentials masked before anything is written. |
| <a href="https://github.com/MarkRosemaker/openapi-enrich"><img src="https://raw.githubusercontent.com/MarkRosemaker/openapi-enrich/main/openapi-enrich.jpg" width="100" alt="A gopher watching envelopes fly past through binoculars while sketching in a notebook"></a> | Infer | [openapi-enrich](https://github.com/MarkRosemaker/openapi-enrich) | Builds up an OpenAPI specification from observed traffic: paths, parameters, bodies, response schemas and string formats. |
| <a href="https://github.com/MarkRosemaker/openapi-flatten"><img src="https://raw.githubusercontent.com/MarkRosemaker/openapi-flatten/main/openapi-flatten.jpg" width="100" alt="A gopher flattening a stack of nested spec pages with a rolling pin, beside a tidy row of separate named cards"></a> | Name | [openapi-flatten](https://github.com/MarkRosemaker/openapi-flatten) | Gives every inline schema a name of its own. |
| <a href="https://github.com/MarkRosemaker/openapi-compress"><img src="https://raw.githubusercontent.com/MarkRosemaker/openapi-compress/main/openapi-compress.jpg" width="100" alt="A gopher pressing a tall stack of identical boxes down into a single box"></a> | Deduplicate | [openapi-compress](https://github.com/MarkRosemaker/openapi-compress) | Merges the schemas that describe the same thing. |
| <a href="https://github.com/MarkRosemaker/openapi-merge"><img src="https://raw.githubusercontent.com/MarkRosemaker/openapi-merge/main/openapi-merge.jpg" width="100" alt="A gopher clicking two incomplete jigsaw pieces together into one complete piece"></a> | Reconcile | [openapi-merge](https://github.com/MarkRosemaker/openapi-merge) | Joins schemas inferred from separate samples of real data into one. |
| <a href="https://github.com/MarkRosemaker/openapi-edit"><img src="https://raw.githubusercontent.com/MarkRosemaker/openapi-edit/main/openapi-edit.jpg" width="100" alt="A gopher moving one luggage tag while others, connected by strings, swing into alignment"></a> | Edit | [openapi-edit](https://github.com/MarkRosemaker/openapi-edit) | Renames a schema and every `$ref` that points to it. |
| <a href="https://github.com/MarkRosemaker/openapi-compare"><img src="https://raw.githubusercontent.com/MarkRosemaker/openapi-compare/main/openapi-compare.jpg" width="100" alt="A gopher holding up two OpenAPI schemas, checking them against each other"></a> | Compare | [openapi-compare](https://github.com/MarkRosemaker/openapi-compare) | Tells whether two schemas accept the same JSON. |
| <a href="https://github.com/MarkRosemaker/openapi-codegen"><img src="https://raw.githubusercontent.com/MarkRosemaker/openapi-codegen/main/openapi-codegen.jpg" width="100" alt="A gopher cranking a machine that turns a rolled-up scroll into a stack of printed pages"></a> | Generate | [openapi-codegen](https://github.com/MarkRosemaker/openapi-codegen) | Generates idiomatic Go: types, a typed HTTP client, an `http.Handler` server scaffold, and tests. |

To generate a client of your own:

```sh
go get -tool github.com/MarkRosemaker/openapi-codegen/cmd/openapi-codegen
```

Underneath it all is [openapi](https://github.com/MarkRosemaker/openapi), which parses, validates, formats and writes OpenAPI specifications in Go. For WebSocket APIs, the same idea is growing for AsyncAPI: [asyncapi](https://github.com/MarkRosemaker/asyncapi), [asyncapi-enrich](https://github.com/MarkRosemaker/asyncapi-enrich) and [asyncapi-flatten](https://github.com/MarkRosemaker/asyncapi-flatten).

## API libraries for Go

[go-api-libs](https://github.com/go-api-libs) holds the Go clients that toolchain generates, for APIs such as [Notion](https://github.com/go-api-libs/notion), [TMDB](https://github.com/go-api-libs/themoviedb) and [Toggl](https://github.com/go-api-libs/toggl). Where a handwritten client guesses, these know:

- **Typed from real answers.** The types come from what the API actually sent back, not only from what its documentation says, and the recorded calls are replayed in the library's tests.
- **Testable code of your own.** A library comes with a fake of its API, so your tests run against the real client without touching the network.
- **Not only for Go.** Each ships its OpenAPI specification on its own, for any language's generator.

```sh
go get github.com/go-api-libs/notion/pkg/notion
```

## Maintained by a robot

[devtool](https://github.com/MarkRosemaker/devtool) brings every repository here up to a standard and keeps it there. It writes each one's README, Makefile and CI, and updates its dependencies every six hours. It also formats, lints and tests each repository, and commits what changed. Each public repository is held to 80% test coverage. Its machinery is [devtool-engine](https://github.com/MarkRosemaker/devtool-engine), kept apart so that you can build a devtool of your own on it: give it your own tasks, and it applies them to your repositories, testing, committing and pushing what they change. [gorepo](https://github.com/MarkRosemaker/gorepo) and [ghrepo](https://github.com/MarkRosemaker/ghrepo) handle the Go and GitHub side.

## Small Go packages

| | Package | What it does |
|---|---|---|
| <a href="https://github.com/MarkRosemaker/errpath"><img src="https://raw.githubusercontent.com/MarkRosemaker/errpath/master/logo.jpg" width="100" alt="errpath logo: golang gopher determinedly walking through a blue and red maze"></a> | [errpath](https://github.com/MarkRosemaker/errpath) | Error messages that say where in a data structure the problem is, such as `components.schemas["Pet"].allOf[0]: invalid schema`. |
| <a href="https://github.com/MarkRosemaker/ordmap"><img src="https://raw.githubusercontent.com/MarkRosemaker/ordmap/master/logo.jpg" width="100" alt="ordmap logo: a gopher holding a map, surrounded by keys"></a> | [ordmap](https://github.com/MarkRosemaker/ordmap) | A map that keeps its keys in the order they were added, so a JSON file read and written back keeps its order. |
| <a href="https://github.com/MarkRosemaker/jsonutil"><img src="https://raw.githubusercontent.com/MarkRosemaker/jsonutil/master/logo.jpg" width="100" alt="jsonutil logo: cute golang gopher in JSON brackets with gear in the background and text saying v2"></a> | [jsonutil](https://github.com/MarkRosemaker/jsonutil) | JSON in the form an API uses, such as dates as Unix time and durations as seconds, for `encoding/json/v2`. |
| | [sharded](https://github.com/MarkRosemaker/sharded) | A concurrent map over 256 shards, so goroutines seldom wait for each other. |

And [more](https://github.com/MarkRosemaker?tab=repositories), for YAML, files, writers and signing in from the command line.

And for practice: [my LeetCode solutions](https://github.com/MarkRosemaker/leetcode), each with the problem text and table tests, on [LeetCode's data structures for Go](https://github.com/MarkRosemaker/leetcode-ds).

## Get in Touch

[LinkedIn](https://linkedin.com/in/marcoroesler) · [Contact](https://markgo.dev/contact)

Thanks for visiting my profile! Feel free to explore my repositories and get in touch if you'd like to collaborate or learn more about my work.
