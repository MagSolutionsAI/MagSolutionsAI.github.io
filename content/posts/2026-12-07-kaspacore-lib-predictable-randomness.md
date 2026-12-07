---
title: kaspacore-lib: the npm package generating Kaspa keys an attacker can already predict
description: On 4 December 2026, GitHub reviewed npm's kaspacore-lib as malware — a copy of the real @kaspa/core-lib with its random-number generator replaced by a predictable one. Three days after the review, the registry still serves the malicious version as latest.
date: 2026-12-07
tags: supply chain, npm, case study, malware
---

The real Kaspa JavaScript library is [`@kaspa/core-lib`](https://registry.npmjs.org/@kaspa/core-lib),
maintained under the `aspectron` npm account since February 2021 and now on version 1.6.5,
published 8 April 2023. Its source lives at [`aspectron/kaspa-core-lib`](https://github.com/aspectron/kaspa-core-lib)
on GitHub, and the project's own README still tells you to depend on it this way:

```json
"dependencies": {
    "aspectron/kaspacore-lib": "*"
}
```

That's npm's GitHub-shorthand syntax — install straight from the repo, not the registry — and
the README calls the project "Kaspacore library" throughout. Nowhere does it mention
`@kaspa/core-lib`, the name the package actually publishes under. Someone copying that
dependency block by hand, or an assistant filling it in from context, has an obvious shorter
path available: type `kaspacore-lib` as an ordinary registry dependency instead. It resolves.
It installs cleanly. It is not the same package.

## Two versions, two different jobs

[`kaspacore-lib`](https://www.npmjs.com/package/kaspacore-lib) was created on npm on 17 October 2026. [GitHub's advisory](https://github.com/advisories/GHSA-5g8p-g2fc-x9pr), reviewed on 4 December and credited to the OpenSSF malicious-packages project as MAL-2026-21126, describes two malicious releases:

- **1.0.1** (17 October) is a stub. Five seconds after import, it DNS-resolves a hex-encoded
  fragment of the host's name against a subdomain of `kaspacore-lib.io`, dressed up as a
  "configuration resolver."
- **1.1.1** (18 October, one day later) is the real payload: a copy of `@kaspa/core-lib` 1.6.5
  with `lib/crypto/random.js` swapped out. For requests of 32 bytes or more, it no longer returns
  system randomness — it returns a keyed HMAC-SHA512 of a call counter and the process ID (in a
  browser, of the key, counter and current time instead). `PrivateKey()`, `PrivateKey.fromRandom()`
  and `HDPrivateKey()` all call that function. Anyone who knows the algorithm can recompute the
  bytes it produced, which means they can recompute the private key or HD seed it generated.

A dependency that looks identical to the one you meant to install, generating keys that are only
as secret as the attacker's own arithmetic, is a worse outcome than a package that simply fails
to work.

## Checking what's live right now

The registry's own metadata settles the timeline and the current state:

```
$ curl -s https://registry.npmjs.org/kaspacore-lib | python3 -c "
import json, sys
d = json.load(sys.stdin)
print(d['time'])
print(d['dist-tags'])
"
{'created': '2026-10-17T12:14:52.838Z', 'modified': '2026-10-18T22:50:48.336Z',
 '0.0.0-stage': '2026-10-17T12:14:52.838Z', '0.0.1': '...', '1.0.1': '2026-10-17T13:02:39.650Z',
 '1.0.2': '...', '1.1.1': '2026-10-18T22:50:48.196Z'}
{'latest': '1.1.1'}
```

`latest` still points to the version with the swapped random-number generator. The tarball still
returns HTTP 200. Nothing has been unpublished or deprecated, three days after GitHub's own
advisory database reviewed the package as malware. Package maintenance on `kaspacore-lib` is
listed under a single account, `vabaxaq541@gmail.com` — no relation to `aspect` /
`anton.yemelyanov@gmail.com`, the maintainer of the real `@kaspa/core-lib`.

npm's download API, for the 30 days ending 6 December, gives both packages' install volume in the
same window:

```
$ curl -s https://api.npmjs.org/downloads/point/last-month/kaspacore-lib
{"downloads":546,"start":"2026-11-07","end":"2026-12-06","package":"kaspacore-lib"}
$ curl -s https://api.npmjs.org/downloads/point/last-month/@kaspa/core-lib
{"downloads":758,"start":"2026-11-07","end":"2026-12-06","package":"@kaspa/core-lib"}
```

546 installs of the malicious, unscoped name against 758 of the legitimate, scoped one, in a
window that includes two days after the GitHub review. That count doesn't distinguish people from
CI pipelines, mirrors or scanners re-checking the package — but it shows the name is still being
resolved, not sitting untouched.

## Where this fits on the pull request

Nothing about `kaspacore-lib` depends on a misspelling. It's the exact string the real project's
own documentation puts in front of a reader, minus the scope and minus the GitHub-shorthand
syntax that would have pointed somewhere else entirely. A general-purpose AI reviewer reading a
`package.json` diff has no reason to flag `"kaspacore-lib": "^1.1.1"` — it's syntactically normal,
and nothing about the line itself resolves against the registry or the project it's supposed to
match.

A check that does resolve new dependencies against registry metadata has two independent signals
to act on, neither requiring it to understand what HMAC-SHA512 is doing inside `random.js`: a
package name created 17 October 2026 with no publishing history before that date, and a name that
collides with — but doesn't match — a scoped package already six years old. That's what MagAudit
marks as critical on the pull request, with the file and line where the dependency was added.

## What this doesn't tell you

The advisory and the registry together don't say how many of the 546 recent downloads are real
installs into real projects, or whether any Kaspa keys generated with 1.1.1 were actually used to
move funds. They don't say whether whoever registered `kaspacore-lib` read the `aspectron` README
and picked the name deliberately, or landed on it by coincidence. We read the GHSA advisory in
full and corroborated its timeline and current registry state ourselves; we did not download and
run the package to verify the `random.js` substitution first-hand, and we're relying on GitHub's
review and its OpenSSF credit for that detail.
