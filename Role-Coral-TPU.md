# Role: Coral TPU

Installs the Google Coral Edge TPU drivers and runtime, enabling hardware-accelerated AI inference (used primarily by Frigate NVR for object detection).

## What It Does

1. Gathers installed package facts using `ansible.builtin.package_facts`.
2. If `gasket-dkms` is absent, copies the bundled `gasket-dkms_1.0-18_all.deb` to `/tmp/` on the host with mode `0644`, then installs it using APT.
3. Configures the Google Coral APT repository using `ansible.builtin.deb822_repository`, with its signing key specified through `signed_by`.
4. Refreshes the APT cache and ensures `libedgetpu1-std` (standard clock Edge TPU runtime) is installed.


## Why?

The Coral TPU is a USB/PCIe accelerator that handles AI object detection at the edge. In my setup it's used by [Frigate](https://frigate.video/) (running as a Docker container) to do real-time object detection on security camera feeds without hammering the CPU.

## Driver Note

The Gasket driver (for PCIe-based Coral devices) is bundled as a `.deb` file in the role's `files/` directory rather than pulled from a repository.

The installation condition checks only whether the `gasket-dkms` package is present. It does **not** compare versions, upgrade an existing installation to `1.0-18`, or verify that the kernel module built or loaded successfully. Compatibility with a particular kernel must be checked separately.

- The driver is no longer maintained and this copy currently handles newer kernel versions
> ⚠️ The Coral TPU is effectively end-of-life. Replacing it with a modern Frigate-supported accelerator is on the [Roadmap](Roadmap).


## Standard vs Maximum Clock

The role installs `libedgetpu1-std` (standard clock speed). There's also a `libedgetpu1-max` package that runs the TPU at maximum clock but generates more heat. Standard is sufficient for my workload and keeps thermals manageable.

> 🔗 [Coral getting started](https://coral.ai/docs/accelerator/get-started/) | [Frigate documentation](https://docs.frigate.video/) | [Gasket driver](https://github.com/google/gasket-driver)
