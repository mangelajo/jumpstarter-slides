---
layout: default
---

# How Can I Use This?

<div class="grid grid-cols-[1fr_2fr] gap-6 mt-6 text-center">

<div class="min-w-0 rounded-xl border border-slate-500/25 pt-3 pb-2">
  <h3 class="text-xl font-bold">Local</h3>

```mermaid {scale: 0.7}
%%{init: {"flowchart": {"rankSpacing": 24}}}%%
flowchart TD
    accTitle: Local Jumpstarter setup
    Dev@{ icon: "mdi:account-outline", label: "Developer", h: 40 }
    CLI@{ icon: "jumpstarter:icon", label: "Jumpstarter CLI", h: 40 }
    DUT@{ icon: "mdi:developer-board", label: "Device under test", h: 40 }

    Dev --> CLI <--> DUT
```

</div>

<div class="min-w-0 rounded-xl border border-slate-500/25 pt-3 pb-2">
  <h3 class="text-xl font-bold">Distributed</h3>

```mermaid {scale: 0.7}
%%{init: {"flowchart": {"rankSpacing": 18, "nodeSpacing": 56}}}%%
flowchart TD
    accTitle: Distributed Jumpstarter setup
    Dev@{ icon: "mdi:account-group-outline", label: "Developers", h: 36 }
    CI@{ icon: "mdi:source-branch-sync", label: "CI/CD pipelines", h: 36 }
    SVC@{ icon: "logos:kubernetes", label: "Jumpstarter Service", h: 36 }
    E1@{ icon: "jumpstarter:icon", label: "Exporter", h: 36 }
    E2@{ icon: "jumpstarter:icon", label: "Exporter", h: 36 }
    D1@{ icon: "mdi:developer-board", label: "Device", h: 36 }
    D2@{ icon: "mdi:server", label: "Device", h: 36 }

    Dev & CI <--> SVC
    SVC <--> E1 <--> D1
    SVC <--> E2 <--> D2
```

</div>

</div>

<!--
- Local bench
- Distributed lab
-->

---
layout: default
---

# Example Use Cases

<div class="grid grid-cols-4 gap-4 mt-6 text-center">

<div class="min-w-0 rounded-xl bg-blue-500/10 border border-blue-500/25 pt-3 pb-2">
  <h3 class="text-xl font-bold">Local Dev</h3>

```mermaid {scale: 0.7}
%%{init: {"flowchart": {"rankSpacing": 18}}}%%
flowchart TD
    accTitle: Local development with QEMU
    Dev@{ icon: "mdi:account-outline", label: "Developer", h: 36 }
    CLI@{ icon: "jumpstarter:icon", label: "Jumpstarter CLI", h: 36 }
    QEMU@{ icon: "simple-icons:qemu", label: "QEMU (virtual DUT)", h: 36 }

    Dev --> CLI <--> QEMU
```
</div>

<div class="min-w-0 rounded-xl bg-green-500/10 border border-green-500/25 pt-3 pb-2">
  <h3 class="text-xl font-bold">Remote Dev</h3>

```mermaid {scale: 0.7}
%%{init: {"flowchart": {"rankSpacing": 18}}}%%
flowchart TD
    accTitle: Remote development with a shared lab
    Dev@{ icon: "mdi:account-outline", label: "Developer", h: 36 }
    SVC@{ icon: "logos:kubernetes", label: "Jumpstarter Service", h: 36 }
    EXP@{ icon: "jumpstarter:icon", label: "Exporter", h: 36 }
    DUT@{ icon: "mdi:developer-board", label: "Device under test", h: 36 }

    Dev <--> SVC <--> EXP <--> DUT
```
</div>

<div class="min-w-0 rounded-xl bg-purple-500/10 border border-purple-500/25 pt-3 pb-2">
  <h3 class="text-xl font-bold">Remote CI</h3>

```mermaid {scale: 0.7}
%%{init: {"flowchart": {"rankSpacing": 18}}}%%
flowchart TD
    accTitle: Remote CI with a shared lab
    CI@{ icon: "simple-icons:tekton", label: "CI pipeline", h: 36 }
    SVC@{ icon: "logos:kubernetes", label: "Jumpstarter Service", h: 36 }
    EXP@{ icon: "jumpstarter:icon", label: "Exporter", h: 36 }
    DUT@{ icon: "mdi:developer-board", label: "Device under test", h: 36 }

    CI <--> SVC <--> EXP <--> DUT
```
</div>

<div class="min-w-0 rounded-xl bg-amber-500/10 border border-amber-500/25 pt-3 pb-2">
  <h3 class="text-xl font-bold">Local CI</h3>

```mermaid {scale: 0.7}
%%{init: {"flowchart": {"rankSpacing": 18}}}%%
flowchart TD
    accTitle: Local CI with a device attached to the runner
    CI@{ icon: "logos:gitlab-icon", label: "CI pipeline", h: 36 }
    Runner@{ icon: "mdi:server", label: "Runner", h: 36 }
    EXP@{ icon: "jumpstarter:icon", label: "Local exporter", h: 36 }
    DUT@{ icon: "mdi:developer-board", label: "Device under test", h: 36 }

    CI --> Runner <--> EXP <--> DUT
```
</div>

</div>

<!--
- Local development
- Remote development
- Remote CI
- Local CI
-->
