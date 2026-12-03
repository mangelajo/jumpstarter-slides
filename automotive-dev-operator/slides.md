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

<!--
**Example 1 — a boot demo.** Save this as `manifest.aib.yml`. The manifest describes the OS contents; we choose the hardware and output format at build time.

```yaml
name: board-demo
content:
  rpms:
    - iproute
  add_files:
    - path: /etc/demo-image
      text: |
        R-Car presentation image
image:
  image_size: 8 GiB
```

**Example 2 — prepare for app deployment.** Replace `content` in `manifest.aib.yml` with the section below and add `auth` at the top level. This authorizes the presenter’s key for SSH as `root`. For your own board, substitute your public key before building.

```yaml
content:
  rpms:
    - iproute
    - openssh-server
  systemd:
    enabled_services:
      - sshd.service
auth:
  root_ssh_keys:
    - ecdsa-sha2-nistp256 AAAAE2VjZHNhLXNoYTItbmlzdHAyNTYAAAAIbmlzdHAyNTYAAABBBKep2IvsVMDKnJPtIdGCVztc/dEw78SxI4qL6fASSCLzEE/r4P6z22SXgCk/j4QUPYbugoRiZZUHZUMdJva8NBg= ssh-general-notification@secretive.majopela-mac.local
  sshd_config:
    PermitRootLogin: true
    PasswordAuthentication: false
```
-->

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

**Build before reserving a board.** From the directory containing the manifest, use a `caib` version matching the operator, a configured Build API connection, and registry push access. Keep this shell open for the flash step.

```bash
DISK="quay.io/mangelajo/automotive-disk:rcar-$(date -u +%Y%m%d-%H%M%S)"
caib image build-dev manifest.aib.yml \
  --arch arm64 --target ebbr --format simg --push "$DISK"
```

Point to the two ends of the diagram: the output here is a disk in Quay. No board is needed until the next step.
-->

---

# How `caib` finds the right board

1. **Match the artifact to the hardware.** The build target and the board’s label can differ: an R-Car S4 boots the ARM64 `ebbr` image, even though its exporter label is `rcar_s4`.
2. **Resolve the exporter.** `--target` needs an operator target mapping. If there’s no mapping, pass `--exporter` with the board’s label selector.
3. **Reserve the device.** Let the flash job request a lease. For CI that needs the same board after flashing, use a CLI that supports reusing an existing lease.
4. **Run the flash job.** It pulls the disk artifact and uses Jumpstarter to reach the exporter, which controls the attached board.

---

# Build and flash: R-Car S4 example

Publish an EBBR disk artifact, then flash it on a leased R-Car S4. **Flashing overwrites the board’s configured storage.**

```bash
caib image build-dev manifest.aib.yml \
  --arch arm64 --target ebbr --format simg \
  --push quay.io/mangelajo/automotive-disk:demo

caib image flash quay.io/mangelajo/automotive-disk:demo \
  --client "$HOME/.config/jumpstarter/clients/majopela.yaml" \
  --exporter 'target=rcar_s4,pool=open' \
  --lease 01:00:00 --follow
```

Check `caib image flash --help`: this example uses the CLI where `--lease` means **duration (HH:MM:SS)**.

<!--
**Flash the artifact from slide 4.** Use a selector for boards approved for overwriting. Jumpstarter assigns a matching R-Car S4 from the open pool.

```bash
SELECTOR='target=rcar_s4,pool=open'
CLIENT="$HOME/.config/jumpstarter/clients/majopela.yaml"
jmp get exporters --client-config "$CLIENT" -l "$SELECTOR" --with status,leases
caib image flash --help
```

**If `--lease` says “device lease duration”:** flash the tag built on slide 4. The job requests its own board; skip `jmp create lease`. Supply the client file and exporter selector explicitly. `--target rcar_s4` works only if the operator maps that target.

```bash
caib image flash "$DISK" --client "$CLIENT" --exporter "$SELECTOR" \
  --lease 01:00:00 --follow
```

**If `--lease` says “existing Jumpstarter lease name”:** use this path instead to keep the same board for the workspace and serial examples. Set `CLIENT` to your own Jumpstarter config if presenting elsewhere.

```bash
LEASE_ID=$(jmp create lease --client-config "$CLIENT" -l "$SELECTOR" --duration 30m -o name)
caib image flash "$DISK" --client "$CLIENT" --exporter "$SELECTOR" \
  --lease "${LEASE_ID:?Set an active lease ID}" --follow
```
-->

---

# Deploy an app without reflashing the OS

With workspace support in the CLI and operator, reuse the **active lease from the existing-lease example**. Build in the workspace and copy changed artifacts to that board over SSH through Jumpstarter.

```bash
caib workspace create my-app --arch arm64 --lease "$LEASE_ID"

# After building the application in the workspace:
caib workspace deploy my-app \
  --artifact /workspace/src/build/app:/tmp/app
```

<div class="mt-6 rounded-lg border-l-4 border-[#a16207] bg-[#fff4cf] p-4">
  <strong>Before you deploy:</strong> the board must be booted and SSH must work.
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

<!--
**Boot check for the existing-lease path.** These commands use the lease you kept on the flashed board. The duration-only path does not give you this `LEASE_ID`. Open the serial stream first. In a second terminal with the same lease ID and client, power on the board. Look for the login prompt, then stop the serial stream with Ctrl-C.

```bash
jmp shell --lease "$LEASE_ID" -- j serial pipe
```

```bash
jmp shell --lease "$LEASE_ID" -- j power on
```

When finished, delete `my-app` if you created it on slide 7, then release the lease you created for this demo.

```bash
caib workspace delete my-app
jmp delete lease "$LEASE_ID"
```
-->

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
