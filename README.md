<p align="center">
  <img src="docs/brand/banner.jpg" width="100%" alt="rattle-framework-rate-limit: Stop anyone from sending too many requests. The picture is of Cinderfall, a red rattlesnake below a volcano.">
</p>

<h1 align="center">rattle-framework-rate-limit</h1>

<p align="center">
  <b>Limits how many requests each visitor can send to your <a href="https://github.com/anthropics/rattle">Rattle</a> server.</b>
</p>

<p align="center">
  <a href="https://github.com/jtrefry/rattle-framework-rate-limit/actions/workflows/test.yml"><img src="https://github.com/jtrefry/rattle-framework-rate-limit/actions/workflows/test.yml/badge.svg?branch=main" alt="Tests"></a>
  <img src="https://img.shields.io/badge/never_panics-proved-12a071" alt="Never panics: proved">
  <img src="https://img.shields.io/badge/status-research_preview-orange" alt="Status: research preview">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
</p>

<p align="center">
  <a href="#the-design">The design</a> · <a href="#an-example">Example</a> · <a href="#what-is-included">What is included</a> · <a href="#how-do-i-add-this-library-to-my-app">How do I add this library to my app?</a> · <a href="https://github.com/jtrefry/rattle-framework">All libraries</a>
</p>

## The design

The limiter counts how many requests each address makes. When an address makes too many, it gets a `429 Too Many Requests` response until it slows down.

You add the limiter once, in front of your routes, and it runs before any of your handlers.

**Building an app?** Start with a framework: [rattle-framework-web](https://github.com/jtrefry/rattle-framework-web) for websites, or [rattle-framework-api](https://github.com/jtrefry/rattle-framework-api) for JSON APIs. You can add this library to either one.

## Why it is built this way

Without a limit, one person with a script can guess sign-in codes all day, or keep your server too busy to answer anyone else.

The check runs first so that refusing a request costs almost nothing. It is a separate library because some apps do not need it, for example when a proxy in front of the app already limits requests.

## An example

This program allows 60 requests a minute from each address. It runs behind a proxy, Caddy, that tells it the visitor's real address.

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

The 61st request in a minute gets a `429` response. The `Retry-After` header says how many seconds to wait. If you add the check but forget to add a limiter to your app, the app does not compile. CI builds this program on every change, and the compiler proves that it cannot panic.

## What is included

| Name | What it does |
|---|---|
| `Limiter::new(60)` | Allows 60 requests a minute on average from each address. All 60 can arrive at once |
| `proxy(address, header)` | Tells the limiter about your own proxy, and which header holds the visitor's real address |
| `limit`, `HasLimiter` | The check to put in front of your routes, and the trait that tells it where your limiter is |
| `check(&call)` | Checks one request in your own code, for example to set a stricter limit on sign-in |

## How it counts

- **It uses the address of the connection.** It ignores headers that claim another address, because anyone can write those.
- **If your app is behind a proxy, call `proxy`.** Otherwise every request seems to come from the proxy, and all your visitors share one limit. The limiter believes the header only when the request comes from your proxy's address, and it uses only the last address in the header, which is the one your proxy added.
- **IPv6 addresses are counted by network.** One home or server usually has a whole `/64` network, so all of its addresses share one limit.
- **Memory use is limited.** It remembers up to 100,000 addresses, which takes about 4 MB. If there are more, the new ones share one limit, and the ones it already knows keep their own.
- **Each server counts separately.** The counts are kept in memory, so they start again when the server restarts.

## How do I add this library to my app?

You can add this library in two ways. If you created your app with [rattle-framework](https://github.com/jtrefry/rattle-framework/blob/main/docs/start.md), a script adds the library and any other libraries that it needs. If you set up the app by hand, you clone this library and point Bazel at that folder. The module name is `rattle_framework_rate_limit`. The shared clone and registry instructions are on [Start an app](https://github.com/jtrefry/rattle-framework/blob/main/docs/start.md).

### How do I add it with the script?

Run this command in the app's folder:

```sh
python3 libs/rattle-framework/scripts/app.py add rate-limit
```

The script also adds any other libraries that this one needs.

### How do I add it by hand?

Clone `rattle-framework-rate-limit` next to your app. Then add this to `MODULE.bazel`, and add `@rattle_framework_rate_limit//:rate_limit` to the `deps` in `BUILD.bazel`:

```
bazel_dep(name = "rattle_framework_rate_limit")
local_path_override(
    module_name = "rattle_framework_rate_limit",
    path = "../rattle-framework-rate-limit",
)
```

This library also needs `rattle-framework-base`, `rattle-framework-http`, `rattle-framework-json`, and `rattle-framework-axum`. Add those entries in the same way, so the app can find `rattle_framework_rate_limit` and the libraries it needs. For the rest of the clone steps, and for the community registry, see [Start an app](https://github.com/jtrefry/rattle-framework/blob/main/docs/start.md).

## See it in a real game

[![A hiker on a forest path at a coiled golden rattlesnake, with a red ring that shows how far it can bite.](https://raw.githubusercontent.com/jtrefry/rattle-trail/main/docs/images/trail.jpg)](https://rattletrail.com)

**[Play Rattle Trail now](https://rattletrail.com)**, free in your browser. It is a multiplayer 3D game, and the showcase for the whole family. The game does not use this library. The [game's code](https://github.com/jtrefry/rattle-trail) is open too.

## Before you use it in production

- **Rattle is a research preview.** Anthropic says that it has not been security audited and should not be used in production. The same is true of this library.
- **Know what the proof covers.** The compiler proves that this library is memory safe and can never panic. It also proves that a new limiter spreads the calls evenly over a minute, and how long a caller has to wait: not at all as long as its calls are paid off within a minute, and otherwise for the time that is missing, in whole seconds, rounded up. It does not prove which caller a call is counted for. For that, and for everything else, we use tests to check that the library does the right thing. [Rattle's threat model](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md) explains what the proofs assume.
- **Running out of memory** still stops the program.

## More

This is one of the small libraries that make up [rattle-framework](https://github.com/jtrefry/rattle-framework). Its documentation explains [the goals](https://github.com/jtrefry/rattle-framework/blob/main/docs/goals.md), [how the libraries fit together](https://github.com/jtrefry/rattle-framework/blob/main/docs/dependencies.md), and [every feature you can use today](https://github.com/jtrefry/rattle-framework/blob/main/docs/features.md).

To work on this library, start with [AGENTS.md](AGENTS.md). Run the tests with `bazel test //...` on x86-64 Linux.

The snake at the top is Cinderfall. It was drawn with the tools of [Rattle Trail](https://github.com/jtrefry/rattle-trail), and is not in the game yet.

MIT License. See [LICENSE](LICENSE). An independent project, not affiliated with Anthropic.
