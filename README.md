# DGX Spark Memory Saver

**One package for reviewed NVIDIA driver versions.** The builder selects the
source manifest and patch from [compatibility.json](compatibility.json), using
the NVIDIA RM installed for the target kernel. R580 is the production-tested
profile; R610 has [additional driver requirements](docs/driver-610.md).
See [compatibility and adding releases](docs/compatibility.md).

**Recover memory lost to GPU page tables on a 64 KiB DGX Spark kernel.**

**In use on all four DGX Sparks in our cluster.** Tested on GB10 with NVIDIA 580.178.04 and
Ubuntu kernel `7.0.0-1019-nvidia-64k`. The three-node serving trial recovered
**1.78–1.86 GiB of usable memory per node compared with stock 4 KiB Linux**.
The matched benchmarks showed **comparable decode throughput, prefill throughput
and time to first token**, with no substantial performance regression observed.

This patches GPU page-table allocation in NVIDIA's `nvidia-uvm` kernel module,
preserving the configured Linux page size, vLLM, model weights, arithmetic and
serving configuration.

## Start here

| I want to… | Guide |
| --- | --- |
| See how much memory it saves | [Measurements and limitations](docs/validation.md) |
| Install the 64 KiB kernel and prerequisites | [Kernel packages, swap and boot checks](docs/kernel.md) |
| Install manually with Secure Boot | [Prerequisites and signing](docs/installation.md), [manual installation](docs/manual.md) |
| Install it persistently with DKMS | [DKMS, signing, activation and removal](docs/dkms.md) |
| Check what is installed and loaded | [Read-only status and verification](docs/usage.md) |
| Uninstall the DKMS patch | [Remove and verify stock UVM](docs/dkms.md#remove-and-restore-stock-uvm) |
| Remove the manual installation | [Manual removal](docs/manual.md#remove) |
| Return to 4 KiB or handle updates | [Updates and removal](docs/maintenance.md) |
| Understand the allocation change | [Design and lifetime rules](docs/design.md) |

## Why it helps

UVM allocates a whole CPU page for each small GPU page table. On a 64 KiB kernel,
a 256-byte leaf table therefore occupies 64 KiB. Our loaded-model trace found
about 3.25 GiB in this backing storage.

The patch gives each eligible table a separate 4 KiB slot in a shared 64 KiB
page, allowing sixteen tables per page. In the profiled node, backing storage
fell to 0.218 GiB: **3.03 GiB recovered versus the stock 64 KiB driver**.
The smaller 1.78–1.86 GiB figure above is the net gain over the 4 KiB system,
including other host-memory differences.

Root tables and other allocation sizes retain their original allocation.
[Design and lifetime rules](docs/design.md) explain the scope and synchronization.

## Activation and rollback

Choose [manual installation](docs/manual.md) or [DKMS installation](docs/dkms.md).
Both are persistent and enable packing by default.
The manual route has build/sign/install/remove helpers. DKMS package `0.4.2`
manages its own builds and signing. Both install only UVM, check the selected
kernel/driver profile, and refresh the target initramfs. Module loading,
service control and boot selection remain explicit operator steps.

```sh
./scripts/status            # read-only: installed and loaded state
./scripts/status --json     # the same findings in machine-readable form
```

The allocator also requires coherent DMA, an integrated GPU without separate
VRAM, a user page tree and a 256-byte request. Other cases retain the stock
allocator. Packing defaults are contained in the patched module. Remove the
override before NVIDIA upgrades. The historical default-off `build.sh` remains available for
[temporary loading without installation](docs/usage.md#temporary-loading-without-installation).

## Validation

The original trial passed concurrent allocation/reuse with full-buffer readback,
a 4.5 GiB pinned transfer, BF16 matmul, CUDA graph replay, model loading and all
five serving quality checks on three Sparks. Benchmarks used the same client,
prompts and pinned speculative-verification costs for the final comparison.
All requests completed successfully, swap usage stayed stable and recorded
thermal slowdown remained at zero.

Version `0.2.0` also passed [real manual and DKMS installation, removal and
reboot checks on dgx3](docs/validation.md#installation-and-removal-on-dgx3),
with Secure Boot enabled. Each installed module and each restored stock module
passed both CUDA tests after reboot. The separate isolated DKMS build/sign on
dgx1 and live read-only status inspection also passed.

See [measurements and limitations](docs/validation.md), the unchanged
[benchmark reports](results/2026-10-02/), and [test programs](tests/).
These bounded tests establish compatibility for the recorded workloads and
configurations. Long production soaks and determinism testing remain separate
validation steps. Because page-table correctness protects GPU memory, acceptance
includes allocation readback and serving checks alongside compilation.

## Compatibility

Validated on NVIDIA DGX Spark (GB10, Linux aarch64), NVIDIA open driver
`580.178.04-0ubuntu0.24.04.1`, and Ubuntu kernel `7.0.0-1019-nvidia-64k`.
The build verifies the exact source package and both patched source files.
NVIDIA `580.196.07` on the `7.0.0-1025` and `7.0.0-1027` 64 KiB kernels, which
Ubuntu's archive now installs, builds and installs from the same patch; it is
conditional until it has been loaded on our own Sparks. If an update moved your
machine to it, see [after an update brings a new driver](docs/maintenance.md#after-an-update-brings-a-new-driver).
The compatibility table also records the conditional R610 profile. Package
0.4.0 shares build, signing, installation and status code across both profiles;
its packaging checks are distinct from the earlier 0.2.0 hardware lifecycle tests. The [kernel setup guide](docs/kernel.md)
installs the tested distribution packages; the driver build script builds the
UVM patch against their headers.

This is an independent project, unaffiliated with NVIDIA.

## Development

```sh
./scripts/check
```

These hardware-free checks use Python 3.10+, OpenSSL and patch. They verify the recorded artifact hashes, Python and shell
syntax, patch parsing, signing helpers, installation recovery, read-only status, DKMS guards and local
documentation links.
GitHub Actions runs the same command using CPU-only packaging checks.
Target compilation and the [hardware validation](docs/usage.md) exercise the
driver and GPU separately.
See [contributing](CONTRIBUTING.md) for the evidence required when changing the
allocator.

## Provenance and scope

This is the development home for the patch originally tested in
[spark3-vllm-ds41f](https://github.com/christopherowen/spark3-vllm-ds41f/tree/0e3b624e55e350ca621b336f8b88626f60dec9da/experiments/2026-10-02-kernel-64k/uvm-pool).
That repository retains its historical experiment snapshot.
[provenance.json](provenance.json) records the source identity and copied-file
hashes. The extracted patch and GPU tests are byte-identical to the tested
versions. The shared build helper verifies each selected profile
and records it in the build receipt; both persistent builds
apply a separate [default-on packaging patch](packaging/enable-packing.patch).

Upstream submission and production promotion remain separate steps. Driver/kernel
updates require a new compatibility review. Distribution is source-only;
operators build and sign locally. Original additions are MIT-licensed; NVIDIA
notices are retained in [NOTICE](NOTICE) and [LICENSES](LICENSES/).
