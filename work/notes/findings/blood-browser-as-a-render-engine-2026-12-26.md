---
title: "Blood Browser as a render engine for werust: possible as an out-of-process experiment, not a fit as the native renderer"
date: 2026-12-26
status: open
source: "read of github.com/context-dot-dev/blood-browser @ 4d93131c044feaf53c6225820845b498e67d8993 (source and its own docs) and of the github.com/anomalyco/blood README and FFI docs, retrieved 2026-12-26. Nothing was built or run. Conformance figures are the project's own, measured at its commit 29e1a69b."
---

## Verdict

Do not adopt [Blood Browser](https://github.com/context-dot-dev/blood-browser) as werust's native renderer. If it is tried at all, try it as a child process behind the `Renderer` seam, driven over the Chrome DevTools Protocol (CDP). This is an assessment from reading, not the benchmark decision: that stays with the spec `rust-successor-native-renderer-architecture-benchmark`, where Servo looks like the stronger candidate to test first (a full engine, written in Rust, designed for embedding; Servo was not evaluated here).

## What it is

A headless browser for scraping and automation, MIT licensed, written from scratch in the Blood language: its own HTML, CSS, layout, paint, JavaScript engine and network stack. About 360k lines under `pkg/`, including generated code and the app layer.

Self-reported conformance (`docs/CONFORMANCE.md`): 71.01% of WPT testharness files, 66.63% of WPT reftests, 99.39% of test262, each over its own selection of tests. These are not comparable to our T1 bar, which uses different WPT subsets.

The engine has no authority to open sockets or files. Every request crosses one message channel (`pkg/net/protocol.blood`), which is where a hash-verified content-addressed fetch path could plug in.

## What blocks it

- **Language.** Blood calls itself early pre-alpha, with no backward compatibility before 1.0. Adopting the engine means maintaining patches in it, against the one-language, pure-Rust premise in `CONTEXT.md`.
- **No embedding surface.** No C exports were found in the repo, so there is no view to return as a `ViewHandle`. Blood itself can build C-ABI static and shared libraries that link from Rust, so a layer could be written.
- **No `ipfs://`.** `pkg/netio/exchange.blood` fails requests whose scheme is not HTTP(S), apart from special cases such as `file` and `about`. Cookie, referrer and history rules also special-case HTTP(S). A real `ipfs://` origin therefore probably needs engine patches, and the `ipfs://` trust hook is a qualifying requirement for any backend.
- **Security.** The project says it has had no security audit, its TLS is unaudited, and untrusted pages should not be opened on a machine with secrets. That is a poor fit for a browser carrying an Ethereum provider.
- **Coverage.** No audio or video playback. No native Intel Mac build. Windows is an experimental CLI without the servers. No Android or iOS build was seen.

## How the seam would map onto CDP

All of these commands exist in `pkg/app/cdp_*.blood`; none was exercised.

| `Renderer` seam | CDP |
| --- | --- |
| Provider injection and script messages | `Page.addScriptToEvaluateOnNewDocument`, `Runtime.addBinding` |
| Pointer, key and scroll input | `Input.dispatchMouseEvent`, `Input.dispatchKeyEvent` |
| Serving our own bytes | `Fetch.enable`, `Fetch.fulfillRequest` (not checked for non-HTTP schemes) |
| Live view | `Page.startScreencast`: PNG or JPEG frames at least 33 ms apart, so about 30 fps at most |

The other routes are a fork with C exports linked into werust (high effort, only after a very good spike) and porting parts to Rust (not worth it, since stylo, taffy and parley already cover much of that ground).

## If someone revisits this

A Linux-only spike would settle it: load one HTTPS page and one `ipfs://` page, inject the provider, then check the page's origin, scrolling and input latency. Stop if `ipfs://` cannot get a proper origin without a deep fork.
