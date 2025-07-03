Welcome to the github2 wiki!
#day 4
1) Git
Git is a distributed version control system used to track changes in source code during software developement. 
It allows multiple developers to work on a project simultaneously, manage code history, and collabrate efficiently

2) GitHub
GitHub is a cloud-based platform that hosts Git repositories and provides tools for collaboration, version control,
and project management. It supports features like pull requests, issues, and GitHub actions for CI/CD

3) Docker
Docker is a platform that enables developers to package applications into containers-lightweight, portable, and self-sufficient units that include everything needed to run the application (code, runtime, libraries, etc.). 


4) Virtualization
Virtualization is the process of creating virtual instances of computing resources, such as operating systems, servers, or storage, on a single physical hardware system using a hypervisor.

5) Container
A container is a lightweight, portable, and isolated environment that runs a piece of software and all its dependences. Unlike virtual machines, containers share the host OS kernel, making them faster and more resources-efficient.

6) Hypervisor
A hypervisor (also called a virtual machine monitor or VMM) is a software layer that enables the creation and management of virtual machines(VMs) by allocating physical resources each VM.

 docker container run-d --name nginx-1 -p 80:80 nginx
docker container ls
docker swarm init --advertise-addr=192.168.0.13


docker swarm join --token
SWMTKN-1-621hdy7u66x81s8nnvq45ce7hv665sdntyr5mhv6apsw7tb2tt-626ezmw641rg04hr67cgoqjk0 192. 168.0.13:2377

