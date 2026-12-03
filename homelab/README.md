# Homelab overview

This page gives a short, public view of the `shivermetimbers` homelab. It shows the design. It does not show addresses, accounts, secret names or operating detail.

Open `homelab-map.html` in a browser to see the interactive plan. Select a module or a flow to see how the parts connect.

## Platform

| Item | Choice |
|---|---|
| Machine | One laptop, bare metal |
| Operating system | Debian 13 with disk encryption (LUKS2), TPM2 and Secure Boot |
| Containers | Rootless Podman, one unprivileged user |
| Remote access | Tailscale. No router port is open to the internet. |
| Names | Internal DNS and an internal certificate authority |

## Layers

1. **Isolation.** Each group of services has its own network. A service can talk only to the services it needs.
2. **Egress control.** Firewall rules limit what each network can send out. The download network can use only the VPN.
3. **Single entry point.** A reverse proxy handles all web traffic. It accepts only local and Tailscale clients.
4. **Active defence.** A web application firewall and a ban engine read the proxy logs and block hostile clients.
5. **Single sign-on.** Admin pages need a password and a one-time code. Groups decide who can use which application.
6. **Secrets.** Secrets stay encrypted at rest. A service receives its secret in memory when it starts. A secret never appears in a command line, a log or a repository.

## Updates

Updates are automatic but guarded.

- Every image is pinned by digest.
- A new version must be at least 14 days old.
- A scan must show no new critical finding.
- A major version change needs a human decision.
- Each update takes a snapshot first. A failed health check restores the previous version.

## Backups

- Snapshots of the system and data volumes run every hour.
- An encrypted backup runs every night to a second machine.
- A third copy goes to an external disk.
- A restore drill checks the backups on a fixed schedule.

## Observability

- A log pipeline collects logs from the host, the proxy and all containers. It removes secrets before it stores them.
- A metrics store keeps host and application metrics for one year.
- Dashboards show resources, web traffic, security events, availability and DNS.
- An uptime checker tests every application. Alerts reach a phone.

## Host as code

The host files and settings are in a private Git repository. An automation tool compares the host with the repository and reports differences. The tool never restarts a service and never handles a secret.

## What this page leaves out

Addresses, host names, accounts, secret names, thresholds and runbooks stay private on purpose.
