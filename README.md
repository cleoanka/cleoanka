<a href="https://www.cleoanka.com/en/"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cleoanka/cleoanka/main/assets/hero-dark.svg">
  <img src="https://raw.githubusercontent.com/cleoanka/cleoanka/main/assets/hero-light.svg" width="100%" alt="cleoanka, Hikmetullah Çevik. Learning without backprop, simulators, road vision and native macOS tools.">
</picture></a>

I'm a student building learning systems, simulators and tools. Mostly Python, Rust and Swift, mostly on Apple Silicon.

**[cleoanka.com](https://www.cleoanka.com/en/)** · **[claims ledger](https://github.com/cleoanka/ledger)** · **[canismajor-labs](https://github.com/canismajor-labs)**

<table>
  <tr>
    <td width="33%"><a href="https://github.com/cleoanka/aura-volterra-engine"><img src="assets/volterra.gif" width="100%" alt="Three bodies orbiting each other in the Volterra engine"></a></td>
    <td width="33%"><a href="https://cleoanka.github.io/unscratchable/"><img src="assets/unscratchable.gif" width="100%" alt="A scratched message repairing itself with Reed–Solomon codes"></a></td>
    <td width="33%"><a href="https://github.com/cleoanka/atlas"><img src="assets/atlas.gif" width="100%" alt="Two labels spreading along two interleaved moons of points"></a></td>
  </tr>
  <tr>
    <td valign="top"><b><a href="https://github.com/cleoanka/aura-volterra-engine">aura-volterra-engine</a></b><br>Solves a whole orbit at once instead of stepping through time.</td>
    <td valign="top"><b><a href="https://cleoanka.github.io/unscratchable/">unscratchable</a></b><br>An essay on error-correcting codes. Scratch the message and it heals.</td>
    <td valign="top"><b><a href="https://github.com/cleoanka/atlas">atlas</a></b><br>Learning from one label per class, and when that fails.</td>
  </tr>
</table>

### Numbers you can re-run

Each result is pinned to a commit and re-run on a schedule in CI. The badges are live.

- **atlas** classifies MNIST from one label per class: **94.7%**<br>[![atlas-001](https://www.cleoanka.com/badge/atlas-001.svg)](https://github.com/cleoanka/ledger/blob/main/claims/atlas-001.json)
- **aura-mind** learns 3 permuted-digit tasks in a row without forgetting: **BWT +0.000**<br>[![aura-mind-001](https://www.cleoanka.com/badge/aura-mind-001.svg)](https://github.com/cleoanka/ledger/blob/main/claims/aura-mind-001.json)
- **volterra** integrates sin(2t) twice with Chebyshev quadrature: **max error ~9×10⁻¹⁶**<br>[![volterra-001](https://www.cleoanka.com/badge/volterra-001.svg)](https://github.com/cleoanka/ledger/blob/main/claims/volterra-001.json)
- **unscratchable** repairs every corruption within its parity budget: **0 failures**<br>[![unscratchable-001](https://www.cleoanka.com/badge/unscratchable-001.svg)](https://github.com/cleoanka/ledger/blob/main/claims/unscratchable-001.json)

### Projects

| Area | Project |
|:--|:--|
| **Learning** | [aura-mind](https://github.com/cleoanka/aura-mind), a spiking network that learns online with local rules and no backprop<br>[kairos](https://github.com/cleoanka/kairos), a trading research system whose backtest cannot look ahead |
| **Vision** | [RoadGuard](https://github.com/cleoanka/teknofest-prototip.v2), road safety over 5G for TEKNOFEST 2026<br>[panoptes](https://github.com/cleoanka/panoptes), multi-stream vehicle tracking, speed and Turkish plate reading<br>[omnivision](https://github.com/cleoanka/omnivision), a live vision station for macOS |
| **Simulation** | [zeno](https://github.com/cleoanka/zeno), a quantum circuit simulator in Rust and Metal<br>[redline](https://github.com/cleoanka/redline), a native Metal build of the engine-sim combustion simulator |
| **macOS** | [auricle](https://github.com/cleoanka/auricle), per-app volume, EQ and output routing in the menu bar<br>[cosmodrome](https://github.com/cleoanka/cosmodrome), the Launchpad that macOS Tahoe removed<br>[aura-app](https://github.com/cleoanka/aura-app), a local-first Markdown second brain |
| **Mobile** | [sofia-cortex](https://github.com/cleoanka/sofia-cortex), infinitely nested notes and tasks in Expo and Skia |
| **Tools** | [smart-compact](https://github.com/cleoanka/smart-compact), goal-aware context compaction for Claude Code |

### Upstream

Fixes merged into [crossbeam](https://github.com/crossbeam-rs/crossbeam/pull/1386), [git2-rs](https://github.com/rust-lang/git2-rs/pull/1392), [rustix](https://github.com/bytecodealliance/rustix/pull/1772), [libexif](https://github.com/libexif/libexif/pull/294), [sharpcompress](https://github.com/adamhathcock/sharpcompress/pull/1538), [pdm](https://github.com/pdm-project/pdm/pull/4035), [ktransformers](https://github.com/kvcache-ai/ktransformers/pull/2328) and [others](https://github.com/search?q=author%3Acleoanka+is%3Apr+is%3Amerged+-user%3Acleoanka&type=pullrequests).
