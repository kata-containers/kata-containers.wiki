## Goal

Enable the external hypervisors (ACRN/CH/FC/QEMU) in [runtime-rs](https://github.com/kata-containers/kata-containers/blob/main/src/runtime-rs/) by implementing the [`Hypervisor` API](https://github.com/kata-containers/kata-containers/blob/main/src/runtime-rs/crates/hypervisor/README.md) in rust.

## Tracking

- Master issue: https://github.com/kata-containers/kata-containers/issues/4634
- GitHub project: https://github.com/orgs/kata-containers/projects/33/views/1

## Team

|Name | Github | Company | Area |
|-|-|-|-|
|James Hunt | [jodh-intel] | Intel | CH |
|Archana Shinde | [amshinde] | Intel | CH |
|Chelsea Mafrica | [cmaf] | Intel | CH |
|Qiang Zhang | | Intel | ACRN |
|Chao Wu | [studychao] | Ant Financial / Alibaba | runtime-rs |
|Peng Tao | [bergwolf] | Ant Financial / Alibaba | runtime-rs |
|Liu Jiang (Gerry) | [jiangliu] | Ant Financial / Alibaba | runtime-rs |
|Zhongtao Hu (Tim) | [Tim-0731-Hzt] | Ant Financial / Alibaba | runtime-rs |
|Ji-Xinyou (Jerry) | [Ji-Xinyou] | Alibaba | runtime-rs |
|Anastassios Nanos | [ananos] | Nubificus | FC |
|George Pyrros | | Nubificus | FC |
|Pavel Mores | [pmores] | Redhat | QEMU |
|Greg Kurz | [gkurz] | Redhat | QEMU |
|Christophe de Dinechin | [c3d] | Redhat | QEMU |

## Hypervisors

| Hypervisor | Alias | Home | Source | Tracking issue |
|-|-|-|-|-|
| Acorn | ACRN | https://projectacrn.org | https://github.com/projectacrn/acrn-hypervisor | [5270] |
| Cloud Hypervisor | CH, CLH | https://www.cloudhypervisor.org | https://github.com/cloud-hypervisor/cloud-hypervisor | [5242] |
| Firecracker | FC | https://firecracker-microvm.github.io | https://github.com/firecracker-microvm/firecracker | [5268] |
QEMU | | https://www.qemu.org | https://gitlab.com/qemu-project/qemu | [5243] |

> **See also**:
>
> https://github.com/kata-containers/kata-containers/blob/main/docs/hypervisors.md#types

[amshinde]: https://github.com/amshinde
[ananos]: https://github.com/ananos
[bergwolf]: https://github.com/bergwolf
[c3d]: https://github.com/c3d
[cmaf]: https://github.com/cmaf
[gkurz]: https://github.com/gkurz
[jiangliu]: https://github.com/jiangliu
[Ji-Xinyou]: https://github.com/Ji-Xinyou
[jodh-intel]: https://github.com/jodh-intel
[pmores]: https://github.com/pmores
[studychao]: https://github.com/studychao
[Tim-0731-Hzt]: https://github.com/Tim-0731-Hzt

[5242]: https://github.com/kata-containers/kata-containers/issues/5242
[5243]: https://github.com/kata-containers/kata-containers/issues/5243
[5270]: https://github.com/kata-containers/kata-containers/issues/5270
[5268]: https://github.com/kata-containers/kata-containers/issues/5268