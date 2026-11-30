---
title: Nine PyPI packages, one loader campaign, and a trending AI model name with no official package at all
description: On 27 November 2026, GitHub reviewed nine PyPI packages as malware, all tied to one campaign. Four borrow the name of Qwen-TTS, a real Alibaba voice model distributed only through an HTTP API — so a search for a Python package by that name turns up nothing legitimate to compete with.
date: 2026-11-30
tags: supply chain, PyPI, case study, malware
---

On 27 November 2026, GitHub's Advisory Database reviewed nine PyPI packages as malware in one
batch, all tagged to the same campaign, `2026-10-voice-synthesis-profiles`:
[`qwen-tts-cpu`](https://github.com/advisories/GHSA-mw5q-2wh2-m4fr),
[`qwen-tts-runtime`](https://github.com/advisories/GHSA-v3pr-5www-qwjr),
[`qwentts-gradio`](https://github.com/advisories/GHSA-2jf9-97qh-w762),
[`qwenvox-tts-3`](https://github.com/advisories/GHSA-pvmc-r95f-wwf2),
[`toneharbor`](https://github.com/advisories/GHSA-9jhv-h892-28m7),
[`waveferry`](https://github.com/advisories/GHSA-fqhw-94gf-4x2j),
[`audiorig`](https://github.com/advisories/GHSA-9g3g-rj85-86c4),
[`minecho`](https://github.com/advisories/GHSA-xg9c-64hc-v7hh) and
[`speechenvoy`](https://github.com/advisories/GHSA-5q8v-68xm-8jrh).

Every one of the nine advisories uses close to the same sentence: the package is "one of several
similar loader packages" that "download and execute code from a URL" given to them at runtime,
the sample reviewed "does not contain the malicious payload itself," and its intended use is
"unknown." All nine are credited to researcher kam193 via OpenSSF's malicious-packages project,
classified `CWE-506` (Embedded Malicious Code), and marked `MALICIOUS` — meaning, in the
project's own scale, clear intent such as an infostealer, not merely a policy violation.

## A loader that hasn't decided what to load

That phrasing is the interesting part. These aren't typosquats carrying a credential-stealing
payload from the first `pip install`. Each package is a thin wrapper whose job is to fetch a URL
and run whatever comes back — which means the same nine files could have shipped nothing, or
shipped something different to each victim, depending on what the server behind that URL was
told to answer on a given day. A static scan of the package's own source finds an HTTP call, not
a payload, because at review time there wasn't one to find. Version numbers across the nine stay
in the 0.1.0–0.3.0 range, and three of them — `toneharbor`, `waveferry` and `minecho` — had
already shipped a second or third release before anyone flagged the first.

## Two different name strategies, one campaign

Split the nine names and a pattern shows up. Four of them lean on a real, current AI model:
`qwen-tts-cpu`, `qwen-tts-runtime`, `qwentts-gradio` and `qwenvox-tts-3` all reference Qwen-TTS,
Alibaba's text-to-speech model family. The other five — `toneharbor`, `waveferry`, `audiorig`,
`minecho`, `speechenvoy` — don't reference any brand at all; they just sound like what a
voice-synthesis utility would be called.

That split makes sense once you check what a developer actually finds searching for a real
Qwen-TTS package. Alibaba Cloud's own Model Studio documentation describes Qwen3-TTS as an HTTP
API, called with a bearer token against a `SpeechSynthesizer` endpoint — the sample code there
uses the plain `requests` library, not a dedicated SDK. There's no official `pip install
qwen-tts` to compete with. Someone who searches PyPI for a package matching a tool they'd just
read about finds whatever registered that name first, with nothing legitimate to tell them
otherwise. The five brand-free names exist for the developer who isn't searching for Qwen at all,
just for "text to speech python package" in general — same loader, different bait.

## None of the nine resolve any more

We checked all nine directly against PyPI's own JSON API the same way we'd check any dependency
before trusting it:

```
$ for p in qwen-tts-cpu qwen-tts-runtime qwentts-gradio qwenvox-tts-3 toneharbor waveferry audiorig minecho speechenvoy; do
    curl -s -o /dev/null -w "$p: %{http_code}\n" "https://pypi.org/pypi/$p/json"
  done
qwen-tts-cpu: 404
qwen-tts-runtime: 404
qwentts-gradio: 404
qwenvox-tts-3: 404
toneharbor: 404
waveferry: 404
audiorig: 404
minecho: 404
speechenvoy: 404
```

Every one came back 404 as of this week — PyPI has pulled the lot. That's a point in favour of
the reporting pipeline working as intended: once OpenSSF's project flagged the campaign and
GitHub reviewed it, the packages stopped resolving quickly enough that we couldn't even fetch
their metadata a few days later.

## Where this fits on the pull request

None of the nine names are typos of anything; a reviewer scanning a diff for a misspelled import
has nothing to catch here. What a dependency-age and adoption check can see is the same thing
we saw checking the registry ourselves: a handful of versions, no history, added for the first
time. If one of these had made it into a `requirements.txt` the week it was published, that's
what MagAudit's pull-request check is built to flag — it posts a comment on the PR naming the
file and the line, the same way it would for any other newly-published, low-adoption dependency.
It doesn't inspect what a loader fetches at runtime, because at the point a dependency line is
added, there's usually nothing there yet to inspect. Age and adoption are the signal that exists
before any payload does.

## What this doesn't tell you

The advisories don't say what the final payload would have been, who operated the loader
infrastructure, or how many installs any of the nine packages got before being pulled — none of
the pages we read include a download count. We don't know whether all nine share one maintainer
account; the advisories group them by campaign tag, not by publisher identity, and we didn't find
a page that lists the account names. We also don't know if nine is the complete count for this
campaign — GitHub's search doesn't let us query by campaign tag directly, so this is every
package we could confirm by opening individual advisory pages, not a guaranteed total.
