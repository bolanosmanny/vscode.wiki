# A7: Automated Testing

## What testing revealed about the project

VS Code layers reusable validators in `vs/base`, tunnel services and webviews in `vs/platform`, and UI above them. Its Node runner loads compiled JavaScript from `out`, so source tests must compile first. Validators need no setup; webview port mapping depends on location, mappings, remote authority, and an asynchronous tunnel service. Constructor injection and callbacks let tests supply these without a socket.

I characterized three previously untested components. The object validator copies declared fields, omits absent optional fields, and names invalid fields. The union validator accepts either member or an explicit `undefined` member and reports the final error when none matches. `WebviewPortMappingManager` redirects mapped local URLs, ignores unmapped or non-HTTP URLs, and falls back when tunnel creation returns an error string. Tests assert results and errors, not just execution.

## Defect and smallest fix

Characterizing the fallback led me to `getOrCreateTunnel`: it awaited `openTunnel` but never assigned a successful tunnel to its local variable. The red test showed two requests opening two tunnels, both redirecting to the fallback port, with neither tunnel disposed (`A7-red-failure.txt`). An `else` assignment was the smallest fix; the existing cache and disposal then worked. Refactoring extracted duplicated URL rewriting into one helper without changing tests.

This warrants an upstream report: remote webviews can use the wrong port and leak tunnels. I have not checked for an existing issue.

## Testability findings

`WebviewPortMappingManager` calls only `openTunnel` but depends on the broad `ITunnelService` interface, forcing a partial fake cast. This strains interface segregation and low coupling. A narrow tunnel opener interface with a typed result would also protect against the service's three return shapes. Its location and mapping callbacks are useful seams; its constructor does no I/O. The validators have no external dependency obstacle.

An existing `ChatListWidget` test depended on animation-frame timing after layout height stabilized. This strains protected variations; an injectable render scheduler would help. I added a condition-based wait for its asserted DOM text without changing production behavior.

The sandbox blocked a port test, so I ran full suites outside it. Both Node and Electron unit suites passed against the Green-only fix and after Refactor; the final Electron run had 73,419 passing and 564 pending. Plain `tsc` also emitted duplicate tests under `out/vs/vs`; moving that generated tree out of the runner's search path removed a false module failure.

## Testing Evolution

I ran the **complete Node unit suite** under `c8 --all`, counting all 7,919 compiled core source files under `out/vs` and excluding tests. The baseline used the original compiled code without A7 tests; I restored final output afterward. Both runs passed: 31,870 before and 31,880 after, with 243 pending in each. Reports are under `docs/a7-project-coverage-before` and `docs/a7-project-coverage-after`.

| Full Node suite, all compiled core source | Before | After |
| --- | ---: | ---: |
| Line coverage | 26.99% (610,198 / 2,260,569) | 26.99% (610,269 / 2,260,571) |
| Branch coverage | 84.27% (128,600 / 152,603) | 84.26% (128,544 / 152,545) |

These V8 line and branch percentages include unexecuted core files but exclude built-in extensions and do not measure Electron or browser behavior. Execution does not prove assertions checked results; I trust the explicit tests more than the percentage. The 71 extra covered lines barely move a 2.26-million-line denominator. Electron's built-in coverage command produced an empty report, so I excluded it.
