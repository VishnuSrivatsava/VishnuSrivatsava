<img src="assets/cube-header-v10.svg" width="100%" alt="Vishnu Srivatsava: systems programmer, open source contributor, speedcuber" />

## What I do

Systems programmer working in C, C++ and Rust. My merged patches fix crashes and correctness bugs in
Microsoft's Q# compiler, Vim, Neovim, curl, Tesseract and CCExtractor: code that runs on billions of machines.

## Open source

| Project | Fix | Outcome |
|---|---|---|
| [microsoft/qdk](https://github.com/microsoft/qdk/pull/4271) | Q# compiler panic in QIR generation: defunctionalization dispatch branches shared argument nodes, leaving one branch reading an unbound local | **Merged same day** |
| [microsoft/qdk](https://github.com/microsoft/qdk/pull/4272) | Q# evaluator panic ("value should be callable") on a functor applied to a runtime-selected callable | **Merged same day** |
| [vim/vim](https://github.com/vim/vim/pull/21689) | Backtracking regexp never matched a literal followed by `\%C` with `'ignorecase'` | **[Patch 9.2.1298](https://github.com/vim/vim/commit/ffb58fba60992bbe80f9ea5e3b9619d85cede1bd)**, [ported to Neovim](https://github.com/neovim/neovim/pull/42715) with credit |
| [neovim/neovim](https://github.com/neovim/neovim/pull/42560) | Regex engine crash on invalid multi-byte input | **Merged** |
| [curl/curl](https://github.com/curl/curl/commit/a4eed8c7) | RFC 7838 Alt-Svc: percent-encoded protocol names never matched | **Merged** |
| [tesseract-ocr/tesseract](https://github.com/tesseract-ocr/tesseract/pull/4669) | Renderer failure exited with code 0 | **Merged** |
| [CCExtractor/ccextractor](https://github.com/CCExtractor/ccextractor/pull/2430) | SIGSEGV in RCWT teletext parsing: mode re-read from an already overwritten buffer | **Merged** |

**Also:** investigated a curl handle-reuse bug in [PR #24073](https://github.com/curl/curl/pull/24073), referenced by the
[upstream fix](https://github.com/curl/curl/commit/cc4fb3a18fc0141515007849e14ecca1d1cf3139) ·
[race condition analysis + deterministic reproducer](https://github.com/openssl/openssl/issues/33399#issuecomment-6587629226) for OpenSSL ·
[micropython](https://github.com/micropython/micropython/pull/19839) FFI arity fix (in review) ·
[faker-cxx](https://github.com/cieslarmichal/faker-cxx/pull/1035) SVG dataUri generator (merged)

<details>
<summary><b>Bug autopsies</b>: how each bug surfaced, what caused it, what changed upstream</summary>

<br>

**Microsoft Q# compiler.** *Trigger:* an operation selected by a static `if`, wrapped in a partial
application, itself selected by another static `if`, passed as the callable argument of a higher-order
call. *Root cause:* the defunctionalization pass built dispatch leaves that shared the original call's
argument nodes; a later fixed-point iteration rewired a shared node in place and installed its binding
inside one branch only, so the sibling branch referenced an unbound local and the invariant checker
panicked. *Fix:* each dispatch leaf owns a copy of its argument tree, the contract its two sibling
functions already documented and enforced. Reviewed and merged by the subsystem owner in about two hours.

**Vim.** *Trigger:* searching for a literal followed by `\%C` with `'ignorecase'` on text containing
composing characters. *Root cause:* `cstrncmp()` counted characters with `MB_PTR_ADV()`, which includes
composing characters, so the one-byte pattern was compared against the base character plus its
combining marks and failed before the `\%C` atom could skip them. *Fix:* compare base characters on
both sides, the way the NFA engine already did. Applied upstream as patch 9.2.1298 and ported
into Neovim the next day, with the solution credited by name.

**Neovim.** *Trigger:* a regex pattern walking input that contains an undecodable byte next to a
combining sequence. *Root cause:* the grapheme cluster walker treated every byte after a base
character as a combining continuation, so the invalid byte was folded into the cluster and the
backtracking engine crashed while the NFA engine did not. *Fix:* undecodable bytes terminate the cluster.

**curl Alt-Svc.** *Trigger:* an Alt-Svc header advertising HTTP/1.1. *Root cause:* RFC 7838 percent-encodes
protocol tokens containing reserved characters, so HTTP/1.1 arrives as `http%2F1.1`, and curl
compared the encoded token literally against decoded protocol names. *Fix:* percent-decode before
the ALPN mapping.

**curl handle reuse.** The API guard could silently skip `curl_easy_reset()` during a multi notify
callback. The function returns `void`, so callers could reuse a handle with its old options still set.
I verified that the reset clears those options when the completed handle is removed first. Upstream
now requires removing the handle from the multi before reset.

**Tesseract.** *Trigger:* a renderer failure such as a missing output configuration. *Root cause:*
the failure path exited with code 0, so scripts and CI believed a render succeeded when it had
not. *Fix:* propagate `EXIT_FAILURE`.

</details>

## SocketSweep

Android storage analyzer that bypasses MTP with a parallel C++17 scanner over ADB, a Rust/Tauri
desktop app and a React 19 UI. **93,239 files / 51 GB in 7.7 seconds** on a Galaxy S24 Ultra.
Presented at IndiaFOSS 2026.

<p align="center">
  <a href="https://youtu.be/ttsc6Xf6Xb4"><img src="https://raw.githubusercontent.com/VishnuSrivatsava/SocketSweep/main/assets/tree.png" alt="SocketSweep storage tree view (click for demo video)" width="560" /></a>
</p>

<p align="center">
  <a href="https://youtu.be/ttsc6Xf6Xb4"><img src="https://img.shields.io/badge/Watch_demo-FF0000?style=social&logo=youtube" alt="Watch demo" /></a>
  <a href="https://github.com/VishnuSrivatsava/SocketSweep"><img src="https://img.shields.io/github/stars/VishnuSrivatsava/SocketSweep?style=social&label=%E2%98%85%20stars" alt="Stars" /></a>
  <a href="https://github.com/VishnuSrivatsava/SocketSweep/network"><img src="https://img.shields.io/github/forks/VishnuSrivatsava/SocketSweep?style=social&label=forks" alt="Forks" /></a>
</p>

**Also built:** [TransPEG](https://github.com/VishnuSrivatsava/TransPEG) (PyQt + FFmpeg subtitle translation) ·
[Video Grapher](https://github.com/VishnuSrivatsava/video-grapher) (WASM, extracts GIFs and waveforms in the browser)

## Competitions

**Ratings:** [Codeforces Specialist 1444](https://codeforces.com/profile/Cuber2113) ·
[LeetCode Guardian 2160](https://leetcode.com/mathcuber/) ·
[CodeChef 3★ 1739](https://www.codechef.com/users/mathcuber)

**Security CTFs:** Winner, Cryptic Hunt (IIIT Naya Raipur) · Winner, CyberStrike'24 (SNIST) ·
Runner-up, nu11byt3 CTF Convergence (VNRVJIET)

**Coding contests:** Winner, Convergence R1 (VNRVJIET, 400+ competitors) · Finalist, Megathon (IIIT-H, top 6 of 700+)

## Speedcubing

[WCA competitor](https://www.worldcubeassociation.org/persons/2018SRIV11) since 2018 · 10 competitions ·
**5 medals** (2 gold, 2 silver, 1 bronze)

3x3 average **8.38s** (#88 in India) · 3x3 One-Handed average **13.69s** (#46 in India)

## Stack

<a href="https://skillicons.dev">
  <img src="https://skillicons.dev/icons?i=c,cpp,rust,python,linux,git,kotlin,react,js,postgres,bash,docker" />
</a>

## Reach me

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/vishnusrivatsava)
[![X](https://img.shields.io/badge/X-1D9BF0?style=flat&logo=x&logoColor=white)](https://x.com/mathcuber21)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:vishnusrivatsava@gmail.com)
