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

<!--
- Build on OpenShift
- Flash leased board
- Test boot
-->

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
- Create ImageBuild
- Build on OpenShift
- Publish OCI artifacts
- Lease matching board
- Control exporter drivers
- Run hardware checks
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
- Create ImageBuild
- Manifest contents
- Target and architecture
- Publish bootc container
- Publish flashable disk
- Record source revision
- Record target
- Record digest

<details><summary>Demo reference</summary>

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

</details>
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
- Submit caib request
- Operator Build API
- Create ImageBuild
- Publish OCI disk
- Flash job pulls
- Exporter controls hardware
- Lease grants access

<details><summary>Demo reference</summary>

This is workflow order, not a network diagram. The flash job uses Jumpstarter to reach the exporter. A target can map to an exporter selector and a board-specific flash command in OperatorConfig.

**Build before reserving a board.** From the directory containing the manifest, use a `caib` version matching the operator, a configured Build API connection, and registry push access. Keep this shell open for the flash step.

```bash
DISK=quay.io/mangelajo/automotive-disk:demo
caib image build-dev manifest.aib.yml \
  --arch arm64 --target ebbr --format simg --push "$DISK"
```

Point to the two ends of the diagram: the output here is a disk in Quay. No board is needed until the next step.

</details>
-->

---

# How `caib` finds the right board

1. **Match the artifact to the hardware.** The build target and the board’s label can differ: an R-Car S4 boots the ARM64 `ebbr` image, even though its exporter label is `rcar_s4`.
2. **Resolve the exporter.** `--target` needs an operator target mapping. If there’s no mapping, pass `--exporter` with the board’s label selector.
3. **Reserve the device.** Let the flash job request a lease. Copy the ID from its log to reconnect to that same board while the lease is active.
4. **Run the flash job.** It pulls the disk artifact and uses Jumpstarter to reach the exporter, which controls the attached board.

<!--
- Match EBBR artifact
- Resolve exporter
- Reserve device
- Run flash job
-->

---

# Demo 1 · Prepare the disk and list the boards

Use the SSH-enabled manifest from the presenter notes. If the disk is already in Quay, skip the build.

```bash
DISK=quay.io/mangelajo/automotive-disk:demo
caib image build-dev manifest.aib.yml \
  --arch arm64 --target ebbr --format simg \
  --push "$DISK"
```

```bash
SELECTOR='target=rcar_s4,pool=open'
CLIENT="$HOME/.config/jumpstarter/clients/majopela.yaml"
jmp get exporters --client-config "$CLIENT" -l "$SELECTOR" --with status,leases
```

<!--
- SSH-enabled manifest
- Choose disk tag
- Build ARM64 SIMG
- Select R-Car pool
- Choose client
- List exporters
-->

---

# Demo 2 · Flash a matching R-Car S4

**Flashing overwrites the board’s configured storage.** The job requests a one-hour lease from the open pool.

```bash
caib image flash "$DISK" --client "$CLIENT" --exporter "$SELECTOR" \
  --lease 01:00:00 --follow
```

- Copy the ID after **`Lease acquired:`** for the next step.
- Watch the compressed SIMG stream from Quay to `/dev/mmcblk0`.
- Wait for `Flash completed successfully!` before powering the board back on.

<!--
- Storage overwrite
- One-hour lease
- Follow flash logs
- Copy lease ID
- Watch SIMG stream
- Wait for completion

<details><summary>Demo reference</summary>

This command is for the CLI where `caib image flash --help` describes `--lease` as a duration (HH:MM:SS). If it describes an existing lease name instead, reserve a board first and pass that ID:

```bash
LEASE_ID=$(jmp create lease --client-config "$CLIENT" -l "$SELECTOR" --duration 30m -o name)
caib image flash "$DISK" --client "$CLIENT" --exporter "$SELECTOR" \
  --lease "${LEASE_ID:?Set an active lease ID}" --follow
```

</details>
-->

---

# Demo 3 · Boot the same board over serial

In the local terminal, paste the ID from **this flash job** when prompted:

```bash
echo 'Paste the lease ID from the flash log:'
read -r LEASE_ID
jmp shell --client-config "$CLIENT" --lease "$LEASE_ID"
```

Inside the Jumpstarter shell, power on in the background and open the console:

```bash
j power on & j serial console
```

Watch for **U-Boot → Automotive Stream Distribution 10 → `localhost login:`**. Press **Ctrl+B three times** to return to the Jumpstarter shell.

<!--
- Paste lease ID
- Enter Jumpstarter shell
- Power on
- Open serial console
- Watch U-Boot
- Identify OS
- Await login
- Exit console
-->

---

# Demo 4 · Inspect the board over SSH

From the Jumpstarter shell, open an interactive session on the board:

```bash
j ssh
cat /proc/cpuinfo
exit
```

Back in the Jumpstarter shell, run commands directly:

```bash
j ssh uname -a
j ssh cat /proc/cpuinfo
```

Point out `aarch64` and `PREEMPT_RT` in the kernel banner, and processors `0` through `7` in the CPU listing.

<!--
- Interactive SSH
- Inspect CPU
- Exit session
- Query kernel
- Spot aarch64
- Identify PREEMPT_RT
- Count eight processors
-->

---

# Demo 5 · Browse the board’s filesystem

From the Jumpstarter shell, mount the board’s root filesystem in a local directory:

```bash
mkdir -p mnt
j mount -r / ./mnt
# In the mount subshell:
ls mnt
ls mnt/var
exit                 # unmount and return to the Jumpstarter shell
```

When finished with the board, leave the Jumpstarter shell and release the lease from the local terminal:

```bash
exit
jmp delete lease --client-config "$CLIENT" "$LEASE_ID"
```

<!--
- Create mountpoint
- Mount remote root
- Browse filesystem
- Inspect var
- Unmount filesystem
- Exit Jumpstarter shell
- Release lease
-->

---

# Deploy an app without reflashing the OS

Optional extension **before releasing the lease**: with workspace support in the CLI and operator, build in a workspace and copy changed artifacts to the running board over SSH through Jumpstarter.

```bash
caib workspace create my-app --arch arm64 --lease "$LEASE_ID"

# After building the application in the workspace:
caib workspace deploy my-app \
  --artifact /workspace/src/build/app:/tmp/app
```

<div class="mt-6 rounded-lg border-l-4 border-[#a16207] bg-[#fff4cf] p-4">
  <strong>Before you deploy:</strong> the board must be booted and SSH must work.
</div>

<!--
- Check workspace support
- Reuse active lease
- Create ARM64 workspace
- Build application
- Deploy changed artifact
- Confirm board boot
- Check SSH
-->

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
- Set flash timeout
- Save flash log
- Record image digest
- Record target
- Watch boot marker
- Check SSH service
- Separate failure stages
- Save serial logs
- Release lease
- Evaluate test results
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

<!--
- Build image
- Flash board
- Capture boot result
- Operator source
- caib reference
- Jumpstarter docs
-->
