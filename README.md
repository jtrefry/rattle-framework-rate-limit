<p align="center">
  <img src="docs/brand/banner.jpg" width="100%" alt="rattle-rate-limit: Too many calls get a no before your code runs. The picture is of Cinderfall, a red rattlesnake below a volcano.">
</p>

<h1 align="center">rattle-rate-limit</h1>

<p align="center">
  <b>A limit on how often somebody may call your <a href="https://github.com/anthropics/rattle">Rattle</a> server.</b>
</p>

<p align="center">
  <a href="https://github.com/jtrefry/rattle-rate-limit/actions/workflows/test.yml"><img src="https://github.com/jtrefry/rattle-rate-limit/actions/workflows/test.yml/badge.svg?branch=main" alt="Tests"></a>
  <img src="https://img.shields.io/badge/never_panics-proved-12a071" alt="Never panics: proved">
  <img src="https://img.shields.io/badge/status-research_preview-orange" alt="Status: research preview">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
</p>

<p align="center">
  <a href="#an-example">Example</a> · <a href="#what-is-in-it">What is in it</a> · <a href="#who-counts-as-one-caller">Who counts as one caller</a> · <a href="#use-it-in-your-app">Use it</a> · <a href="https://github.com/jtrefry/rattle-framework">The whole family</a>
</p>

One line in the table of routes, and a caller who asks too often gets `429` before any of your code runs.

**Building an app?** Start one level up, where more is done for you: [rattle-web](https://github.com/jtrefry/rattle-web) for websites and web apps, or [rattle-tiny-api](https://github.com/jtrefry/rattle-tiny-api) for JSON APIs. They are frameworks for building with AI, where the compiler checks the work, and this library is one of the parts that you can add.

## An example

```rust
#![dialect(Rust)]
#![never_panics]

use std::process::ExitCode;

use axum::{routes, ServeConfig};
use rate_limit::{HasLimiter, Limiter};

struct App {
    limiter: Limiter,
}

impl HasLimiter for App {
    fn limiter(&self) -> &Limiter {
        &self.limiter
    }
}

fn home() -> &'static str {
    "hello\n"
}

// The checks run in order, before any handler. The first refusal is the answer.
routes! { App, [axum::refuse_cross_site, rate_limit::limit] {
    GET "/" public => home,
} }

fn main() -> ExitCode {
    // Caddy runs on this machine, and says who really called.
    let limiter = Limiter::new(60).proxy([127, 0, 0, 1].into(), "X-Forwarded-For");
    axum::exit(axum::run(App { limiter }, ([127, 0, 0, 1], 8080).into(), ServeConfig::new()))
}
```

The 61st call in a minute gets `429`, with the seconds to wait in `Retry-After`. If a check needs something that your app does not have, such as the limiter here, the app does not compile. CI builds this program on every change, and the compiler proves that it cannot panic.

## What is in it

| Part | What for |
|---|---|
| `Limiter::new(60)` | 60 calls a minute from each address, on average. All 60 may come at once |
| `proxy(address, header)` | Your own proxy, and the header where it says who really called |
| `limit`, `HasLimiter` | The check, for the list in front of the routes, and where it finds the limiter |
| `check(&call)` | The same for a check of your own, such as a stricter limit on signing in |

## Who counts as one caller

- **The address of the connection counts**, and not what a header claims, since anybody can write a header.
- **Behind a proxy, name it with `proxy`.** Every call comes from the proxy's address, so without this all your visitors share one count. The header is believed only when the call comes from that address, and only the last address in it counts, which is the one that the proxy wrote.
- **A whole IPv6 network (a `/64`) counts as one**, since one home or server has all of it.
- **Memory has an end.** It remembers 100,000 callers, in about 4 MB. In a flood from more, the new ones share one count, and those it knows keep their own.

The counts are in the memory of one server. They start again when it does, and two servers count apart.

## Use it in your app

In an app that [rattle-framework](https://github.com/jtrefry/rattle-framework/blob/main/docs/start.md) started, this is all:

```sh
python3 libs/rattle-framework/scripts/app.py add rate-limit
```

In any other, add this to `MODULE.bazel`, and `@rattle_rate_limit//:rate_limit` to the `deps` in `BUILD.bazel`:

```
bazel_dep(name = "rattle_rate_limit")
local_path_override(
    module_name = "rattle_rate_limit",
    path = "../rattle-rate-limit",
)
```

Rattle has no package registry, so an app names the folder of each library it uses. It needs `rattle-base`, `rattle-http`, `rattle-json` and `rattle-axum` the same way.

## See the family in a live game

[![A hiker on a forest path at a coiled golden rattlesnake, with a red ring that shows how far it can bite.](https://raw.githubusercontent.com/jtrefry/rattle-trail/main/docs/images/trail.jpg)](https://rattletrail.com)

**[Play Rattle Trail now](https://rattletrail.com)**, free in your browser. It is a multiplayer 3D game, and the showcase for the whole family. The game does not use this library. The [game's code](https://github.com/jtrefry/rattle-trail) is open too.

## Read this before you ship

- **Rattle is a research preview.** Anthropic says it is not security audited and should not be used in production. The same goes for this library.
- **What is proved:** memory safety, and that no function here can panic, whatever it is given. The rest is tested, not proved. Rattle's [threat model](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md) says what its proofs rest on.
- **Running out of memory** still ends the process.
- **It does not stop a flood that fills your connection.** That takes a service such as Cloudflare, in front of your server.

## The family

This library is one of many small ones, each with one job, so that an app carries only what it uses. It is built on `axum-core`, which is in [rattle-axum](https://github.com/jtrefry/rattle-axum), and nothing else. [rattle-framework](https://github.com/jtrefry/rattle-framework) has [the goals](https://github.com/jtrefry/rattle-framework/blob/main/docs/goals.md), and [how the libraries fit together](https://github.com/jtrefry/rattle-framework/blob/main/docs/dependencies.md).

To work on this library, start with [AGENTS.md](AGENTS.md), and test with `bazel test //...` on x86-64 Linux.

The snake at the top is Cinderfall. It was drawn with the tools of [Rattle Trail](https://github.com/jtrefry/rattle-trail), and is not in the game yet.

MIT License. See [LICENSE](LICENSE). An independent project, not affiliated with Anthropic.
