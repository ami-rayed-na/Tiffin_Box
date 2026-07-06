---
tags:
  - basic
  - docker
---
The **Docker daemon** (`dockerd`) is the background process that actually does the work of building images, running containers, and managing networks and volumes. It is the engine running quietly behind the scene whenever docker is used.

Docker has a client-server design. Whenever someone type any docker command in command line tool, that is **Docker client**. Docker Daemon is the long running background services that receives those command and carries out.

### Where "Deamon" come from

In Unix terminology, a **daemon** is any program that runs continuously in the background, rather than being started and stopped for a single task. The name dates back to early Unix systems at Bell Labs and MIT in the 1960s–70s, reportedly borrowed (with a wink) from the idea of a helpful background spirit doing work without direct supervision—not the more ominous sense of the word. You'll see the same naming convention elsewhere: `sshd` (SSH daemon), `httpd` (web server daemon), and so on.

### A security concern

The daemon typically run with (root level) privileges, since it needs deep access to the kernel to isolate namespaces and control resources. So anyone get access to the daemon will get access to the root. Then here comes [[Podman]] -- Podman is designed to run daemonless and without requiring root access.