# Firecracker Go SDK: A Complete Learning Guide

> **From REST API to idiomatic Go — a textbook-style deep dive into `github.com/firecracker-microvm/firecracker-go-sdk`, the library that powers Lambda, Fargate, Fly.io, Kata Containers, and dozens of production serverless platforms.**

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Why an SDK Is Needed](#2-why-an-sdk-is-needed)
3. [Repository Structure](#3-repository-structure)
4. [Folder-by-Folder Explanation](#4-folder-by-folder-explanation)
5. [File-by-File Walkthrough](#5-file-by-file-walkthrough)
6. [The Client Object](#6-the-client-object)
7. [The Machine Object](#7-the-machine-object)
8. [The Config Object](#8-the-config-object)
9. [Networking Configuration](#9-networking-configuration)
10. [Drives (Block Devices)](#10-drives-block-devices)
11. [Root Filesystem Configuration](#11-root-filesystem-configuration)
12. [Kernel Configuration](#12-kernel-configuration)
13. [Logging](#13-logging)
14. [Error Handling](#14-error-handling)
15. [VM Lifecycle](#15-vm-lifecycle)
16. [The Handler Chain Architecture](#16-the-handler-chain-architecture)
17. [Execution Flow](#17-execution-flow)
18. [Boot Workflow](#18-boot-workflow)
19. [API Calls Mapped to REST Endpoints](#19-api-calls-mapped-to-rest-endpoints)
20. [Example Program Walkthrough](#20-example-program-walkthrough)
21. [Best Practices](#21-best-practices)
22. [Common Mistakes](#22-common-mistakes)
23. [Lessons Learned](#23-lessons-learned)
24. [Key Takeaways](#24-key-takeaways)
25. [Further Reading](#25-further-reading)
26. [References](#26-references)

---

## 1. Introduction

The **Firecracker Go SDK** (`github.com/firecracker-microvm/firecracker-go-sdk`) is the official Go library for programmatically controlling Firecracker microVMs. It wraps Firecracker's REST API in a **two-layer abstraction**:

1. A **low-level `Client`** that maps 1-to-1 to REST endpoints (one Go method per `PUT` / `PATCH` / `GET` call).
2. A **high-level `Machine`** that orchestrates the *entire* lifecycle of a microVM through a composable **handler chain**.

```mermaid
flowchart TB
    USER[Your Go Program]
    SDK[firecracker-go-sdk]
    API[Firecracker REST API over Unix socket]
    VMM[Firecracker VMM Process]
    KVM[Linux KVM]

    USER --> SDK
    SDK --> API
    API --> VMM
    VMM --> KVM
```

> **WHY before HOW** — Firecracker's REST API is intentionally minimal and stateless. Without an SDK, every user must re-implement process spawning, socket wiring, configuration sequencing, and cleanup. The SDK turns *200 lines of orchestration* into *one `m.Start(ctx)` call*.

---

## 2. Why an SDK Is Needed

You might ask: *“Why not just `curl --unix-socket` directly?”* Let us list the friction the SDK removes:

| Concern | Raw REST API | Go SDK |
|---|---|---|
| Spawn Firecracker process | Manual `os/exec` | `StartVMMHandler` |
| Open API socket | Manual `os.Create` | `Client.NewUnixSocketTransport` |
| Configure logger / metrics FIFOs | Manual `mkfifo` | `CreateLogFilesHandler` |
| Sequence config calls | Manual ordering | Built-in handler chain |
| Tear down on failure | Manual cleanup | Automatic (deferred) |
| Rate limiters, MMDS, vsock, balloon | Verbose JSON | Typed structs |
| Validate config | DIY | `Config.Validate()` |
| CNI networking | DIY plugin calls | `CNIConfiguration` struct |

> **TIP** — Even if your project does not use Go, the SDK is worth studying: it is the *canonical reference* for the order of Firecracker REST calls and the edge cases of state management.

---

## 3. Repository Structure

The SDK repository (`github.com/firecracker-microvm/firecracker-go-sdk`) is organized as a single Go module with several subpackages:

```mermaid
flowchart TB
    ROOT[firecracker-go-sdk/]
    ROOT --> TOP[Top-level files<br/>firecracker.go, machine.go,<br/>drives.go, network.go, jailer.go,<br/>snapshot.go, balloon.go,<br/>kernelargs.go, command_builder.go,<br/>handlers.go, opts.go,<br/>pointer_helpers.go, rate_limiter.go,<br/>client_transports.go, swagger.go,<br/>utils.go, version.go, doc.go]
    ROOT --> CLIENT[client/<br/>OpenAPI-generated REST client]
    ROOT --> CNI[cni/<br/>CNI plugin integration]
    ROOT --> VSOCK[vsock/<br/>Host↔guest vsock helpers]
    ROOT --> FCT[fctesting/<br/>Testing utilities]
    ROOT --> EX[examples/<br/>cmd/snapshotting/]
    ROOT --> INT[internal/<br/>Internal helpers]
    ROOT --> DOC[docs/]
    ROOT --> TD[testdata/]
    ROOT --> MK[Makefile, go.mod,<br/>CHANGELOG.md, HACKING.md]
```

---

## 4. Folder-by-Folder Explanation

### Top-level files

| File | Responsibility |
|---|---|
| `firecracker.go` | Defines the `Client` type that wraps the OpenAPI-generated REST client. |
| `machine.go` | Defines the `Machine` type — the high-level VM lifecycle handle. |
| `machineiface.go` | Interface definitions for `Machine` to support testing/mocking. |
| `drives.go` | Block device types and `DrivesBuilder`. |
| `network.go` | `NetworkInterface`, `StaticNetworkConfiguration`, `CNIConfiguration`. |
| `jailer.go` | `JailerConfig`, `JailerCommandBuilder`, validation. |
| `snapshot.go` | Snapshot create / load logic. |
| `balloon.go` | Memory balloon device support. |
| `kernelargs.go` | Parsing and validation of kernel command-line arguments. |
| `command_builder.go` | Builds the `*exec.Cmd` for the Firecracker process. |
| `handlers.go` | The `Handler`, `HandlerList`, and all pre-built handlers. |
| `client_transports.go` | HTTP transport implementations (Unix socket, logging). |
| `opts.go` | Functional options for `NewMachine`. |
| `pointer_helpers.go` | `Bool`, `String`, `Int`, `Int64` for swagger pointer fields. |
| `rate_limiter.go` | Token-bucket rate limiters (`TokenBucketBuilder`, `NewRateLimiter`). |
| `swagger.go` | Embedded swagger/OpenAPI metadata. |
| `utils.go` | Generic helpers. |
| `version.go` | SDK version constant. |
| `doc.go` | Package-level GoDoc. |

### Subdirectories

| Folder | Purpose |
|---|---|
| `client/` | **Auto-generated** OpenAPI client (one method per Firecracker REST endpoint). Do not edit by hand. |
| `cni/` | Wrapper around the CNI plugin invocation (`tc-redirect-tap` etc.). |
| `vsock/` | Helpers for virtio-vsock communication between host and guest. |
| `fctesting/` | Test fixtures and helpers used by SDK tests. |
| `examples/cmd/snapshotting/` | A runnable example program demonstrating snapshot create/load. |
| `internal/` | Internal helpers not part of the public API. |
| `docs/` | Long-form documentation (mostly Markdown). |
| `testdata/` | Sample kernel images, rootfs, and Firecracker binaries used in tests. |

---

## 5. File-by-File Walkthrough

Let us open each critical file conceptually and read its purpose.

### `client_transports.go` — How the SDK talks to Firecracker

```go
func NewUnixSocketTransport(socketPath string, logger *logrus.Entry, debug bool) *http.Transport {
    return &http.Transport{
        DialContext: func(ctx context.Context, _, _ string) (net.Conn, error) {
            var d net.Dialer
            return d.DialContext(ctx, "unix", socketPath)
        },
        // ... additional config ...
    }
}
```

**What this does:**

- Creates an `http.Transport` that *dials a Unix socket* instead of TCP.
- The hostname argument (`_`) is ignored because the actual transport is the socket path.
- All subsequent REST calls (`Client.PutMachineConfiguration`, etc.) reuse this transport.

> **WHY before HOW** — Why a custom transport? Because Firecracker only listens on a **Unix socket**, not TCP. Go's default `http.Transport` dials TCP, so we override `DialContext` to dial the socket instead.

### `pointer_helpers.go` — Taming OpenAPI's pointer fields

```go
func Int(v int) *int { return &v }
func Int64(v int64) *int64 { return &v }
func String(v string) *string { return &v }
func Bool(v bool) *bool { return &v }
```

**What this does:**

- The OpenAPI generator emits *pointer types* for optional fields (e.g., `*int64` instead of `int64`).
- These helpers let you write `firecracker.Int64(1024)` instead of `tmp := int64(1024); &tmp`.

> **TIP** — The companion dereference helpers (`IntValue`, `StringValue`, etc.) extract the underlying value with a default fallback.

### `machine.go` — The high-level VM handle

```go
type Machine struct {
    Cfg          Config
    logger       *logrus.Entry
    Client       *Client
    cmd          *exec.Cmd
    exitCh       chan error
    // ... internal fields ...
}
```

The `Machine` carries:

- `Cfg` — the validated configuration.
- `Client` — the REST API client.
- `cmd` — the running Firecracker subprocess.
- `exitCh` — a channel that fires when the VMM exits.

> **WHY before HOW** — Why store the `*exec.Cmd` inside `Machine`? Because `Machine.StopVMM()` and `Machine.Wait(ctx)` both need to interact with the underlying OS process. Holding the `*exec.Cmd` lets the SDK cleanly `kill()` the process on shutdown.

---

## 6. The Client Object

`Client` (`firecracker.go`) is the *thin* layer between your code and Firecracker's REST API.

```go
type Client struct {
    firecracker *client.Firecracker  // OpenAPI-generated
    logger      *logrus.Entry
}
```

### Constructor

```go
func NewClient(socketPath string, configOpt ...ClientOption) (*Client, error)
```

Internally, it:

1. Builds a Unix-socket transport via `NewUnixSocketTransport`.
2. Wraps it in a swagger-generated `runtime.Client`.
3. Returns a `*Client` you can use to call REST endpoints.

### Example: setting vCPUs and memory

```go
c, err := firecracker.NewClient("/tmp/fc.sock")
if err != nil {
    log.Fatalf("client: %v", err)
}

err = c.PutMachineConfiguration(ctx, &models.MachineConfiguration{
    VcpuCount:  firecracker.Int(2),
    MemSizeMib: firecracker.Int64(1024),
})
```

**Line-by-line:**

| Line | Purpose |
|---|---|
| `firecracker.NewClient(...)` | Creates a client bound to `/tmp/fc.sock`. |
| `&models.MachineConfiguration{...}` | Build the request body. |
| `firecracker.Int(2)` | Helper to take the address of an `int` literal. |
| `firecracker.Int64(1024)` | Helper to take the address of an `int64` literal. |
| `c.PutMachineConfiguration(ctx, ...)` | Sends `PUT /machine-config` over the socket. |

### One Client method per REST endpoint

| Client method | HTTP | Path |
|---|---|---|
| `PutMachineConfiguration` | `PUT` | `/machine-config` |
| `PutGuestBootSource` | `PUT` | `/boot-source` |
| `PutGuestDriveByID` | `PUT` | `/drives/{id}` |
| `PutGuestNetworkInterfaceByID` | `PUT` | `/network-interfaces/{id}` |
| `CreateSyncAction` | `PUT` | `/actions` |
| `CreateSnapshot` | `PUT` | `/snapshot` |
| `LoadSnapshot` | `PUT` | `/snapshot/load` |
| `PatchVM` | `PATCH` | `/vm` |
| `GetInstanceInfo` | `GET` | `/vm` |

> **IMPORTANT** — The Client is *stateless* and *idempotent*. You may call its methods in any order, as long as Firecracker’s own constraints (e.g., must set boot source before starting) are satisfied.

---

## 7. The Machine Object

`Machine` (`machine.go`) is the SDK's headline type. It encapsulates a running microVM.

### Constructor

```go
func NewMachine(ctx context.Context, cfg Config, opts ...Option) (*Machine, error)
```

- Returns `ErrAlreadyStarted` if invoked twice with the same VMID.
- Validates `cfg` via `cfg.Validate()`.
- Sets up logging, the Client, and the handler chain.

### Key methods

| Method | Purpose |
|---|---|
| `Start(ctx)` | Spawns the VMM and runs the full handler chain. |
| `Wait(ctx)` | Blocks until the VMM process exits or context cancels. |
| `StopVMM()` | Kills the VMM process immediately (non-graceful). |
| `Shutdown(ctx)` | Asks the VMM to exit cleanly via the API. |
| `PauseVM(ctx, opts...)` | Pauses the guest (saves vCPU state). |
| `ResumeVM(ctx)` | Resumes a paused guest. |
| `CreateBalloon(ctx)` | Wires up the memory-balloon device. |
| `UpdateBalloon(ctx, mib)` | Adjusts guest memory size at runtime. |
| `CreateSnapshot(ctx, memFile, snapFile, opts...)` | Saves a snapshot. |
| `SetMetadata(ctx, k, v)` | Sets a single MMDS key. |
| `GetMetadata(ctx, v)` | Reads MMDS metadata. |

> **WARNING** — `StopVMM()` does *not* allow the guest to flush its disks or finish syscalls. Always prefer `Shutdown(ctx)` for graceful termination; reserve `StopVMM()` for stuck/crashed guests.

---

## 8. The Config Object

`Config` (`opts.go`, validated by `Config.Validate()`) is the *complete specification* for a microVM.

```go
type Config struct {
    VMID            string
    SocketPath      string
    KernelImagePath string
    InitrdPath      string
    KernelArgs      string
    Drives          []models.Drive
    NetworkInterfaces []NetworkInterface
    VsockDevices    []VsockDevice
    MachineConfig   models.MachineConfiguration
    LogFifo         string
    LogPath         string
    MetricsFifo     string
    MetricsPath     string
    MmdsAddress     string
    MmdsVersion     string  // "MMDSv1" or "MMDSv2"
    JailerCfg       *JailerConfig
    Snapshot        *SnapshotConfig
    // ... many more ...
}
```

### Validation

```go
if err := cfg.Validate(); err != nil {
    return nil, fmt.Errorf("invalid config: %w", err)
}
```

The SDK rejects:

- Missing `KernelImagePath`.
- Empty `SocketPath`.
- A `JailerCfg` without a root drive.
- Conflicting CNI/static-with-IP and multi-NIC setups.

> **WHY before HOW** — Why centralize validation in one method? Because errors caught *before* spawning Firecracker are far cheaper to debug than a guest that mysteriously fails to boot. The SDK makes “fail fast on bad config” a design principle.

---

## 9. Networking Configuration

Firecracker only supports **Linux TAP devices**. The SDK offers two ways to wire them up.

### Option A — Static TAP (you create the device yourself)

```go
cfg := firecracker.Config{
    // ...
    NetworkInterfaces: []firecracker.NetworkInterface{{
        StaticConfiguration: &firecracker.StaticNetworkConfiguration{
            HostDevName: "tap0",
        },
        // optional rate limiter
    }},
}
```

You, the operator, are responsible for:

```bash
ip tuntap add dev tap0 mode tap
ip addr add 172.16.0.1/24 dev tap0
ip link set tap0 up
```

### Option B — CNI-managed TAP (recommended)

```go
cfg := firecracker.Config{
    // ...
    NetworkInterfaces: []firecracker.NetworkInterface{{
        CNIConfiguration: &firecracker.CNIConfiguration{
            NetworkName: "fcnet",
            IfName:      "veth0",
        },
    }},
}
```

With this configuration, the SDK invokes a **CNI plugin chain** (typically `ptp` + `firewall` + `tc-redirect-tap`) to create the TAP, assign an IP, and route traffic.

CNI config example (`/etc/cni/conf.d/fcnet.conflist`):

```json
{
  "name": "fcnet",
  "cniVersion": "0.3.1",
  "plugins": [
    {"type": "ptp", "ipMasq": true,
     "ipam": {"type": "host-local",
              "subnet": "192.168.127.0/24",
              "resolvConf": "/etc/resolv.conf"}},
    {"type": "firewall"},
    {"type": "tc-redirect-tap"}
  ]
}
```

After `m.Start(ctx)` returns successfully, the assigned IP is available at:

```go
m.NetworkInterfaces[0].StaticConfiguration.IPConfiguration.IPAddr
```

```mermaid
flowchart LR
    SDK[SDK: SetupNetwork handler]
    CNI[CNI Plugin Chain<br/>ptp → firewall → tc-redirect-tap]
    TAP[TAP device on host]
    GUEST[virtio-net in guest]
    SDK --> CNI --> TAP --> GUEST
```

> **IMPORTANT** — When using CNI (or static-with-IP), the VM is **restricted to a single network interface**. Plan capacity accordingly.

---

## 10. Drives (Block Devices)

Drives are configured via the `DrivesBuilder` (`drives.go`):

```go
drives := firecracker.NewDrivesBuilder(rootfsPath).
    WithRootDrive(rootfsPath, firecracker.WithReadOnly(false)).
    Build()
```

### Available options

| Option | Effect |
|---|---|
| `WithDriveID(id)` | Set the drive ID (defaults to `rootfs`). |
| `WithReadOnly(bool)` | Mount read-only. |
| `WithCacheType(...)` | `Unsafe`, `Writeback` (default). |
| `WithIoEngine("Async" / "Sync")` | Block I/O backend. |
| `WithPartuuid(uuid)` | Use a partition UUID instead of `vda`. |
| `WithRateLimiter(*RateLimiter)` | Apply a token-bucket limiter. |

### Attaching multiple drives

```go
drives := firecracker.NewDrivesBuilder(rootfs).
    WithRootDrive(rootfs, firecracker.WithReadOnly(true)).
    AddDrive(dataDisk, false, firecracker.WithDriveID("data")).
    Build()
```

---

## 11. Root Filesystem Configuration

The rootfs is the *first* drive attached and the one marked `is_root_device=true`:

```go
firecracker.NewDrivesBuilder(rootfsPath).
    WithRootDrive(rootfsPath, firecracker.WithReadOnly(false))
```

The generated `models.Drive` includes:

```go
{
    DriveID:      firecracker.String("rootfs"),
    PathOnHost:   firecracker.String(rootfsPath),
    IsRootDevice: firecracker.Bool(true),
    IsReadOnly:   firecracker.Bool(false),
}
```

> **TIP** — Pair this with `KernelArgs = "console=ttyS0 reboot=k panic=1 root=/dev/vda"` so the guest kernel mounts the right block device as `/`.

---

## 12. Kernel Configuration

The kernel is set directly via `Config`:

```go
cfg := firecracker.Config{
    KernelImagePath: "/srv/images/vmlinux",
    InitrdPath:      "/srv/images/initrd.img",  // optional
    KernelArgs:      "console=ttyS0 reboot=k panic=1 ip=dhcp",
}
```

`KernelArgs` is parsed and validated by `kernelargs.go`. Common pitfalls:

- Forgetting `console=ttyS0` ⇒ no serial output for debugging.
- Forgetting `reboot=k` ⇒ guest can not be cleanly reset.
- Forgetting `panic=1` ⇒ kernel panics cause hangs instead of reboots.

---

## 13. Logging

Firecracker writes logs to either a FIFO (`LogFifo`) or a file (`LogPath`). The SDK supports both via `BootstrapLogging` and `CreateLogFiles` handlers.

```go
cfg := firecracker.Config{
    LogPath:     "/var/log/firecracker.log",
    MetricsPath: "/var/log/firecracker.metrics",
}
```

The SDK also accepts a custom logger via functional options:

```go
logger := logrus.New()
logger.SetLevel(logrus.DebugLevel)

m, err := firecracker.NewMachine(ctx, cfg, firecracker.WithLogger(logger))
```

> **WHY before HOW** — Why pass a logger? Because the SDK itself logs every REST call, every handler transition, and every error. A real logger (vs the default no-op) is invaluable during development.

---

## 14. Error Handling

The SDK uses idiomatic Go error returns — no panics in the public API.

### Common error patterns

```go
m, err := firecracker.NewMachine(ctx, cfg)
if err != nil {
    return fmt.Errorf("new machine: %w", err)
}
defer m.StopVMM()

if err := m.Start(ctx); err != nil {
    return fmt.Errorf("start: %w", err)
}
defer m.Shutdown(ctx)

if err := m.Wait(ctx); err != nil {
    return fmt.Errorf("wait: %w", err)
}
```

### Sentinel errors

| Sentinel | Meaning |
|---|---|
| `ErrAlreadyStarted` | `NewMachine` called twice on the same VMID. |
| `ErrLoggerNotInitialized` | A handler ran before logging was set up. |
| `ErrNoNetwork` | `WaitForGuestNetwork` reached timeout. |

### Errors from the REST layer

REST errors propagate as `*client.RuntimeError` and `*client.ApiResponseError`. Inspect them with `errors.As`:

```go
var apiErr *client.RuntimeError
if errors.As(err, &apiErr) {
    log.Printf("Firecracker runtime error: %v", apiErr)
}
```

> **TIP** — Always log the **Firecracker logs** (`LogPath` or `LogFifo`) alongside the Go error. Firecracker’s own diagnostics often pin down the exact failure in a way the SDK cannot.

---

## 15. VM Lifecycle

A microVM passes through a well-defined state machine.

```mermaid
stateDiagram-v2
    [*] --> Created: NewMachine(cfg)
    Created --> Running: Start(ctx)
    Running --> Paused: PauseVM(ctx)
    Paused --> Running: ResumeVM(ctx)
    Running --> ShuttingDown: Shutdown(ctx)
    Paused --> ShuttingDown: Shutdown(ctx)
    ShuttingDown --> [*]
    Running --> [*]: StopVMM() (forced)
```

### Lifecycle methods

| Method | Effect | Idempotent? |
|---|---|---|
| `NewMachine` | Construct | No |
| `Start` | Spawn + configure VMM | No |
| `Wait` | Block until exit | Yes |
| `PauseVM` | Suspend vCPUs | Yes |
| `ResumeVM` | Resume vCPUs | Yes |
| `Shutdown` | Graceful exit | Yes |
| `StopVMM` | Forced kill | Yes |

---

## 16. The Handler Chain Architecture

The SDK does **not** call REST endpoints directly from `Start`. Instead, `Start` runs a *handler chain* — an ordered list of `Handler` values, each named and run sequentially.

```mermaid
sequenceDiagram
    participant Caller as m.Start(ctx)
    participant Chain as HandlerList
    participant H1 as StartVMM
    participant H2 as BootstrapLogging
    participant H3 as CreateMachine
    participant H4 as CreateBootSource
    participant H5 as AttachDrives
    participant H6 as CreateNetworkInterfaces
    participant H7 as SetupNetwork
    Caller->>Chain: Run(ctx, m)
    Chain->>H1: spawn firecracker process
    Chain->>H2: open FIFOs
    Chain->>H3: PUT /machine-config + /logger + /metrics
    Chain->>H4: PUT /boot-source
    Chain->>H5: PUT /drives/{id}
    Chain->>H6: PUT /network-interfaces/{id}
    Chain->>H7: invoke CNI plugin or check TAP
    Chain-->>Caller: nil (success)
```

### The default handler order

```
StartVMMHandler
  → BootstrapLoggingHandler
  → CreateLogFilesHandler
  → CreateMachineHandler
  → CreateBootSourceHandler
  → AttachDrivesHandler
  → CreateNetworkInterfacesHandler
  → AddVsocksHandler
  → SetMetadataHandler
  → ConfigMmdsHandler
  → LinkFilesToRootFSHandler
  → SetupNetworkHandler
  → SetupKernelArgsHandler
  → (optional) CreateBalloonHandler
  → (optional) LoadSnapshotHandler
```

> **WHY before HOW** — Why a chain instead of one big `Start()` method? Because real-world systems need to *inject custom steps* (e.g., add an MMDS key, attach a custom device, load a kernel module). The chain lets you `Append`, `Prepend`, or `InsertAfter` named handlers without forking the SDK.

### Custom handler example

```go
customHandler := firecracker.Handler{
    Name: "my.CustomStep",
    Fn: func(ctx context.Context, m *firecracker.Machine) error {
        return m.Client.PutMmds(ctx, &models.Mmds{
            // ... your metadata ...
        })
    },
}
```

You then splice it into the default chain using helpers like `Handlers.InsertAfter("network", customHandler)`.

---

## 17. Execution Flow

End-to-end, when you call `m.Start(ctx)`, the following happens:

```mermaid
sequenceDiagram
    participant App as Your Code
    participant SDK as Machine.Start
    participant FS as Filesystem (kernel, rootfs, socket)
    participant Proc as OS Process (firecracker)
    participant REST as REST API over Unix socket
    participant KVM as Linux KVM

    App->>SDK: Start(ctx)
    SDK->>FS: Validate files exist
    SDK->>Proc: exec firecracker --api-sock /tmp/fc.sock
    Proc-->>SDK: API socket ready
    SDK->>REST: PUT /machine-config
    SDK->>REST: PUT /boot-source
    SDK->>REST: PUT /drives/rootfs
    SDK->>REST: PUT /network-interfaces/eth0
    SDK->>REST: PUT /actions {InstanceStart}
    REST->>Proc: guest boots
    Proc->>KVM: load kernel, enter guest mode
    KVM-->>Proc: VM-exit on I/O
    Proc->>REST: (none — guest is now running)
    SDK-->>App: nil (success)
```

---

## 18. Boot Workflow

What happens inside the guest immediately after `InstanceStart`?

```mermaid
sequenceDiagram
    participant KVM as Linux KVM
    participant Guest as Guest Linux Kernel
    participant Init as init / systemd
    participant App as User Application

    KVM->>Guest: jump to kernel entry point
    Guest->>Guest: decompress self (if bzImage)
    Guest->>Guest: parse boot args from kernelargs.go
    Guest->>Guest: initialize virtio-net, virtio-block
    Guest->>Guest: mount /dev/vda as /
    Guest->>Init: exec /sbin/init (PID 1)
    Init->>App: start user workloads (if any)
```

The boot is *fast* (~125 ms cold) because:

- No BIOS/UEFI
- No bootloader
- Direct vCPU entry to the kernel image
- Minimal virtio device set

> **NOTE** — Booting a guest *application* (e.g., your server) typically takes longer than booting the *kernel*. Plan for both in your latency SLOs.

---

## 19. API Calls Mapped to REST Endpoints

For completeness, here is the full mapping the SDK performs during `Start`:

| Step | SDK call | REST endpoint |
|---|---|---|
| Spawn VMM | (no REST) | n/a |
| Configure logger | `PutLogger` | `PUT /logger` |
| Configure metrics | `PutMetrics` | `PUT /metrics` |
| Set vCPUs/RAM | `PutMachineConfiguration` | `PUT /machine-config` |
| Set boot source | `PutGuestBootSource` | `PUT /boot-source` |
| Attach drives | `PutGuestDriveByID` | `PUT /drives/{id}` |
| Attach NICs | `PutGuestNetworkInterfaceByID` | `PUT /network-interfaces/{id}` |
| Add vsocks | `PutGuestVsock` | `PUT /vsocks/{id}` |
| Start guest | `CreateSyncAction` | `PUT /actions` |

---

## 20. Example Program Walkthrough

Let us dissect a complete program that launches a microVM with logging and graceful shutdown.

```go
package main

import (
    "context"
    "log"
    "os"

    firecracker "github.com/firecracker-microvm/firecracker-go-sdk"
    "github.com/firecracker-microvm/firecracker-go-sdk/client/models"
)

func main() {
    ctx := context.Background()

    rootfsPath := os.Args[1]
    kernelPath := "/srv/images/vmlinux"

    drives := firecracker.NewDrivesBuilder(rootfsPath).
        WithRootDrive(rootfsPath, firecracker.WithReadOnly(false)).
        Build()

    cfg := firecracker.Config{
        VMID:            "demo-vm",
        SocketPath:      "/tmp/firecracker.sock",
        KernelImagePath: kernelPath,
        KernelArgs:      "console=ttyS0 reboot=k panic=1 ip=dhcp",
        Drives:          drives,
        MachineConfig: models.MachineConfiguration{
            VcpuCount:  firecracker.Int(2),
            MemSizeMib: firecracker.Int64(1024),
        },
        LogPath:     "/tmp/firecracker.log",
        MetricsPath: "/tmp/firecracker.metrics",
    }

    m, err := firecracker.NewMachine(ctx, cfg)
    if err != nil {
        log.Fatalf("NewMachine: %v", err)
    }
    defer m.StopVMM()

    if err := m.Start(ctx); err != nil {
        log.Fatalf("Start: %v", err)
    }
    defer m.Shutdown(ctx)

    log.Printf("VM %s is running. Press Ctrl-C to stop.", cfg.VMID)

    if err := m.Wait(ctx); err != nil {
        log.Printf("VM exited: %v", err)
    }
}
```

### Line-by-line explanation

| Line | Purpose |
|---|---|
| `ctx := context.Background()` | Root context; replace with one that cancels on SIGINT in production. |
| `drives := firecracker.NewDrivesBuilder(rootfsPath).WithRootDrive(...)` | Build the root-drive attachment. |
| `KernelArgs: "console=ttyS0 ..."` | Critical: serial console + clean reboot + panic auto-restart. |
| `firecracker.Int(2)` | Helper for pointer-to-int literal. |
| `LogPath: "/tmp/firecracker.log"` | Captures Firecracker VMM logs to disk. |
| `defer m.StopVMM()` | Safety net in case `Shutdown` fails. |
| `m.Start(ctx)` | Runs the entire handler chain. |
| `m.Wait(ctx)` | Blocks until VMM exits or context cancels. |

> **TIP** — In production, replace `log.Fatalf` with structured logging (e.g., `logrus` or `zap`), and add a signal handler that triggers `Shutdown(ctx)`.

---

## 21. Best Practices

1. **Always validate before starting.** Call `cfg.Validate()` in tests even though `NewMachine` does it for you.
2. **Use CNI for networking** unless you have a strong reason not to. Static TAPs are error-prone.
3. **Run through the Jailer in production.** Build the config with `JailerCfg` set.
4. **Capture both Firecracker logs *and* serial console output** during debugging.
5. **Use rate limiters** to prevent noisy-neighbor issues.
6. **Use snapshots** to make cold starts fast in high-density deployments.
7. **Pass `context.Context`** everywhere — never use `context.Background()` blindly in long-running services.
8. **Inject custom handlers** for application-specific setup (e.g., MMDS injection).
9. **Pin SDK and Firecracker versions** in production to avoid snapshot incompatibilities.
10. **Test with `fctesting`** — the SDK ships with helpers that spin up VMs in CI without manual setup.

---

## 22. Common Mistakes

| Mistake | Symptom | Fix |
|---|---|---|
| Forgetting `console=ttyS0` in `KernelArgs` | No serial output for debugging | Add it |
| Using `Tap0` with the wrong permissions | Guest has no network | `chown` the TAP to the Jailer UID/GID |
| Calling `Start` twice | `ErrAlreadyStarted` | Construct a fresh `Machine` per VM |
| Mixing CNI and multi-NIC | Validation error | One NIC per VM in CNI/static-with-IP mode |
| Hardcoding `/tmp/fc.sock` | Socket clashes across processes | Use a unique per-VM socket path |
| Ignoring Firecracker logs | Cryptic Go errors | Read `LogPath` always |
| Forgetting to `Shutdown`/`StopVMM` | Orphaned firecracker processes | Use `defer m.StopVMM()` immediately after `NewMachine` |
| Using a non-existent kernel path | `os.IsNotExist` from VMM | Verify with `os.Stat` before `NewMachine` |
| Snapshot version mismatch | Guest fails to restore | Pin both Firecracker and the SDK version |
| Wrong cgroup setup for Jailer | `permission denied` | Match UID/GID to `/etc/subuid`, `/etc/subgid` |

> **WARNING** — The single most common production incident is **leftover Firecracker processes** consuming memory. Always defer cleanup.

---

## 23. Lessons Learned

1. **Two-layer abstractions age well.** Splitting `Client` (REST mapping) from `Machine` (lifecycle orchestration) keeps each layer testable and replaceable.
2. **Handler chains > monoliths.** The handler chain pattern is why the SDK is extensible without forking.
3. **Generated clients + hand-written glue** is a sweet spot. Pure codegen is brittle; pure hand-roll is tedious.
4. **Validate eagerly, fail fast.** Centralized `Config.Validate()` saves hours of debugging.
5. **Logs are the API.** Both Firecracker's logs and the SDK's logger should always be on in non-trivial environments.
6. **Idempotency matters.** Each lifecycle method (`Pause`, `Resume`, `Shutdown`) must be safely callable multiple times.
7. **Pointer helpers are not a hack.** They tame OpenAPI's pointer-everywhere style into idiomatic Go.
8. **CNI is the future.** Static TAPs are a stepping stone; CNI-based networking is the production pattern.

---

## 24. Key Takeaways

- The SDK wraps Firecracker’s REST API in **two layers**: a thin `Client` and a high-level `Machine`.
- The **`Machine`** is the unit of lifecycle: `NewMachine` → `Start` → `Wait` → `Shutdown`.
- A **`HandlerList`** of named handlers drives the startup sequence; it is extensible.
- The **`Config`** struct collects everything (kernel, drives, network, jailer, snapshot) and is validated centrally.
- **Networking** supports static TAPs or CNI plugins — choose CNI for production.
- **Logging**, **error handling**, and **rate limiting** are first-class.
- The SDK is the canonical reference for Firecracker’s REST call ordering.

---

## 25. Further Reading

- **Source code itself.** Read `machine.go`, `handlers.go`, and `drives.go` end-to-end.
- **[firectl](https://github.com/firecracker-microvm/firectl)** — a CLI built on the SDK, ideal for learning patterns.
- **Kata Containers** — uses the SDK to spin up containerd shims inside Firecracker VMs.
- **firecracker-containerd** — another production-grade integration.
- **The official Firecracker design doc** — context for the REST endpoints the SDK wraps.

---

## 26. References

1. Firecracker Go SDK GitHub Repository. [https://github.com/firecracker-microvm/firecracker-go-sdk](https://github.com/firecracker-microvm/firecracker-go-sdk)
2. Firecracker Go SDK on pkg.go.dev. [https://pkg.go.dev/github.com/firecracker-microvm/firecracker-go-sdk](https://pkg.go.dev/github.com/firecracker-microvm/firecracker-go-sdk)
3. Firecracker REST API Specification. [https://github.com/firecracker-microvm/firecracker/blob/main/api_server/swagger/firecracker.yaml](https://github.com/firecracker-microvm/firecracker/blob/main/api_server/swagger/firecracker.yaml)
4. Firecracker Design Document. [https://github.com/firecracker-microvm/firecracker/blob/main/docs/design.md](https://github.com/firecracker-microvm/firecracker/blob/main/docs/design.md)
5. CNI Specification. [https://github.com/containernetworking/cni](https://github.com/containernetworking/cni)
6. tc-redirect-tap plugin. [https://github.com/awslabs/tc-redirect-tap](https://github.com/awslabs/tc-redirect-tap)
7. firectl — CLI reference client. [https://github.com/firecracker-microvm/firectl](https://github.com/firecracker-microvm/firectl)
8. Agache, A., et al. — *Firecracker: Lightweight Virtualization for Serverless Applications*, NSDI 2020.
9. rust-vmm community. [https://github.com/rust-vmm](https://github.com/rust-vmm)
10. OpenAPI Generator (Go). [https://github.com/OpenAPITools/openapi-generator](https://github.com/OpenAPITools/openapi-generator)

---

> **License of this document:** Educational use. Firecracker and the Firecracker Go SDK are trademarks of Amazon Web Services. This README is not affiliated with AWS.