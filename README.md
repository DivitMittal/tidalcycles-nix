<h1 align='center'>tidalcycles-nix</h1>
<div align='center'>
  <p>A standalone Nix flake providing a home-manager module for the <a href="https://tidalcycles.org/">TidalCycles</a> live coding environment.</p>
  <a href='https://github.com/DivitMittal/tidalcycles-nix'>
    <img src='https://img.shields.io/github/repo-size/DivitMittal/tidalcycles-nix?&style=for-the-badge&logo=github'>
  </a>
  <a href='https://github.com/DivitMittal/tidalcycles-nix/blob/master/LICENSE'>
    <img src='https://img.shields.io/static/v1.svg?style=for-the-badge&label=License&message=HONCL--1.0&logo=unlicense'/>
  </a>
</div>

---

<div align='center'>
  <a href="https://github.com/DivitMittal/tidalcycles-nix/actions/workflows/flake-check.yml">
    <img src="https://github.com/DivitMittal/tidalcycles-nix/actions/workflows/flake-check.yml/badge.svg" alt="nix-flake-check"/>
  </a>
  <a href="https://github.com/DivitMittal/tidalcycles-nix/actions/workflows/flake-lock-update.yml">
    <img src="https://github.com/DivitMittal/tidalcycles-nix/actions/workflows/flake-lock-update.yml/badge.svg" alt="flake-lock-update"/>
  </a>
</div>

---

A Home Manager module for the [TidalCycles](https://tidalcycles.org/) signal
chain: Haskell pattern language, OSC transport, SuperCollider synthesis and
SuperDirt sampling, configured as one typed option tree.

```mermaid
flowchart LR
  ed["Neovim · Emacs · VS Code"] --> ghci["GHCi + Tidal<br/>generated boot script"]
  ghci -- "OSC" --> sd["SuperDirt"] --> sc["scsynth"] --> out["JACK · ALSA · CoreAudio"]
  ghci -- "OSC" --> ext["external targets"]
  sd --> midi["MIDI devices"]
```

| Domain | Declared state |
| --- | --- |
| Pattern runtime | Boot profile, orbits, scheduling latency, frame timespan, imports and definitions |
| Synthesis server | Buffers, real-time memory, wire buffers, nodes, bus topology, sample rate, block size |
| Sampling | SuperDirt profile, Quarks, sample packs and directories |
| Control | MIDI devices with per-device latency, and additional OSC targets |
| Tooling | Editor integration, optional GHC toolchains, REPL and server launchers |

- **Two profile axes.** Boot scripts range from minimal to MIDI, and system profiles (`minimal`, `standard`, `performance`, `studio`) set coherent latency, memory and polyphony budgets over them.
- **Generated startup.** GHCi and `sclang` startup files are rendered from one option tree.
- **Platforms.** NixOS, nix-darwin and standalone Home Manager.

## Constraints

- SuperCollider is Linux-only in nixpkgs, so macOS uses the upstream application bundle.
- Quarks, and SC3-Plugins on macOS, are installed by helper scripts at run time, outside the store.
- The NixOS audio module is a placeholder and does not configure real-time scheduling yet.

## References

- [Option reference](modules/home-manager/README.md), [quick start](docs/QUICK_START.md) and [examples](examples/)
- Consumed by [infra-nixCfg](https://github.com/DivitMittal/infra-nixCfg)
- Source-available under [HONCL-1.0](./LICENSE)
