# Homelab Inventory

A project for tracking homelab devices, workloads, and their relationships.

## Planned capabilities

- Record device specifications, including memory, storage, and network ports.
- Document where virtual machines and services run.
- Browse individual device and workload pages.
- Identify workloads affected when a host is taken offline.

## Initial scope

Inventory records will be entered manually.
Automatic discovery and detailed network port mapping are outside the initial scope.

## Example inventory

The following fictional records illustrate the intended inventory model.

| Type | Name | Details |
| --- | --- | --- |
| Device | lab-host-01 | Mini PC with 16 GB RAM, 256 GB storage, and two network ports |
| Workload | home-assistant | Home automation service running on lab-host-01 |

The device record describes the hardware.
The workload record describes a service and identifies its host.

In the initial model, each workload runs on one device.
A device can host zero or more workloads.
