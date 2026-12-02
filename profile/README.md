# EDAXAI

Next-generation **Industrial Software & EDA / CAD Platform** — powering **EDAX-PCBX** (PCB), **EDAX-ANALOGX** (Analog IC), and **EDAX-CADX** (Mechanical CAD) on a unified, layered C++20 / Qt6 Binary SDK architecture.

---

## Layered Architecture (L1 → L6)

```mermaid
flowchart TD
    L6["L6 Products: EDAX-PCBX | EDAX-ANALOGX | EDAX-CADX"]
    L5["L5 Ecosystem: EDAXPlugins | edax-sdk | edax-resources-*"]
    L4["L4 Domain Core: eda-core | eda-engine | cad-core"]
    L3["L3 UI Foundation: industrial-ui (WorkbenchWindowTemplate / NUI / RHI)"]
    L2["L2 Common & Kernel: industrial-common | geometry-kernel"]
    L1["L1 Support Base: spt-base | spt-geometry | spt-graph | spt-media"]

    L6 --> L5
    L6 --> L4
    L6 --> L3
    L4 --> L3
    L4 --> L2
    L3 --> L2
    L2 --> L1
```

---

## Repository Map

### L1–L2: Support & Common Foundations
| Layer | Repositories | Release SDK | Description |
| --- | --- | --- | --- |
| L1 Support | `spt-base`, `spt-geometry`, `spt-graph`, `spt-media` | `spt-release` | Domain-agnostic core utilities, geometry primitives, graph & media |
| L2 Common | `industrial-common` | `industrial-common-release` | Shared runtime, project, task, IPC & industrial foundations |
| L2 Geometry | `geometry-kernel`, `cad-core` | — | Geometric modeling kernel & mechanical CAD core |

### L3–L4: UI Foundation & EDA Core
| Layer | Repositories | Release SDK | Description |
| --- | --- | --- | --- |
| L3 UI | `industrial-ui` | `industrial-ui-release` | Cross-product Qt6 NUI, docking, RHI renderer & `WorkbenchWindowTemplate` |
| L4 Engine | `eda-engine` | — | EDA simulation & solver engine abstractions |
| L4 EDA Core | `eda-core` | `eda-core-release` | Shared schematic/layout/symbol models, DRC/ERC, connectivity & editor UI |

### L5–L6: Products, Resources & Plugins
| Layer | Repositories | Description |
| --- | --- | --- |
| L6 Products | `EDAX-PCBX`, `EDAX-ANALOGX`, `EDAX-CADX` | Native desktop/CLI applications (`core_module -> module -> api -> ui -> app`) |
| Resources & SDK | `edax-sdk`, `edax-resources-pcb`, `edax-resources-analog`, `edax-workspace`, `edax-release` | Python SDK, product resource packs & release packaging |
| Plugins | [`EDAXPlugins`](https://github.com/EDAXPlugins) | Decoupled simulation runners (`ngspice`, `xyce`, `hspice`) & P&R solvers |

---

## Engineering & SDK Conventions

- **Binary SDK First**: Products build with `EDAX_USE_SOURCE_*=OFF` (`dev_pcb_sdk`, `dev_analog_sdk`, `dev_cad_sdk`), linking prebuilt `*-release` shared libraries so product iteration compiles only product-level sources.
- **Unified Desktop Shell**: All desktop products inherit `WorkbenchWindowTemplate` from `industrial-ui` (`NuiMainWindow` → `WorkspaceWindowTemplate` → `WorkbenchWindowTemplate`) for workbench switching, docking persistence, theme broadcasting, and runtime localization.
- **Shared Plugins Workspace**: All `EDAXPlugins/edax-plugin-*` repositories live in a single shared `plugins/` directory and are resolved via `dependencies/plugin-overrides.cmake`.
- **AI Coding Ready**: Key repositories include `AGENTS.md` documenting layer boundaries, SDK sync rules, and UI template requirements.
