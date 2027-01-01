# Agent notes

- **Before you change anything, read the [framework goals](https://github.com/jtrefry/rattle-framework/blob/main/docs/goals.md) and [how the libraries fit together](https://github.com/jtrefry/rattle-framework/blob/main/docs/dependencies.md).** If a change works against them, stop and raise it.
- Follow the [rules for every library](https://github.com/jtrefry/rattle-framework/blob/main/AGENTS.md).
- Its one job: refuse callers that ask too often. Anything else belongs in another library.
- It may be built on `axum-core`, and nothing else. Only the example and the tests may use `axum`.
- Never believe a header that a caller could have written. Memory stays bounded, however many addresses call.
- A limiter allows the number of calls that the app asked for. The contract of `Limiter::new` says what one call costs.
- The arithmetic is in `src/pace.rt`, and its contracts say when a caller waits and for how long. Keep it there, without a clock or a lock, so that it can be proved.
- `README.md` shows `examples/hello.rt`. CI fails if they differ.
- A change is done when `bazel test //...` passes on Linux.
