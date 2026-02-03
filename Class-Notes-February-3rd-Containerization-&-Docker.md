## Containers 

- First part of containerization is Chroot(Since1979) via UNIX, Restricted file access
- 2000 FreBBelk Jails, process and Network Isolation 
- Solaris Zones (2004) Resources & OS-level virtualization
- LXC (2008) Linux containers Cgroups & namespaces in kernal
- Docker, user friendly packaging & CLI

---
### It works on my machine 
- Concept Software dependencies vary across environments (Dev, QA, Prod)
- Context: A developer hands a laptop to a server admin because the code...

---
### VMs vs Containers (Architecture)

- VMS are heavy 
- Containers are light 
- Containers share the host OS kernel; VMs require full operating system stack for every instance 

---
### Power of containers 

- Microservices: Breaking monoliths into independent services (Netflix, Uber)
- Orchestration: Managing thousands of containers automatically (Kubernetes)
- CI/CD Pipelines: Ephemeral build environments that vanish after testing (Jenkins)
- AI/ML: Packaging complex Python/CUDA/ dependencies

---
## Images vs Containers 

### Image (The Class/Cookie Cutter):

- Read-only template 
- Build from immutable layers

### Container (The Object/Cookies):

- Runnable instance 
- You can run multiple instances from one image 
- if you delete a container, the image remains 

## Networking & Isolation 

- Networking, Port mapping 
- Isolation PID Namespace

### Docker workflow

- Code: write app and dockerfile 
- Build: compile dockerfile into an image 
- Run: executable 

### Introduction to docker compose 

- Problem Complex apps (Frontend backend + DB) Requires manual linking


