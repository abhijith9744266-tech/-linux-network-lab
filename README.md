# Linux Network Lab — Namespaces, Routing & Firewalling from Scratch

A hands-on networking lab built entirely with core Linux tools — no VMs, no cloud, no Docker. Just the kernel's own networking primitives, wired together by hand to simulate a real multi-subnet network with a router and a firewall.

## What this demonstrates

- Linux network namespaces (`ip netns`) — isolated network stacks on a single kernel
- Virtual ethernet pairs (`veth`) — software-only network cables connecting namespaces
- IP addressing and subnetting — two separate `/24` subnets
- Routing — a dedicated router namespace with IP forwarding enabled, connecting the two subnets
- Firewalling — `iptables` rules on the server, allowing only web traffic (port 80) and ping, dropping everything else
- A working client-server exchange — a simple HTTP server reachable across subnets, through the router

## Topology

ns-client (192.168.1.1) -- ns-router (192.168.1.254 / 192.168.2.254) -- ns-server (192.168.2.1)
subnet 192.168.1.0/24        ip_forward = 1, routes both subnets          subnet 192.168.2.0/24
                                                                                  firewall: allow 80, ping | drop rest

## Verification

Cross-subnet ping through the router: 4 packets transmitted, 4 received, 0% packet loss
Web traffic (port 80): reachable and confirmed working
Blocked port (8080): connection timed out, confirming firewall drop rule works

## Environment

Built and tested on WSL2 (Ubuntu), using iproute2 (`ip`), `iptables`, and Python's `http.server`.
