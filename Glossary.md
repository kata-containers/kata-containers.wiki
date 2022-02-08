# Glossary

> **TODO:**
>
> - More networking terms.
> - More `virt*` features.
> - Storage terms.

---

[0-9](#0-9) |
[A](#a) | [B](#b) | [C](#c) | [D](#d) | [E](#e) | [F](#f) | [G](#g) |
[H](#h) | [I](#i) | [J](#j) | [K](#k) | [L](#l) | [M](#m) | [N](#n) |
[O](#o) | [P](#p) | [Q](#q) | [R](#r) | [S](#s) | [T](#t) | [U](#u) |
[V](#v) | [W](#w) | [X](#x) | [Y](#y) | [Z](#z)

---

## 0-9

### 9pfs

A shared file system protocol, it is used to allow the Kata
[VM](#vm)'s access files on the host. This is not longer use by Kata
due to it's performance profile and issues supporting the POSIX
standard (see [this issue](https://github.com/kata-containers/kata-containers/issues/3380#issuecomment-1010861004)).

Kata now uses [Virtio-fs](#virtio-fs) by default.

## A

### AARCH64

64-bit ARM hardware (chip) architecture. Informally knows as "ARM 64". One of the platforms that
[Kata Containers](#kata-containers)
[operates on](https://github.com/kata-containers/kata-containers/tree/main/src/runtime#platform-support).

### AC

The [Architecture Committee](https://github.com/kata-containers/community/#architecture-committee).

### ACRN

ACRN hypervisor.

See:

- https://github.com/kata-containers/kata-containers/blob/main/docs/hypervisors.md.

### Agent

The [process](https://github.com/kata-containers/kata-containers/blob/main/docs/design/architecture/README.md#agent)
running inside the [VM](#vm) that manages the containers.

### Agent communication protocol

A [ttRPC](#ttrpc) based
[protocol](https://github.com/kata-containers/kata-containers/blob/main/docs/design/architecture/README.md#agent-communications-protocol) used between the
[runtime](#runtime) and the [agent](#agent).

### `agent-ctl` tool

The agent control tool is a
[command-line test and development tool](https://github.com/kata-containers/kata-containers/tree/main/src/tools/agent-ctl)
used to interact with the [agent](#agent).

### Annotation

An [annotation](https://github.com/opencontainers/runtime-spec/blob/main/config.md#annotations)
refers to a key/value attribute of the [OCI runtime specification](#oci-runtime-specification). It allows [container managers](#container-manager) to pass arbitrary data to the [runtime](#runtime) as part of the [OCI configuration file](#oci-configuration-file).

The names of annotations are "namespaced" using a reverse domain
notation. All [Kata Containers](#kata-containers) annotations are
prefixed by `io.katacontainers.` which represents the [website](#website).

See
[this document](https://github.com/kata-containers/kata-containers/blob/main/docs/how-to/how-to-set-sandbox-config-kata.md)
for details of the available Kata annotations.

### Architecture

See the
[Kata Containers architecture document](https://github.com/kata-containers/kata-containers/blob/main/docs/design/architecture/README.md).

### Areas of Interest

The
[document](https://github.com/kata-containers/community/wiki/Areas-of-interest)
that lists community members and the parts of the system and community they are
either expert on or have an interest in.

### Assets

The set of [Kata Containers](#kata-containers) packaged components
including:

- The [configuration file](#configuration-file).
- The [guest assets](#guest-assets).
- The [hypervisor](#hypervisor).
- The [runtime](#runtime).
- The [trace forwarder](#trace-forwarder).
- The [utility program](#utility-program).

### Assisted PR process

The
[process](https://github.com/kata-containers/community/wiki/Assisted-PR-process)
to follow when a PR appears to have been abandoned.

### Auto Scaling

A method used in cloud computing, whereby the amount of computational
resources in a server farm, typically measured in terms of the number
of active servers, which vary automatically based on the load on the
farm.

## B

### Backporting guide

See the
[Kata Containers backport guide](https://github.com/kata-containers/community/blob/main/Backport-Guide.md).

### Bundle

An [OCI](#oci)
[bundle](https://github.com/kata-containers/kata-containers/blob/main/docs/design/architecture/background.md#oci-bundle).

## C

### Calico

Calico is a [CNI](#cni) network plugin.

### CC

[Confidential Computing](#confidential-computing) or
[Confidential Containers](#confidential-containers).

### CH

[Cloud Hypervisor](#cloud-hypervisor).

### CI

Kata currently use a [Jenkins Continuous Integration system](http://jenkins.katacontainers.io). The sources for this system are stored in the [CI repository](#ci-repository).

See [controlling the CI](#controlling-the-ci).

### CI configuration files

The [CI](#ci) configuration files are kept in their [own repository](https://github.com/kata-containers/ci).

### CI repository

The [repository](https://github.com/kata-containers/ci)
used to store the configuration for the [CI](#ci).

### CI scripts

The set of shell scripts and configuration used to control the
[CI](#ci).

The [main
repository](https://github.com/kata-containers/kata-containers)
contains a small set of scripts in its [`ci/` directory](https://github.com/kata-containers/kata-containers/tree/main/ci)
that "redirect" to the
[real scripts in the tests repository](https://github.com/kata-containers/tests/tree/main/.ci).

### CLH

[Cloud Hypervisor](#cloud-hypervisor).

### Cloud Hypervisor

A lightweight [hypervisor](#hypervisor) written in rust.

See:

- https://github.com/kata-containers/kata-containers/blob/main/docs/hypervisors.md.

### CNM

CNM stands for [Container Network Model](https://github.com/moby/libnetwork/blob/master/docs/design.md).
It is the container networking model that Docker uses.

### CNI

CNI stands for [Container Network Interface](https://github.com/containernetworking/cni).
It is a networking standard used by Kubernetes for its network plugins.

### Community

See [help](#help) and the
[community repository](https://github.com/kata-containers/community).

### Code PR advice document

See the
[Kata Containers code PR advice document](https://github.com/kata-containers/kata-containers/blob/main/docs/code-pr-advice.md).

### Confidential Computing

Protection of data in use by performing computation in a
hardware-based Trusted Execution Environment (TEE).

Also referred to as Trusted Computing (TC).

See [Confidential Containers](#confidential-containers).

### Confidential Containers

An [Open source project](https://github.com/confidential-containers)
working to enable cloud native confidential
computing by leveraging Trusted Execution Environments to protect
containers and data.

See also the
[Confidential Containers Glossary](https://github.com/confidential-containers/documentation/wiki/Glossary).

> **Note:**
>
> Confidential Containers inverts the traditional Kata
> [threat model](#threat-model).

### Configuration file

See

- [CI configuration files](#ci-configuration-files)
- [Kata configuration file](#kata-configuration-file)
- [OCI configuration file](#oci-configuration-file)

### Container

See [Linux container](#linux-container) and
[Kata Container](#kata-container).

### containerd

[containerd](https://github.com/containerd/containerd) is a
[container manager](#container-manager) that can be used with Kata 1.x and Kata 2.x.

### `containerd-shim-kata-v2`

The name of the Kata 2.x [runtime](#runtime)
[binary](https://github.com/kata-containers/kata-containers/tree/main/src/runtime/cmd/containerd-shim-kata-v2)
that supports the [shim v2](#shim-v2) protocol.

### Container Manager

A program that is designed to manage -- but not create -- containers.
Common examples are Docker and [containerd](#containerd).

The Kata [runtime](#runtime) is loaded or run by the container
manager, which then makes requests to the runtime to manipulate
containers created by Kata.

### Container Security Solutions

The process of implementing security tools and policies that will give
you the assurance that everything in your container is running as
intended, and only as intended.

### Container Software

A standard unit of software that packages up code and all its
dependencies so the application runs quickly and reliably from one
computing environment to another.

### Container Runtime Interface

A plugin interface which enables Kubelet to use a wide variety of
container runtimes, without the need to recompile.

### Container Virtualization

A container is a virtual runtime environment that runs on top of a
single operating system (OS) kernel and emulates an operating system
rather than the underlying hardware.

### Contributing guide

See the [Kata Containers contributing guide](https://github.com/kata-containers/community/blob/main/CONTRIBUTING.md). 

### Controlling the CI

See this
[document](https://github.com/kata-containers/community/wiki/Controlling-the-CI)
for information on how to control the [CI](#ci).

### CRI

The Kubernetes
[Container Runtime Interface](https://kubernetes.io/blog/2016/12/container-runtime-interface-cri-in-kubernetes)
is a [standard](https://github.com/kubernetes/cri-api)
or specification for [containers](#container) similar to
the [OCI runtime specification](#oci-runtime-specification). However, unlike
the [OCI](#oci) specification, CRI defines a plugin API rather than a set of
command line options that a [runtime](#runtime) must provide.

### CRI-O

[CRI-O](https://github.com/cri-o/cri-o) is an implementation of the
[CRI](#cri) to enable using [OCI](#oci) compatible [runtimes](#runtime).

## D

### DAX

[DAX](https://github.com/kata-containers/kata-containers/blob/main/docs/design/architecture/README.md#dax)
is a Linux kernel feature used by Kata that allows page cache and VM
subsystems to be bypassed for improved performance.

### Debug console

Enabling the
[debug console](https://github.com/kata-containers/kata-containers/blob/main/docs/Developer-Guide.md#simple-debug-console-setup)
allows an administrator to enter the [VM](#vm) environment using the
[Kata `env`](#kata-env) command.

### Design documents

See the
[Kata Containers design documentation](https://github.com/kata-containers/kata-containers/tree/main/docs/design)

### Developer guide

See the
[Kata Containers developer guide](https://github.com/kata-containers/kata-containers/blob/main/docs/Developer-Guide.md).

### DinD

["Docker in Docker"](https://github.com/kata-containers/kata-containers/blob/main/docs/how-to/how-to-run-docker-with-kata.md)
refers to running a [container manager](#container-manager)
such as Docker _inside_ a [Kata Container](#kata-container).

> **Note:**
>
> With the advent of Kata 2.x, the name is technically incorrect since
> it is not currently possible to run Kata with Docker. See
> [Docker](#docker) for further details.

### DNM

[DNM or `do-not-merge`](https://github.com/kata-containers/community/blob/main/CONTRIBUTING.md#github-labels-and-keywords-that-block-prs)
is the name of the label added to a PR to stop it from being merged.

### Docker

[Container manager](#container-manager) that was compatible with Kata
1.x but which is not compatible with Kata 2.x since Docker does not support the
[shim v2](#shim-v2) architecture.

See the issue below for further details:

- https://github.com/kata-containers/kata-containers/issues/722

### Documentation requirements

See the
[Kata Containers documentation requirements
guide](https://github.com/kata-containers/kata-containers/blob/main/docs/Documentation-Requirements.md).

### Documentation review process

See the
[Kata Containers documentation review process](https://github.com/kata-containers/community/blob/main/Documentation-Review-Process.md).

## E

### `emptyDir`

A Kubernetes writable ephemeral storage volume shared between all
[containers](#container) in a [pod](#pod).

### Enclave

A private encrypted memory region which forms part of the host's RAM
and which is used by [SAX](#sgx).

The only processes that can read or write the memory in an unencrypted
form in the enclave are those processes inside the enclave. This
means that even higher privileged users and the O/S itself are unable
to do so.

### EPC

[Enclave](#enclave) Page Cache. A block of host RAM dedicated to
[SGX](#sgx) Enclaves.

## F

### Firecracker

Firecracker hypervisor.

See:

- https://github.com/kata-containers/kata-containers/blob/main/docs/hypervisors.md.

## G

### GH

[GitHub](https://github.com)!

### GHA

[GitHub Actions](https://github.com/features/actions). Declarative (YAML) based
[CI](#ci) system that is triggered automatically by YAML files in the
`.github/workflows/` directory of a Git repository.

### GPU passthrough

For details of how to use a Graphics Processing Unit (GPU) inside a
[Kata Container](#kata-container)
("pass through" or "passthrough") see the
[GPU passthrough documentation](https://github.com/kata-containers/kata-containers/blob/main/docs/use-cases/GPU-passthrough-and-Kata.md).

### `govmm`

A golang [package](https://github.com/kata-containers/kata-containers/tree/main/src/runtime/pkg/govmm)
that simplifies working with the QEMU [hypervisor](#hypervisor).

### Guest

The
[environment](https://github.com/kata-containers/kata-containers/blob/main/docs/design/architecture/README.md#environments)
created inside the [VM](#vm). Distinct from the host environment.

See also:

- [guest image](#guest-image)
- [guest kernel](#guest-kernel)

### Guest assets

The [guest kernel](#guest-kernel) and [guest image](#guest-image).

### Guest hooks

Similar to [OCI hooks](#oci-hooks) but not part of the [OCI](#oci)
specification, guest hooks are run inside the
[VM](#vm) by the [agent](#agent). Making use of guest hooks requires a
custom [guest image](#guest-image) and enabling the guest hooks 
[Kata configuration file](#kata-configuration-file) option.

### Guest image

The
[image](https://github.com/kata-containers/kata-containers/blob/main/docs/design/architecture/guest-assets.md#guest-image)
used to boot the [VM](#vm).

### Guest kernel

The [kernel](https://github.com/kata-containers/kata-containers/blob/main/docs/design/architecture/guest-assets.md#guest-kernel) used to boot the [VM](#vm).

## H

### Help

To get help see the
[various ways you can get in contact](https://github.com/kata-containers/community/#join-us)
with the community.

### Herders

The community members who participate in the
[issue and PR review rota](https://github.com/kata-containers/community/wiki/Review-Team-Rota).

### Hooks

See [OCI hooks](#oci-hooks) and [guest hooks](#guest-hooks).

### How to documents

See the [Kata Containers howto documentation](https://github.com/kata-containers/kata-containers/tree/main/docs/how-to).

### Hypervisor

Program that creates and manages VM's.

> **Examples:** [ACRN](#acrn), [CH](#ch), [Firecracker](#firecracker),
> [QEMU](#qemu).


### Hybrid VSOCK

It is a [VSOCK](#vsock) implementation where the host side of the VSOCK it is a Unix socket. The host 
kernel does not need VSOCK support. 

## I

### Image

Refers to either:

- The [container image](https://github.com/kata-containers/kata-containers/blob/main/docs/design/architecture/background.md#container-image)

  The image requested by the user when running the [container manager](#container-manager)
  (for example `busybox`, `ubuntu` or `nginx`).

- The [guest image](https://github.com/kata-containers/kata-containers/blob/main/docs/design/architecture/guest-assets.md#guest-image)

  This is the image based on a [rootfs](#rootfs) that is used by the
  [runtime](#runtime) to create the [VM](#vm) that holds the [Kata Container](#kata-container).

  Note that Kata works with two types of guest images:

  - [rootfs](#rootfs) based images.

    > **Note:**
    >
    > Confusingly, these are generally referred to as simply "images".

  - [initrd](#initrd) based images.

### Infrastructure Architecture

A structured and modern approach for supporting an organization and
facilitating innovation within an enterprise.

### initrd

An initrd image is a initramfs based image containing a
[rootfs](#rootfs).

### Installation

See the
[Kata Containers installation documentation](https://github.com/kata-containers/kata-containers/tree/main/docs/install).

### IPVLAN

IPVLAN is a driver for a virtual network device that can be used in
container environment to access the host network. IPVLAN exposes a
single MAC address to the external network regardless the number of
IPVLAN device created inside the host network.

## J

### JSON

Text based [file format](https://en.wikipedia.org/wiki/JSON)
used by the [OCI configuration file](#oci-configuration-file) and
optionally generated by the [Kata `env`](#kata-env) command.

### Jaeger

[Jaeger](https://www.jaegertracing.io) is a distributed
[OpenTelemetry](https://opentelemetry.io) tracing system compatible
with Kata [tracing](#tracing).

## K

### Kata `check`

The `kata-runtime check` command can by run by a user or
administrator to determine if the environment is suitable to run
[Kata Containers](#kata-containers). It can also be used to check for
newer versions of [Kata Containers](#kata-containers).

To see details of the checks performed (which include CPU, device and
kernel checks), run the command in verbose mode:

```bash
$ sudo kata-runtime check --verbose
```

### Kata configuration file

[Kata Containers](#kata-containers) uses a [TOML](#toml) format
[configuration file](https://github.com/kata-containers/kata-containers/tree/main/src/runtime#configuration).

> **Note:**
>
> **Multiple** configuration files are allowed: read the document
> above closely for further details.

### Kata Container

The [VM](#vm) based [container](#container) environment created by the
[Kata Containers](#kata-containers) [runtime](#runtime).

### Kata Containers

Kata Containers is an open source project delivering increased
container security and Workload isolation through an implementation of
lightweight [VM](#vm)'s.

### Kata Containers repository

The [repository](https://github.com/kata-containers/kata-containers)
storing the code for [Kata Containers](#kata-containers).

### Kata Containers runtime

The program that creates a [Kata Container](#kata-container) . For Kata 2.x
onwards, this program is called [`containerd-shim-kata-v2`](#containerd-shim-kata-v2).

This binary is run by a [shim v2](#shim-v2) compatible [container
manager](#container-manager) such as containerd.

> **Note:**
>
> Do not confuse this with the [`kata-runtime`](#kata-runtime) binary.

### Kata data collection script

The
[`kata-collect-data.sh`](https://github.com/kata-containers/kata-containers/blob/main/src/runtime/data/kata-collect-data.sh.in)
is a script packaged along with the main Kata components. It can be
run by users and administrators to gather information about a system
experiencing issues. The output can be pasted directly into a GitHub
issue to help the community understand the problem.

### Kata deploy

[`kata-deploy`](https://github.com/kata-containers/kata-containers/blob/main/tools/packaging/kata-deploy/README.md)
is a tool that can be used to install Kata Containers in a cloud
environment.

### Kata `env`

The `kata-runtime env` command can by run by a user or
administrator to provide details about the Kata environment the user is attempting to run
[Kata Containers](#kata-containers) in.

By default produces output in [TOML](#toml) format but can also
generate output in JSON format.

### Kata `exec`

The
[`kata-runtime exec` command](https://github.com/kata-containers/kata-containers/tree/main/docs/design/architecture#exec-command)
allows an administrator to enter the
[VM root environment](https://github.com/kata-containers/kata-containers/tree/main/docs/design/architecture#environments)
where the [agent](#agent) is running.

See the [developer guide](#developer-guide) for further details.

### Kata manager

[`kata-manager`](https://github.com/kata-containers/kata-containers/tree/main/utils)
is a tool that can be used to install Kata Containers.

### Kata monitor

The
[`kata-monitor`](https://github.com/kata-containers/kata-containers/blob/main/src/runtime/cmd/kata-monitor)
is a daemon that is used to provide [metrics](#metrics) data about the
system.

See also [metrics](#metrics).

### Kata runtime

See [Kata Containers runtime](#kata-containers-runtime).

### `kata-runtime`

The name of the [Kata Containers](#kata-containers) 2.x utility
program, **not** the [Kata Containers runtime](#kata-containers-runtime).

> **Note:** In Kata Containers 1.x, the `kata-runtime` binary was the
> combined [runtime](#runtime) and utility program. For Kata 2.x, the
> original binary name was retained for backwards compatibility.

### Kernel fragments

A set of [Linux kernel configuration
options](https://github.com/kata-containers/kata-containers/tree/main/tools/packaging/kernel/configs)
and tooling designed to make building [guest kernels](#guest-kernel)
easier.

### KVM

[KVM](https://en.wikipedia.org/wiki/Kernel-based_Virtual_Machine) is
the Linux kernel module that provides an API for the creation and
manipulation of [VM](#vm)'s. It is used by most of the Kata
[hypervisors](#hypervisor).

On Intel [`x86_64`](#x86_64) systems, KVM makes use of [VT-x](#vt-x).

## L

### LGTM

"Looks Good to Me". A common acronym signaling approval for a
[PR](#pr-review-guide).

### Limitations document

See the
[Kata Containers limitations document](https://github.com/kata-containers/kata-containers/blob/main/docs/Limitations.md).

### Linux container

A "traditional" Linux container is a software defined and software
enforced confined environment to provide isolation from the host
environment. It makes use of the `cgroups(7)` and `namespaces(7)`
features of the [Linux kernel](https://www.kernel.org) to isolate a
[workload](#workload) from the surrounding environment.

A container may also include additional security layers provided by the
Linux kernel such as:

- [seccomp](#seccomp)
- An LSM (Linux Security Module) to provide MAC (Mandatory Access Control) such as:
  - SELinux
  - AppArmor

### Long running container

A [container](#container) that runs for more than the lifespan of a
[short lived container](#short-lived-container).

## M

### MACVLAN

MACVLAN is a Linux network device driver. MACVLAN allows a single
physical interface to have multiple mac and IP addresses using MACVLAN
sub-interfaces.

### MACVTAP

MACVTAP is a Linux network device driver meant to simplify virtualized
bridged networking. It replaces the combination of the TUN/TAP and
bridge drivers with a single module based on the [MACVLAN](#macvlan) device
driver. A MACVTAP endpoint is a character device that largely follows
the TUN/TAP ioctl interface and can be used directly by
KVM/[QEMU](#qemu) and other [hypervisors](#hypervisor) that support
the TUN/TAP interface.

### Main repository

See the [Kata Containers repository](#kata-containers-repository).

### Memory density

An indication of how many containers can be run on a particular host.
More is better since it indicates each container consumes a smaller
amount of memory, allowing more containers to be run.

### Metrics

Collecting statistics about Kata as part of the [CI](#ci).

See:

- The [metrics](https://github.com/kata-containers/tests/tree/main/metrics) documentation.
- [Kata monitor](#kata-monitor).

### Mini-OS

The Mini-OS or _minimal operating system_ is an informal name for the
[guest image](#guest-image).

### ML

Not the programming language, but the
[Kata Containers](#kata-containers) [mailing list](#help).

## N

### Nested virtualization

Creating a [VM](#vm) inside an existing VM.

See: [DinD](#dind).

### NUMA

Non-Uniform Memory Access.

### NVDIMM

Non-Volatile Dual In-line Memory Module device. See [DAX](#dax).

## O

### OCI

The [Open Container Initiative](https://opencontainers.org) which
creates standards for containers such as the [OCI runtime specification](https://github.com/opencontainers/runtime-spec).

### OCI bundle

An [OCI](#oci) [bundle](https://github.com/opencontainers/runtime-spec/blob/main/bundle.md)
is an archive normally created by a container manager (such as
containerd). It specifies all the information required by an OCI
runtime (such as Kata Containers) to create an [OCI container](#oci-container).

### OCI configuration file

The name of the [OCI](#oci) `config.json`
[configuration file](https://github.com/opencontainers/runtime-spec/blob/main/config.md).
This file is passed to the [runtime](#runtime) and is usually
generated by the [container manager](#container-manager).

As the name suggests, the format of this file is [JSON](#json).

### OCI container

The OCI ([Open Containers Initiative](https://opencontainers.org))
defines a set of container related standards including the
[OCI runtime specification](https://github.com/opencontainers/runtime-spec/blob/main/spec.md)

Kata Containers adheres to this standard when creating a container.

### OCI hooks

An
[optional set of binaries](https://github.com/opencontainers/runtime-spec/blob/main/config.md#posix-platform-hooks)
that can be called at various parts of the
[container](#container) lifecycle. These binaries are specified in the
[OCI configuration file](#oci-configuration-file). These hooks run in
the context of the host and are called by the [runtime](#runtime).

See [guest hooks](#guest-hooks).

### OCI Runtime Specification

This refers to the [OCI](#oci) designed
[runtime specification](https://github.com/opencontainers/runtime-spec)
used by [Kata Containers](#kata-containers). The specification defines
the command line options that an OCI runtime must provide, along with
the expected behaviour for each option. It also defines the
[OCI configuration file](#oci-configuration-file)
format and the concept of a [bundle](#oci-bundle).

### OCI Specification

Generally refers to the
[OCI runtime specification](#oci-runtime-specification).

### osbuilder

A
[tool](https://github.com/kata-containers/kata-containers/tree/main/tools/osbuilder)
used to build [guest images](#guest-image).

## P

### Packaging

A set of
[scripts and configuration files](https://github.com/kata-containers/kata-containers/tree/main/tools/packaging)
used to generate binary packages of Kata in various formats.

### PMEM

Persistent memory device. See [DAX](#dax).

### Pod

A group of one or more containers.

### Pod Containers

A Group of one or more containers, with shared storage/network, and a
specification for how to run the containers.

### PPC64le

64-bit IBM PowerPC hardware (chip) architecture. One of the platforms that
[Kata Containers](#kata-containers)
[operates on](https://github.com/kata-containers/kata-containers/tree/main/src/runtime#platform-support).

### Private Cloud

A computing model that offers a proprietary environment dedicated to a
single business entity.

### PR review guide

See the [Kata containers PR review guide](https://github.com/kata-containers/community/blob/main/PR-Review-Guide.md).

### PTAL

"Please Take a Look". A common acronym requesting someone to [review a
PR](#pr-review-guide) or issue.

### Public Cloud

Computing services offered by third-party providers over the public
Internet, making them available to anyone who wants to use or purchase
them.

## Q

### QAT

Intel [QuickAssist Technology (QAT)](https://www.intel.co.uk/content/www/uk/en/architecture-and-technology/intel-quick-assist-technology-overview.html) provides hardware acceleration for security (cryptography) and compression.

See the
[using QAT with Kata](https://github.com/kata-containers/kata-containers/blob/main/docs/use-cases/using-Intel-QAT-and-kata.md)
document for further details.

### QEMU

QEMU hypervisor.

See:

- https://github.com/kata-containers/kata-containers/blob/main/docs/hypervisors.md.

## R

### Release process

See the [Kata Containers release document](https://github.com/kata-containers/kata-containers/blob/main/docs/Release-Process.md).

### Root filesystem

One of various filesystems used within the Kata Containers system.
These are summarised in the table here:

- https://github.com/kata-containers/kata-containers/blob/main/docs/design/architecture/README.md#environments

### rootfs

See [root filesystem](#root-filesystem).

### Rootless

Refers to running a [hypervisor](#hypervisor) as a non-privileged
user.

### Rota

- https://github.com/kata-containers/community/wiki/Review-Team-Rota#the-rota

See also [herders](#herders).

### Rota process

The [process](https://github.com/kata-containers/community/blob/main/Rota-Process.md) for the [rota](#rota).

### Runtime

The program run by a [container manager](#container-manager) that is
responsible for creating the container environment.

See: [Kata Containers runtime](#kata-containers-runtime).

## S

### s390x

Refers to "Linux on IBM Z". 64-bit IBM System/390 hardware (chip) architecture. One of the platforms that
[Kata Containers](#kata-containers)
[operates on](https://github.com/kata-containers/kata-containers/tree/main/src/runtime#platform-support).

### Sandbox

An environment in which to run [pods](#pod). In Kata, a sandbox
equates to the [VM](#vm).

### seccomp

System call filtering. The [agent](#agent) is able to disable
specified system calls if these are specified in the
[OCI configuration file](#oci-configuration-file) **and** the guest seccomp
[Kata configuration file](#kata-configuration-file) option is enabled.

See the
[Linux specific configuration](https://github.com/opencontainers/runtime-spec/blob/main/config-linux.md#seccomp)
part of the [OCI runtime specification](#oci-runtime-specification)
for further details.

### Serverless Containers

An architecture in which code is executed on-demand. Serverless
workloads are typically in the cloud, but on-premises serverless
platforms exist, too.

### SGX

[Intel Software Guard Extensions (SGX)](https://www.intel.com/content/www/us/en/developer/tools/software-guard-extensions/overview.html)
is an Intel technology that, in the context of Kata Containers, allows
the container workload access to the SGX [enclave](#enclave), which
can allow the workload to operate on confidential data not accessible
to the [hypervisor](#hypervisor) or the host. This is achieved by
making the [EPC](#epc) accessible inside the [container](#container)
environment.

See the
[using SXT and Kata](https://github.com/kata-containers/kata-containers/blob/main/docs/use-cases/using-Intel-SGX-and-kata.md)
document for further details.

### shim v2

An
[enhanced architecture](https://github.com/kata-containers/kata-containers/blob/main/docs/design/architecture/README.md#shim-v2-architecture)
better suited to [VM](#vm) based hypervisors compared to the original
[OCI](#oci) runtime specification.

### Short lived container

A [container](#container) that only runs for a small amount of time.
Although precise times cannot be given, this is generally accepted to
mean a container whose lifespan is at most a few seconds.

### sidecar

A sidecar is a separate container that runs alongside an application container in a Kubernetes pod – a helper application of sorts. 

### Stale container

A running [container](#container) that is not using the latest
[assets](#assets). This can happen when a new Kata Containers
installation is applied to the system. In this scenario, all running
containers should be restarted to ensure they are using the latest
assets.

### Stable branch

See the [stable branch](https://github.com/kata-containers/kata-containers/blob/main/docs/Stable-Branch-Strategy.md)
document.

### Static checker

The [static check script](https://github.com/kata-containers/tests/tree/main/.ci#summary)
performs a number of static analysis checks on the files modified by a
PR. It is run by the [CI](#ci). If any checks fail, the PR cannot be
merged.

### Structured logging

Logging methodology using key/value pairs to enrich logs and make it
possible to query them.

See:

- https://github.com/kata-containers/tests/tree/main/cmd/log-parser

### SR-IOV

Single Root I/O Virtualization (SR-IOV) enables splitting a physical device into virtual functions (VFs).
Virtual functions enable direct passthrough to [VM](#vm)'s or [container](#container)s.

See the
[SR-IOV Kata documentation](https://github.com/kata-containers/kata-containers/blob/main/docs/use-cases/using-SRIOV-and-kata.md)
for further details.

## T

### TAP

A [TAP device](https://en.wikipedia.org/wiki/TUN/TAP) is a virtual
Ethernet (Layer 2) device that is used to create a network bridge.

### TC

Traffic control, is a set mechanisms to manage packets. Kata uses TC
filter rules to redirect traffic from the container  network interface
to a tap interface connected to the VM.

### TDX

[Intel Trust Domain Extensions (TDX)](https://software.intel.com/content/www/us/en/develop/articles/intel-trust-domain-extensions.html)
isolates the [VM](#vm) from the VMM / [hypervisor](#hypervisor).

### Tests

The [repository](https://github.com/kata-containers/tests)
used to store all tests apart from unit tests which are
stored in the [main repository](#main-repository).

### Threat model

Identifying potential threats, their boundaries, and mitigations for
all parts of a system. The traditional Kata Containers threat model
treats the host as trusted and the guest as untrusted whereas
[Confidential Containers](#confidential-containers) inverts this
model:

| Threat model | Host trusted? | Guest trusted? |
|--------------|---------------|----------------|
| [standard](https://github.com/kata-containers/kata-containers/blob/main/docs/threat-model/threat-model.md) | yes | no |
| [CC](#confidential-containers) | no | yes |

See:

- https://github.com/kata-containers/kata-containers/blob/main/docs/threat-model/threat-model.md

### TOML

Human and machine readable text
[file format](https://en.wikipedia.org/wiki/TOML)
used for the [Kata Containers](#kata-containers)
[configuration file](#configuration-file).

### ttRPC

Communications protocol similar to gRPC but lighter weight. ttRPC API's are
designed by writing protocol buffer definitions. Used for the
[agent communication protocol](#agent-communication-protocol).

### Tracing

See the
[tracing document](https://github.com/kata-containers/kata-containers/blob/main/docs/tracing.md)
for details of tracing Kata using OpenTelemetry.

### Trace Forwarder

A [tool](https://github.com/kata-containers/kata-containers/tree/main/src/tools/trace-forwarder)
that must be run to obtain [trace](#tracing) details from the [agent](#agent).

### Trust boundary

A point where data changes its level of trust.

## U

### Unit test advice document

See the
[Kata Containers unit test advice guide](https://github.com/kata-containers/kata-containers/blob/main/docs/Unit-Test-Advice.md).

### Use cases

See the [Kata Containers use case documentation](https://github.com/kata-containers/kata-containers/tree/main/docs/use-cases).

### Utility program

See [`kata-runtime`](#kata-runtime).

## V

### Vendoring

See the [vendoring document](https://github.com/kata-containers/community/blob/main/VENDORING.md).

### Versions database

One of two [YAML](#yaml) files that the project uses to track
dependencies:

- The main [versions database](https://github.com/kata-containers/kata-containers/blob/main/versions.yaml).
- The [test specific versions database](https://github.com/kata-containers/tests/blob/main/versions.yaml).

These files are used by the CI to ensure a reproducible test and build environment.

### VETH

A VETH device is a virtual ethernet device. Packets transmitted on one
end of the VETH pair are immediately delivered to the other end. In
the container ecosystem, a network plugin creates a VETH device to act
as a tunnel between the network namespace created for a container and
the host network namespace by placing one end of the VETH pair in the
container network namespace while the other end would be placed in the
host network namespace.

### VFIO

["Virtual Function I/O"](https://www.kernel.org/doc/Documentation/vfio.txt)
is a Linux kernel framework which allows host devices to be "shared"
into a [VM](#vm) ("device assignment").

### Virtcontainers

[`virtcontainers`](https://github.com/kata-containers/kata-containers/tree/main/src/runtime/virtcontainers)
is a golang package that forms the core of the golang
[runtime](#runtime). It is used to abstract away the complexity of
handling different hypervisors, hardware architectures, container
standards and networking models behind a simple API.

### virtio

It is a specification for a family of virtual devices. The purpose is that a guests can use efficient and standard devices with help of para virtualization.

### Virtio-fs

A [shared file system protocol](https://virtio-fs.gitlab.io),
used to allow the Kata [VM](#vm)'s access files on the host. Required
a daemon (`virtiofsd`) to be running on the host.

Successor to [9pfs](#9pfs).

### Virtual Machine Monitor

Computer software, firmware or hardware that creates and runs virtual
machines.

### Virtual Machine Software

A software program or operating system that not only exhibits the
behaviour of a separate computer, but is also capable of performing
tasks such as running applications and programs like a separate
computer.

### VM

A Virtual Machine created by a [hypervisor](#hypervisor) that gives
processes inside it the impression they are running on a real system
(real hardware).

### VM Caching

VMCache is a feature similar to [VM templating](#vm-templating) which boosts
performance for certain use-cases.

See the
[VM Caching document](https://github.com/kata-containers/kata-containers/blob/main/docs/how-to/what-is-vm-cache-and-how-do-I-use-it.md)
for further details.

### VM Factory

See [VM caching](#vm-caching) and [VM templating](#vm-templating).

### VMT

The Vulnerability Disclosure Process.
See the [Vulnerability Management Process](https://github.com/kata-containers/community/blob/main/VMT/VMT.md).

### VM Templating

A performance feature that creates (or more strictly _clones_) a new
[VM](#vm) to host a [container](#container) from an existing
pre-created "template VM".

See the
[VM Templating document](https://github.com/kata-containers/kata-containers/blob/main/docs/how-to/what-is-vm-templating-and-how-do-I-use-it.md)
for further details.

### VSOCK

It is a type of socket that allows communication between [VM](#vm)'s
and the host they are running on without requiring a network.

### VT-x

[VT-x](https://en.wikipedia.org/wiki/X86_virtualization#Intel-VT-x) is
the set of Intel CPU features that allow the creation of [VM](#vm)'s.

Linux uses VT-x on Intel systems via [KVM](#kvm) to isolate the VM
from the host environment.

## W

### Website

The main [Kata Containers](#kata-containers) web site is:
https://katacontainers.io.

### Workload

The program or application the user interacting with the
[container manager](#container-manager) has requested to be run.

See: https://github.com/kata-containers/kata-containers/blob/main/docs/design/architecture/README.md#workload

## X

### `x86_64`

Intel 64-bit hardware (chip) architecture. One of the platforms that
[Kata Containers](#kata-containers)
[operates on](https://github.com/kata-containers/kata-containers/tree/main/src/runtime#platform-support).

## Y

### YAML

Human and machine readable text
[file format](https://en.wikipedia.org/wiki/YAML)
used for the
[versions database](#versions-database).

## Z

---

[0-9](#0-9) |
[A](#a) | [B](#b) | [C](#c) | [D](#d) | [E](#e) | [F](#f) | [G](#g) |
[H](#h) | [I](#i) | [J](#j) | [K](#k) | [L](#l) | [M](#m) | [N](#n) |
[O](#o) | [P](#p) | [Q](#q) | [R](#r) | [S](#s) | [T](#t) | [U](#u) |
[V](#v) | [W](#w) | [X](#x) | [Y](#y) | [Z](#z)

---
