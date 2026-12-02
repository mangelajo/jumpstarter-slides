---
theme: default
colorSchema: light
title: From Automotive OS Builds to Real Hardware
info: |
  ## CentOS Automotive Suite Operator + Jumpstarter
  Build on OpenShift, flash a leased board, and test on hardware.
transition: slide-left
mdc: true
---

<div class="absolute inset-0 bg-[#f0f0f0]" />

<div class="absolute top-[18%] left-14 right-14">
  <div class="text-xl font-semibold">CentOS Automotive Suite Operator × Jumpstarter</div>
  <h1 class="mt-5 font-bold">From Automotive OS Builds<br />to Real Hardware</h1>
</div>

<div class="absolute inset-x-0 bottom-0 bg-[#ffc107] px-14 py-7 text-2xl font-semibold text-black">
  Build on OpenShift. Flash a leased board. Test what boots.
</div>

---
layout: two-cols-header
layoutClass: gap-x-10
---

# Build the image. Give it a board.

::left::

### CentOS Automotive Suite Operator

- Exposes a Build API. When `caib` submits a build request, the API creates an `ImageBuild` resource.
- Builds the requested automotive OS image on OpenShift.
- Produces OS images and disk artifacts that can be published to an OCI registry.

::right::

### Jumpstarter

- Leases a matching device so developers and CI can share a lab without colliding.
- Connects to an exporter that controls the board through drivers such as storage, power, and serial.
- Lets a test suite use those same interfaces for hardware-in-the-loop checks.

<!--
The operator does not replace Jumpstarter, and a successful build or flash is not a hardware test result.
-->

---

# What the build produces

The operator’s Build API creates an `ImageBuild` from the `caib` request. The manifest describes what goes into the OS. The target and architecture determine what the build needs to produce for the board.

<div class="grid grid-cols-2 gap-6 mt-8">
  <div class="rounded-lg border-2 border-slate-400 p-5">
    <h3>bootc container image</h3>
    <p>Publish with <code>--push</code>. A compatible host already running bootc can switch to this image.</p>
  </div>
  <div class="rounded-lg border-2 border-slate-400 p-5">
    <h3>Disk image</h3>
    <p>Publish as an OCI artifact with <code>image build --push-disk</code> or <code>image build-dev --push</code>. This is what <code>caib image flash</code> consumes.</p>
  </div>
</div>

Record the source revision, target, and artifact digest so a failed run can be reproduced against the same input.

---

# From build artifact to leased hardware

`caib` sends a build request to the operator’s API, which creates an `ImageBuild`. The resulting disk artifact goes to an OCI registry. Jumpstarter provides access to the board for flashing.

<div class="mt-10 text-center">

```mermaid {scale: 0.9}
%%{init: {"themeVariables": {"lineColor": "#334155", "primaryBorderColor": "#334155"}, "flowchart": {"rankSpacing": 16}}}%%
flowchart LR
    accTitle: Automotive image build and flash workflow
    accDescr: caib calls the operator Build API, which creates an ImageBuild. The resulting disk artifact is published to an OCI registry and flashed to a leased board through a Jumpstarter exporter.
    Request@{ icon: "mdi:console", label: "caib", h: 40 }
    API@{ icon: "mdi:api", label: "Operator Build API", h: 40 }
    Build@{ icon: "mdi:file-document-outline", label: "ImageBuild", h: 40 }
    Registry@{ icon: "mdi:package-variant-closed", label: "OCI disk artifact", h: 40 }
    Flash@{ icon: "mdi:flash-outline", label: "Flash job", h: 40 }
    Exporter@{ icon: "jumpstarter:icon", label: "Jumpstarter exporter", h: 40 }
    Board@{ icon: "mdi:developer-board", label: "Leased board", h: 40 }

    Request --> API --> Build --> Registry --> Flash --> Exporter --> Board
    linkStyle default stroke-width:2px
```

</div>

<div class="grid grid-cols-2 gap-6 mt-7">
  <div class="rounded-lg bg-slate-100 p-4"><strong>Artifact handoff:</strong> The flash job pulls the disk image from the registry.</div>
  <div class="rounded-lg bg-slate-100 p-4"><strong>Hardware handoff:</strong> The lease grants access to the matching exporter and its drivers.</div>
</div>

<!--
This is workflow order, not a network diagram. The flash job uses Jumpstarter to reach the exporter. A target can map to an exporter selector and a board-specific flash command in OperatorConfig.
-->

---

# How `caib` finds the right board

1. **Match the artifact to the hardware.** The lab’s R-Car S4 boots the ARM64 EBBR image; the build target is `ebbr`, not the board’s `rcar_s4` label.
2. **Resolve the exporter.** `--target` needs an operator target mapping. If there’s no mapping, pass `--exporter` with the board’s label selector.
3. **Reserve the device.** Let `caib` request a lease, or pass `--lease` to reuse an existing one. A CI job that owns its lease can keep it for both flashing and testing.
4. **Run the flash job.** It pulls the disk artifact and uses Jumpstarter to reach the exporter, which controls the attached board.

---

# Build and flash: R-Car S4 walkthrough

Publish an EBBR disk artifact, then flash it on a leased R-Car S4. **Flashing overwrites the board’s configured storage.**

```bash
caib image build-dev manifest.aib.yml \
  --arch arm64 --target ebbr --format simg \
  --push quay.io/myorg/automotive-disk:demo

caib image flash quay.io/myorg/automotive-disk:demo \
  --exporter 'target=rcar_s4,pool=open' \
  --lease "$LEASE_ID" --follow
```

**Verified on R-Car S4:** the artifact published to Quay, `caib` reported a successful flash, and serial reached a Linux login prompt.

<!--
Replace the registry path and supply a compatible manifest, registry credentials, and a Jumpstarter lease for an approved test board. The lab Build API had no usable rcar_s4 target mapping, so this walkthrough passes the exporter selector explicitly.

Verified build-only fallback: `caib image build-dev manifest.aib.yml --target qemu --arch arm64 --format qcow2 --push quay.io/myorg/automotive-qemu:demo` completed with the lab smoke manifest after removing its authentication block, and the QCOW2 artifact was verified in the registry. This does not verify the bootc build or a hardware flash.
-->

---

# Deploy an app without reflashing the OS

Once the base OS is on the board, link a cross-compilation workspace to an **active** Jumpstarter lease. Build in the workspace and copy just the changed artifacts over SSH through Jumpstarter.

```bash
caib workspace create my-app --arch arm64 --lease "$LEASE_ID"

# After building the application in the workspace:
caib workspace deploy my-app \
  --artifact /workspace/src/build/app:/tmp/app
```

<div class="mt-6 rounded-lg border-l-4 border-[#a16207] bg-[#fff4cf] p-4">
  <strong>Verification:</strong> Workspace creation on the board’s lease reached Running. Artifact delivery was not verified on the lab’s older Build API. Use a CLI version that matches the operator, and verify SSH before deploying.
</div>

---

# Turn the flash into a hardware test

<div class="grid grid-cols-3 gap-5 mt-8">
  <div class="rounded-lg border border-slate-500/25 p-5">
    <h3>1. Flash</h3>
    <p>Set a flash timeout. Save the flash log and record the artifact digest and target.</p>
  </div>
  <div class="rounded-lg border border-slate-500/25 p-5">
    <h3>2. Verify</h3>
    <p>Wait for a boot marker on serial, then check that a service responds over SSH if available.</p>
  </div>
  <div class="rounded-lg border border-slate-500/25 p-5">
    <h3>3. Report</h3>
    <p>Report flash, boot, and smoke-test failures separately. Save serial logs before releasing the lease.</p>
  </div>
</div>

The operator builds the image, Jumpstarter provides hardware access, and **your test suite decides whether it passes**.

---
layout: center
class: text-center
---

# Start with one image and one board

Build an image → flash the board → capture a boot result.

<div class="mt-8 flex justify-center gap-6">
  <a href="https://github.com/centos-automotive-suite/automotive-dev-operator">Operator source</a>
  <a href="https://github.com/centos-automotive-suite/automotive-dev-operator/blob/main/cmd/caib/README.md">caib command reference</a>
  <a href="https://jumpstarter.dev/">Jumpstarter docs</a>
</div>
