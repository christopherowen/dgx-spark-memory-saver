# Driver compatibility

One builder, signing flow, manual installer, DKMS package and status command
serve all reviewed profiles in [compatibility.json](../compatibility.json).
Selection uses the on-disk NVIDIA RM for the requested kernel, so a running
4 KiB kernel can prepare a different, installed 64 KiB target. A directory name,
the running driver's release, or the mere presence of newer source is not the
selection authority.

| NVIDIA version | Source package revision | Kernel | Qualification |
| --- | --- | --- | --- |
| 580.178.04 | 580.178.04-0ubuntu0.24.04.1 | 7.0.0-1019-nvidia-64k | Allocator and 0.2.0 lifecycle validated on the fleet; production choice |
| 580.196.07 | 580.196.07-0ubuntu0.24.04.1 | 7.0.0-1025-nvidia-64k, 7.0.0-1027-nvidia-64k | Conditional: same patch on byte-identical source files; DKMS build, signing, install, removal and driver upgrade checked in containers ([record](../results/2026-12-25-driver-580.196.07/checks.json)); GPU checks only from [another site](https://github.com/christopherowen/spark-ds41f/issues/1403), on 1027 |
| 610.57.04 | 610.57.04-0ubuntu0.24.04.3 | 7.0.0-1019-nvidia-64k | Conditional: bounded GPU and serving checks with a separate RM correction and system pools disabled; stock R610 failed |

Version 0.4.0 generalizes the packaging. It retains both allocator patches
unchanged; their added and removed C code is identical. Differences are source
context only. R610's conditional status is reported by both the compatibility
check and status command, and stored with the build receipt. These tools do not
install or verify its separate RM correction; see [the R610 evidence](driver-610.md).

```sh
./scripts/driver-build profiles        # list reviewed profiles; works off-host
./scripts/driver-build check           # verify this host's target; no build/write
./scripts/status --json               # loaded/disk identity and qualification
```

Build, build-sign, manual install/remove and status accept `--kernel RELEASE`.
Only registered kernels are accepted for build/install. Headers must match that
release and enable ARM64 64 KiB pages. The exact source package version, the
precompiled-module package's kernel version, patched-file hashes, patch hash,
module driver version and vermagic are checked. The module package's packaging
suffix (`+1`, `+2`, ...) is not pinned: Ubuntu raises it on a packaging resync.
R580's `+2` ships the same modules as `+1`
([record](../results/2026-10-16-package-revisions/identities.json)). Unknown releases stop with a compatibility error. DKMS generates its
kernel exclusion from the same table and checks the actual cached binary before
installing, including compressed artifacts.

Build artifacts now have the stable path `.work/uvm/`. The build receipt records
the selected driver, target kernel, source identity, patch, qualification and
artifact hash. Existing work must be explicitly cleaned before another build.
Installing registers only UVM, even though NVIDIA's build also produces RM to
resolve symbols. No allocator implementation is duplicated in Python or DKMS.

Ubuntu ties each kernel's precompiled modules to one driver. Its 1019 modules
require 580.178.04, and its current 1025 and 1027 modules require 580.196.07 or
later, so those are the registered pairs. Since 2026-12-04 the archive carries only
the 580.196.07 driver packages: it can no longer install the 1019 set on a new machine.

## Add a release

1. Record the exact NVIDIA source package and stock module package. Add a source
   manifest with hashes for both patched files. Keep historical manifests intact.
2. Review the allocator interfaces, coherent-DMA predicate, per-tree ownership,
   tracking/wait before reuse, zeroing, unmapping and accounting. Reuse an existing
   patch when it applies with zero fuzz and preserves those invariants. If its
   context changed, add a context-only variant and check its code edits against
   the original. Patch applicability alone does not establish compatibility.
3. Add the driver entry and its per-kernel kernel package version. For a new kernel,
   add the kernel/compiler entry and the reviewed driver/kernel pairing. DKMS
   exclusion and target selection update from this data; no Python release
   constants or second build script are needed.
4. Run packaging tests, apply to the exact source, compile against the actual
   target headers, and check module identity/signing. In a coordinated maintenance
   window, exercise installation, allocation readback, large transfers, graph
   replay, serving, removal and reboot. Record known external driver requirements.
5. Set qualification from the evidence and bump the project package version for
   a release. Preserve old registered DKMS source until it has been removed.

## Driver upgrades and removal

When an update brings a new kernel, DKMS builds for it if the pair is registered and
skips it otherwise. During that update apt runs DKMS once before the kernel's NVIDIA
modules exist; 0.4.2 skips that pass and builds on the next one.

Remove the installed override before replacing NVIDIA packages. DKMS does not
automatically remove an old UVM when an unrelated RM package changes on the same
kernel. Its cached-artifact check prevents installing a mismatched binary, but
does not make unattended driver replacement safe. Rebuild for the new selected
profile after the package transition. Keep signing and module loading explicit.

Manual removal uses the installed receipt to identify its own override and then
verifies stock UVM against the currently installed RM. It does not require the
old source package to remain installed. Unknown or changed override files remain
protected from deletion. See [manual removal](manual.md#remove) and
[DKMS removal](dkms.md#remove-and-restore-stock-uvm).

## Validation of this packaging change

Hardware-free tests cover both selection paths, unchanged source, source/patch
drift, stale cached binaries, headers, ownership conflicts, signing, recovery
and status. The actual R580 and R610 source files were read from dgx1, checked
against their manifests and patched with zero fuzz; both default-on patches
applied, and the allocator code edits match exactly. The
[source-check receipt](../results/2026-10-02-packaging-profiles/source-check.json)
records the resulting hashes. This change has not been installed or loaded on
the fleet; the existing R580/0.2.0 production installation is unchanged.

All 43 hardware-free tests pass. The published builder's read-only `check` and
`status --json` also passed on dgx1, selecting R580 and confirming the existing
signed 0.2.0 installation with packing enabled. Their receipts are
[profile selection](../results/2026-10-02-packaging-profiles/dgx1-profile.json)
and [loaded state](../results/2026-10-02-packaging-profiles/dgx1-status.json).
