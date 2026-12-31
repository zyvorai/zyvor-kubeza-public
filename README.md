<div align="center">

<img src="docs/assets/hero.svg" width="100%" alt="Zyvor Kubeza: a small Kubernetes for edge sites, built on K3s with gateway and network included.">

<p align="center"><b>Kubernetes for the site with no platform team, with the gateway and network already inside.</b></p>

[![License: Zyvor Production Licence v2.0](https://img.shields.io/badge/license-Zyvor_Production_Licence_v2.0-0071e3)](LICENSE)

[Quickstart](#quickstart) &nbsp;·&nbsp; [Website](https://zyvorai.github.io/zyvor-kubeza-public/) &nbsp;·&nbsp; [Releases](https://github.com/zyvorai/zyvor-kubeza-public/releases) &nbsp;·&nbsp; [Status](#status)

</div>

A small Kubernetes distribution for edge sites and private clouds, **built on K3s**, with the gateway and the network already in the box. CLI: `zkube`. One binary.

> Early access. A pre-release for testing is available: [v0.1.0-rc6](https://github.com/zyvorai/zyvor-kubeza-public/releases/tag/v0.1.0-rc6) (Linux amd64 and arm64, not for production). This repository is the public face of the project: overview, status and the website. The source repository is private.

## Quickstart

> **v0.1.0-rc6 is an old build.** It is the only one that can be downloaded from this repository; development has moved well past it and newer builds are not published here. Its release notes list known issues. To evaluate a current build, ask [sales@zyvor.dev](mailto:sales@zyvor.dev).

These are the commands from the [v0.1.0-rc6 release notes](https://github.com/zyvorai/zyvor-kubeza-public/releases/tag/v0.1.0-rc6). Run them on a disposable Linux machine; for arm64 replace `amd64` in the file names. The assets are checksummed but not signed.

```sh
curl -LO https://github.com/zyvorai/zyvor-kubeza-public/releases/download/v0.1.0-rc6/zkube_v0.1.0-rc6_linux_amd64.tar.gz
curl -LO https://github.com/zyvorai/zyvor-kubeza-public/releases/download/v0.1.0-rc6/checksums.txt
sha256sum --ignore-missing -c checksums.txt
mkdir rc6 && tar xzf zkube_v0.1.0-rc6_linux_amd64.tar.gz -C rc6 && cd rc6

sudo ./zkube preflight --cni zkube        # can this machine run it? (read only)
sudo ./zkube install server --cni zkube   # shows the plan and asks
sudo zkube doctor --smoke                 # including a real request
sudo zkube backup now                     # verified
```

`zkube plan server` shows offline what an install would do.

Air-gapped: `zkube bundle --out ./out` on a connected machine, carry it over, then `zkube install server --offline`.

The current pre-release was tested as a single node. Multi-node clusters, upgrade, rollback and the eBPF dataplane were not tested on it; the [status table](#status) also reports runs of earlier builds. The release notes list what was run and the known issues.

<a id="why-kubeza"></a>

## What you get

<table>
<tr>
<td width="50%" valign="top">

**Built on K3s**<br>
A pinned, checksum-verified upstream K3s underneath. Kubeza does not fork or patch it.

</td>
<td width="50%" valign="top">

**Gateway and network**<br>
The Setura Gateway API controller replaces the default ingress; zkube-net is the built-in CNI, with nftables NetworkPolicy, VXLAN, hostgw and WireGuard backends, and `zkube why net SRC DST PORT` to explain any allow or deny.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**One binary, offline-first**<br>
`zkube` is one stdlib-only Go binary with no third-party dependencies. Bundles carry an install to an air-gapped site.

</td>
<td width="50%" valign="top">

**Preflight and plan**<br>
`zkube preflight` says what the node still needs; `zkube plan` and `--dry-run` show what would change before it does.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Licence and data**<br>
A signed offline key checked locally; if it expires or is missing, a running cluster keeps running. Nothing is sent to us. Support bundles redact secrets and are never uploaded.

</td>
<td width="50%" valign="top">

**Console and checks**<br>
`zkube ui` is a read-only web console with sign-in and built-in HTTPS; `zkube doctor --smoke` sends a real request. Every command with output can emit JSON.

</td>
</tr>
<tr>
<td colspan="2" valign="top">

**Add-ons**<br>
cert-manager, KubeVirt and CDI are pinned to real upstream releases and verified by sha256 when enabled.

</td>
</tr>
</table>

Optional eBPF enforcement (`--dataplane ebpf`, Linux 6.6 or newer) has the same behaviour in our tests and is not faster; nftables stays the default and the automatic fallback. With the Netra add-on (licensed separately), `zkube net drops` and `zkube net flows --netra` show drops and flows.

Two nodes on the VXLAN, hostgw and WireGuard backends and a three-node WireGuard mesh have been tested on VMs, with deny and allow policy and node drain. Real-hardware results are still to come.

## Also in the binary (still being validated)

Built but not yet run on real hardware: a fleet of sites (site agent and a small reference hub with signed desired state, rollout rings and an audit journal; run once on three VMs), high availability on embedded etcd (run once on three VMs, no real restore yet), first-boot provisioning, config as code (`zkube.yaml` and profiles), signed offline bundles with SBOM, a local registry mirror, certificate autopilot and scheduled backups, ingress migration to Gateway API, and a redacted support bundle.

## Status

| | |
|---|---|
| **Validated** | Single-node install on a Debian 13 VM and an Ubuntu host; two-node VXLAN, hostgw and WireGuard networking and policy on VMs and a three-node WireGuard mesh; optional eBPF policy enforcement on a two-node arm64 VM cluster; high availability and fleet runs on three VMs; add-on stack including KubeVirt; Netra visibility on one VM. |
| **In validation** | Larger clusters and real hardware; eBPF on amd64 clusters, other backends, IPv6 and long runs; performance against other CNIs; a real restore of a highly available cluster; VM live migration. |
| **Not yet** | Production-ready releases (v0.1.0-rc6 is a pre-release for testing). No benchmarks are published or claimed. No production references yet. |

## Access

Early access is for design partners. To talk to us, get in touch through the [Zyvor AI Labs organisation on GitHub](https://github.com/zyvorai).

## Licence

**Free** on up to 3 nodes for your own use, production included.  
**Free to evaluate** for 60 days on any number of nodes (not for production).  
**Anything else** needs a paid order: [pricing](https://zyvor.dev/pricing) · sales@zyvor.dev

Covered by the [Zyvor Production Licence v2.0](LICENSE) with the
[Free Use Addendum](FREE-USE-ADDENDUM.md). Those files are the terms; this is a summary.
Earlier releases keep the licence they shipped with.
