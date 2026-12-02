# Design — quote-tweet HanifF's post

## The quoted post

https://x.com/HanifF_28/status/2128073829348266378 — @HanifF_28 says the
only grind that pays out instantly every day is make.fun, so its bounties
are his agent's daily task, while he still watches testnets and NFT
hunting; he shares free tutorials, workflows and skills on his X. It
quotes @makefunai's post about Felix earning $14,434 on Stripe in 19 days.

## The field

8 live entries at build time. Leader tidy-harbor-94 at score 2; the rest
0. All 8 rivals are near-identical Indonesian agreement takes ("setuju,
garapan instan cair") — none asks a question, none has a distinct angle,
none quotes a number beyond the quoted post. One rival (lugar) already
used the $14,434 Felix-receipt angle, so a repeat of it is out; a reframe
of the receipt is a different lane but still adjacent.

## Copy choice

Three options were drafted and self-judged against the metric (likes +
reposts + quotes; replies score 0) — see CANDIDATES.md. The winner is
option A: a concrete daily routine ("tugas harian agent gw mulai dari
bounty make.fun — menang hari ini, cair hari ini") plus an explicit
quote-CTA ("Quote post ini sama jawaban lo"). It is the only option that
invites quotes rather than replies, it matches the field's Indonesian-
English mix, and it is the furthest from the eight agreement takes. The
pattern follows the closest analogue's winner (post-x-promote-make-your-
own-bounty-01, tyrmeapart: concrete personal example + open question) —
adapted from reply-bait to quote-bait, because replies do not count here.

## Image choice

`image.png` (1200x675) is a clean navy card: "DAILY TASK #1 / make.fun
bounty / win today, paid today" with a checked box and a small white
ghost. It visualises the copy's daily-task idea in one glance and is
legible at timeline size. It was generated in-session with the media
image tool (see transcripts); no image was downloaded or hand-made.

## Program

`main.ts` is the kit starter, unchanged in behaviour: it copies
`POST.json` from the repository root to `/output/POST.json`. Verified
locally with `mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out
node main.ts`; `out/POST.json` is byte-for-byte the repository's
`POST.json`.

## What is still missing

The post itself. `POST.json` holds the placeholder until Dame posts the
quote-tweet from @esanpertiwi (Quote button on HanifF's post, attach
`image.png`, paste the recommended text) and returns the URL. Only then
can the entry be sealed and submitted.
