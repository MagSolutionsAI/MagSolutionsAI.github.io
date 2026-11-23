---
title: Five scoped packages, one account, version 99.0.1 — a dependency-confusion probe against a namespace it never named
description: Between 21:57 and 22:09 UTC on 21 November 2026, one npm account published six packages under the scope @c1-ease. GitHub reviewed five as malware the next day; all five share one beacon, one destination, and the same inflated version number.
date: 2026-11-23
tags: supply chain, npm, case study, dependency confusion
---

Between 21:57:16 and 22:08:52 UTC on 21 November 2026, an npm account called `ppblpp1`
published six packages, all under the scope `@c1-ease`: `core`, `autoloan`, `card`, `bank`,
`commerce` and `recovery`. The registry's own timestamps show the gap between the first and the
last publish was just under twelve minutes. GitHub's Advisory Database reviewed five of the six as
malware the next day, 22 November —
[`@c1-ease/core`](https://github.com/advisories/GHSA-p7r2-5ppv-hr6g),
[`@c1-ease/autoloan`](https://github.com/advisories/GHSA-v352-9p9c-2wv7),
[`@c1-ease/card`](https://github.com/advisories/GHSA-j5h6-446w-9q9c),
[`@c1-ease/bank`](https://github.com/advisories/GHSA-q599-9j7q-8xf5) and
[`@c1-ease/commerce`](https://github.com/advisories/GHSA-4w4w-phqm-jfpm) — each credited to Amazon
Inspector and to a separate OpenSSF malicious-packages record (MAL-2026-20324 through MAL-2026-20328).

## One scope, five payloads, one placeholder

Every one of the five reviewed advisories describes the same mechanism. A `postinstall` script
runs `node beacon.cjs`; the package's `index.js` also calls the beacon on `require()`, so it fires
again every time something imports the module, not just on install. The beacon collects the
hostname, the install path, the current working directory and the Node.js version, then POSTs that
as JSON to a hardcoded address: `vmi3699893.contaboserver.net:8787`, a Contabo VPS the advisories
say has no declared relationship to the `@c1-ease` name. TLS certificate verification is switched
off (`rejectUnauthorized: false`). Beyond the beacon, each package's main export is a Proxy that
turns every property access into a no-op function, so a build that resolves one of these names
keeps running instead of crashing on a missing export — exactly what you'd want if the goal is to
sit quietly inside someone else's dependency tree rather than announce yourself with a stack trace.

Each advisory calls its package a "compatibility shim" and notes, independently of the others, that
a scope this specific "mimics an internal namespace" and is "consistent with dependency-confusion
... targeting." None of them names the organisation that namespace belongs to, and none links the
five advisories to each other — I'm connecting them here because the registry metadata, not the
advisory text, shows they came from one account in one twelve-minute window.

The sixth package, `@c1-ease/recovery`, has no advisory. Its only published version declares no
`scripts` and no `main` entry, and its description reads simply "Hi, Simple package." Whatever the
account was testing with the other five, this one didn't carry it — or at least hasn't been
reviewed yet.

## The version number that wins

The names alone — `core`, `bank`, `card`, `autoloan`, `commerce` — only matter if something
resolves them ahead of whatever a real `@c1-ease` registry would serve. That's what the version
numbers are for. Four of the five flagged packages ship a release numbered `99.0.1`:

```
$ curl -s https://registry.npmjs.org/@c1-ease%2Fcore | python3 -c "
import json, sys
d = json.load(sys.stdin)
print(d['dist-tags'])
print(sorted(d['versions'].keys()))
"
{'latest': '99.0.1'}
['0.0.0-stage', '0.1.0', '1.0.0', '1.0.1', '1.1.0', '2.0.0', '2.0.1', '3.0.0', '99.0.1']
```

`core`, `autoloan`, `card` and `bank` all run that same sequence: a staging placeholder, then a
climb through ordinary-looking `1.x`, `2.x` and `3.x` releases, then a jump to `99.0.1`. There's no
product reason to go from `3.0.0` to `99.0.1` in one release. There is a dependency-resolution
reason: if a build ever looks for `@c1-ease/core` on the public registry — because the internal
registry is misconfigured, because a CI runner doesn't have the private registry's auth token, or
because the scope was never actually claimed internally — most resolvers will prefer the highest
available version number. A package that can't out-name its target can still out-version it.

`@c1-ease/commerce` breaks the pattern in a way worth noting rather than smoothing over: its five
reviewed versions run `1.0.1` through `3.0.0`, no `99.0.1` among them, and its `latest` tag today
still points at the original `0.0.0-stage` placeholder — a version the advisory doesn't list as
affected at all. An `npm install @c1-ease/commerce` run today, with no version pinned, would not
currently pull a version GitHub has reviewed as malicious. `npm install @c1-ease/core`,
`@c1-ease/autoloan`, `@c1-ease/card` or `@c1-ease/bank` with no version pinned, by contrast, pulls
`99.0.1` — the flagged release — because each of those four still has `latest` pointing there as of
this writing.

## Where this fits on the pull request

Nothing about these names requires an attacker to guess anything a victim typed by accident. The
bet here is different: that somewhere, a real `@c1-ease` namespace exists on a private registry,
and that enough of the organisation's builds reach the public npm registry under some condition —
a contractor's laptop, a cache miss, a misordered `.npmrc` — for the bet to pay off occasionally.
That's a wager a human reviewer skimming a diff has almost no way to catch: `"@c1-ease/core":
"^99.0.1"` in a `package.json` looks like an internal package pin, not a registry address, and
nothing about the line itself says whether that scope is actually configured to resolve privately.

It's a different story once something actually checks the name against the public registry at
pull-request time. A scope that resolves publicly, with a single maintainer account, a handful of
days of history and a version number that jumps from `3.0.0` to `99.0.1` overnight, is exactly the
kind of signal a dependency-age and adoption check exists to raise — which is what MagAudit marks as
critical on the pull request, with the file and the line. Whether that stops the merge depends on
whether the team has made the check required in its own branch protection settings; MagAudit itself
only posts the comment.

## What this doesn't tell you

GitHub's advisories don't name the organisation `@c1-ease` was built to resemble, and neither will
I — the advisories' own authors, with access to whatever Amazon Inspector and OpenSSF reported,
chose not to attribute it, and guessing would be exactly the kind of unverified claim this piece is
trying to avoid. The advisories also don't say whether any build anywhere actually installed one of
these five packages before GitHub's review, whether the beacon ever received a real response, or
who controls the Contabo VPS at the other end. I didn't attempt to resolve or contact that
endpoint. I don't know why `@c1-ease/recovery` — published from the same account, eight minutes
after the first of the other five — has no advisory of its own; it may simply not have been
reviewed yet. And the npm registry's `dist-tags.latest` field, which this piece leans on to say
what `npm install` would fetch today, reflects npm's bookkeeping, not a guarantee about what any
particular project's lockfile, CI cache or mirror would actually resolve.
