# Role: Coral TPU

Installs the host-side Gasket driver for PCIe/M.2 Coral Edge TPU devices used by Frigate in Docker. The Frigate image supplies the userspace Edge TPU runtime; the NAS does not need a separate runtime installation for container passthrough.

## What It Does

1. Gathers installed package facts using `ansible.builtin.package_facts`.
2. If `gasket-dkms` is absent, copies the bundled `gasket-dkms_1.0-18_all.deb` to `/tmp/` on the host with mode `0644`, then installs it using APT.


## Why?

The Coral TPU is a USB/PCIe accelerator that handles AI object detection at the edge. In my setup it's used by [Frigate](https://frigate.video/) (running as a Docker container) to do real-time object detection on security camera feeds without hammering the CPU.

## Driver Note

The Gasket driver (for PCIe-based Coral devices) is bundled as a `.deb` file in the role's `files/` directory rather than pulled from a repository.

The installation condition checks only whether the `gasket-dkms` package is present. It does **not** compare versions, upgrade an existing installation to `1.0-18`, or verify that the kernel module built or loaded successfully. Compatibility with a particular kernel must be checked separately.

- The driver is no longer maintained and this copy currently handles newer kernel versions
> ⚠️ The Coral TPU is effectively end-of-life. Replacing it with a modern Frigate-supported accelerator is on the [Roadmap](Roadmap).


> 🔗 [Coral PCIe/M.2 getting started](https://coral.ai/docs/m2/get-started/) | [Frigate Edge TPU troubleshooting](https://docs.frigate.video/troubleshooting/edgetpu/) | [Frigate detectors](https://docs.frigate.video/configuration/object_detectors/#edge-tpu-detector) | [Frigate container runtime installation](https://github.com/blakeblackshear/frigate/blob/master/docker/main/install_deps.sh)
