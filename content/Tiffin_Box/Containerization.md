---
tags:
  - basic
  - "#docker"
---
> Containerization is a method of **packaging software** so it runs consistently across different computing environments — think of it as a lightweight, portable box that holds your application and everything it needs to run.


### Why Does Any of This Exist?

Before containerization, deploying software was painful in a very specific way.

A developer would build something on their laptop. It worked perfectly. Then it would land on a colleague's machine — or a production server — and break. Different operating system version. Different library. A missing environment variable. The classic reply: _"It works on my machine."_

This wasn't laziness. It was a genuine structural problem. Software is deeply entangled with the environment it runs in.

People tried to solve this in stages:

- **Physical servers** — dedicate a machine to one app. Safe, but wasteful and expensive.
- **Virtual Machines (VMs)** — run a full OS inside another OS. Solved the isolation problem, but was heavy (gigabytes, slow boot times).
- **Containers** — a lighter alternative that shares the host OS kernel but isolates the process environment.


### How Containerization work?

containerized is not magic. it is simply based of two core linux features
- **Namespaces** — isolate what a process can see (its own filesystem, network, process list, users). Namespace makes a container to think it's the only thing running on the computer. It can't see other containers' files, processes, or network
- **cgroups (Control Groups)** — limit what a process can use (CPU, memory, disk I/O)

Together, these make a process think it's running on its own isolated machine, while actually sharing the host OS kernel.


### The Layered Filesystem

Container images are built in **read-only layers**, stacked on top of each other:

```
┌─────────────────────────┐
│   Your App Code         │  ← Layer 4 (your changes)
├─────────────────────────┤
│   Dependencies (npm)    │  ← Layer 3
├─────────────────────────┤
│   Runtime (Node.js)     │  ← Layer 2
├─────────────────────────┤
│   Base OS (Ubuntu)      │  ← Layer 1
└─────────────────────────┘
```

When a container runs, a thin **writable layer** is added on top. This means multiple containers can **share** the same base layers, saving disk space.


### VM vs Container

In development faster is great. but VMs are quite slow. VM brings all the things with it, it has its own karnel. when ever it start to work it hasto boot its own karnel. but container use share karnel, so no need to have different karnel. 

>[!tip] In one line
>VM virtualizes **hardware**, Container virtualizes the **OS** — containers are faster & lighter, VMs are safer & more isolated.


### History

- **1979** -- chroot >> The first idea of isolation
- **2000** -- FreeBSD Jails >> isolates everything
- **2008** -- LXC >> Linux got containers
- **2013** -- [[Docker]] >> made it simple and populer
- 2014 -- Kubernetes >> manage containers at scale