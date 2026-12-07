# Dell Container Storage Modules (CSM)

[Dell Container Storage Modules (CSM)](https://www.dell.com/support/product-details/en-us/product/container-storage-modules/resources/manuals)
is a collection of Kubernetes storage components for Dell storage platforms.
It provides CSI drivers for persistent storage and modules for replication,
disaster recovery, resiliency, and observability.

This repository contains independently maintained Go modules and containerized
services under `src/`.

## What CSM provides

- **Persistent storage:** CSI drivers for Dell PowerFlex, PowerMax, PowerScale,
  PowerStore, and Unity, plus a Container Object Storage Interface driver.
- **Data services:** Array-based replication, disaster recovery, pod resiliency,
  and volume health capabilities.
- **Observability:** Array metrics collectors and integrations for
  Prometheus-compatible monitoring stacks.
- **Operations:** A Kubernetes operator for managing CSM components through
  Kubernetes custom resources.

## Components

### CSI drivers

| Component | Description |
|-----------|-------------|
| [`csi-powerflex`](./src/csi-powerflex) | CSI driver for Dell PowerFlex |
| [`csi-powermax`](./src/csi-powermax) | CSI driver for Dell PowerMax |
| [`csi-powerscale`](./src/csi-powerscale) | CSI driver for Dell PowerScale |
| [`csi-powerstore`](./src/csi-powerstore) | CSI driver for Dell PowerStore |
| [`csi-unity`](./src/csi-unity) | CSI driver for Dell Unity |
| [`cosi`](./src/cosi) | Container Object Storage Interface driver |

### CSM modules

| Component | Description |
|-----------|-------------|
| [`csm-replication`](./src/csm-replication) | Array-based replication and disaster recovery |
| [`csm-dr`](./src/csm-dr) | Disaster recovery support for metro replication |
| [`csi-metadata-retriever`](./src/csi-metadata-retriever) | Retrieves CSI metadata from Kubernetes |
| [`karavi-observability`](./src/karavi-observability) | Observability components and dashboards |
| [`karavi-resiliency`](./src/karavi-resiliency) | Pod resiliency and volume health monitoring |
| [`karavi-metrics-powerflex`](./src/karavi-metrics-powerflex) | PowerFlex metrics collection |
| [`csm-metrics-powermax`](./src/csm-metrics-powermax) | PowerMax metrics collection |
| [`csm-metrics-powerscale`](./src/csm-metrics-powerscale) | PowerScale metrics collection |
| [`csm-metrics-powerstore`](./src/csm-metrics-powerstore) | PowerStore metrics collection |
| [`csm-metrics-common`](./src/csm-metrics-common) | Shared metrics infrastructure |

### Deployment

| Component | Description |
|-----------|-------------|
| [`csm-operator`](./src/csm-operator) | Kubernetes operator and CRDs for managing CSM |

### Shared Go libraries

| Component | Description |
|-----------|-------------|
| [`csm`](./src/csm) | Shared CSM types and utilities |
| [`dell-csi-extensions`](./src/dell-csi-extensions) | CSI extension APIs for replication, migration, and pod monitoring |
| [`gocsi`](./src/gocsi) | CSI gRPC server framework |
| [`gobrick`](./src/gobrick) | Block device connection support for FC, iSCSI, and NVMe |
| [`gofsutil`](./src/gofsutil) | Filesystem operations for mount, format, and resize |
| [`goiscsi`](./src/goiscsi) | iSCSI initiator management |
| [`gonvme`](./src/gonvme) | NVMe initiator management |
| [`goscaleio`](./src/goscaleio) | PowerFlex REST API client |
| [`gopowermax`](./src/gopowermax) | PowerMax REST API client |
| [`gopowerscale`](./src/gopowerscale) | PowerScale REST API client |
| [`gopowerstore`](./src/gopowerstore) | PowerStore REST API client |
| [`gounity`](./src/gounity) | Unity REST API client |
| [`goobjectscale`](./src/goobjectscale) | ObjectScale REST API client |
| [`csmlog`](./src/csmlog) | Shared structured logging library |

## Getting started

Before installing CSM, review the
[CSM product documentation](https://www.dell.com/support/product-details/en-us/product/container-storage-modules/resources/manuals).
Installation details, required storage credentials, and platform-specific
configuration are release-specific. Follow the README in the component you
intend to deploy.

CSM can be deployed and managed through Kubernetes custom resources with the
CSM Operator.

## Development

### Prerequisites

- Linux development environment
- Git
- The Go version declared by the target component
- GNU Make and a C compiler for components that require CGO
- Docker or Podman for container image builds
- Access to the required Go module and container registries

### Build and test a component

Each component has its own `go.mod` and `Makefile`. Start by reading its
README and then run commands from the component directory:

```bash
cd src/<component>
make build
make unit-test
```

Some components expose additional targets such as `make test`, `make check`,
`make integration-test`, or `make images`. Use `make help` where available and
follow the component README for target names and environment requirements.

For image-producing components:

```bash
cd src/<component>
make images
```

## Licensing

Licensing information is maintained per component. Check the `LICENSE` file in
the component directory before redistributing or combining components.
