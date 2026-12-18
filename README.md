# Hi, I’m Ernest

![Security research](assets/research-header.svg)

I work in security engineering, application security, and threat modeling. On GitHub I share my debugging notes, patches, and side projects. [My website](https://honigmann.ca/)

## Merged contributions — December 2026

**cel-go** · I normalized timestamp strings to UTC so the same instant produces the same output through `string()` and `json.encode()`. Regression tests cover non-UTC offsets and a year boundary. The PR records a passing Go test suite and 2,545 CEL conformance cases. [#1690](https://github.com/cel-expr/cel-go/pull/1690)

**KernelCI dashboard** · I fixed duplicate scheduled checkout summaries by recording deliveries and checking the 12-hour resend window per subscription, rather than per tree. Regression tests cover unsent sibling subscriptions, expired deliveries, legacy path formats and both cron schedules. In my local mail-outbox test, running the scheduled command twice produced one email and one delivery record. [#2258](https://github.com/kernelci/dashboard/pull/2258)

**cmark** · I documented how applications create custom block and inline nodes, what children they accept, and how to wrap inline content in HTML. Updated the C API header and regenerated its manual. [#664](https://github.com/commonmark/cmark/pull/664)

**Bootstrap Table** · I fixed a select-filter crash when formatters return DOM or jQuery objects, and preserved distinct raw values with the same display label. The maintainer verified that the new tests fail without the patch and pass with it (584/584 tests across the full Vitest suite). [#8614](https://github.com/wenzhixin/bootstrap-table/pull/8614)

## Proposed changes

**Flux source-controller** · I proposed a correction to artifact-deletion assertions in five controller test suites. The tests were checking paths containing the `!` absence marker rather than the actual artifact paths. This is a test-only change; the PR reports a passing full test suite in [fork CI](https://github.com/doomfrawen/source-controller/actions/runs/47898072880). [#2257 — open, not merged](https://github.com/fluxcd/source-controller/pull/2257)

**mfoc-hardnested** · I investigated a crash in the low-memory path and submitted a proposed patch with a debugger trace. [Investigation and proposed patch](https://github.com/nfc-tools/mfoc-hardnested/pull/30)

**libnfc** · I submitted changes for Windows/MinGW builds and for reconnecting an ACR122U NFC reader. [Proposed changes](https://github.com/nfc-tools/libnfc/pull/765)

## Personal projects

**Sol Local Control** started with my own smart lamp. When its cloud service shut down, I wrote an Android app to control the brightness and color temperature over Wi-Fi. I documented the protocol so other owners could build their own tools. [Source](https://github.com/doomfrawen/sol-local-control) · [Protocol notes](https://github.com/doomfrawen/sol-local-control/blob/main/docs/PROTOCOL.md) · [Build guide](https://github.com/doomfrawen/sol-local-control/blob/main/docs/BUILDING.md)

**Kakitori** is a Japanese practice app I’m building. You can hear a sound, draw the kana with your finger, and get feedback on stroke order. There are also flashcards and verb drills. [Try Kakitori](https://doomfrawen.github.io/Kakitori/) · [Source](https://github.com/doomfrawen/Kakitori)
