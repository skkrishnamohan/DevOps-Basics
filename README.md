# DevOps prerequisites — my study notes

I wrote these notes while going through the beginner material I need before Docker, Kubernetes, Ansible, and CI/CD. The goal is simple: I want to open a lab, install an app, reach it from another machine, and understand why it failed when it fails.

I am starting from the basics. These notes are written the way I explain things to myself, in plain language, with the commands I actually type.

## How I study

I read one note, then I try the commands on a Linux VM. I do not move on until I can say out loud what the command changed.

Suggested order:

1. [Why these topics come first](notes/00-start-here.md)
2. [Linux basics](notes/01-linux-basics.md)
3. [Packages and services](notes/02-packages-and-services.md)
4. [Lab setup: VirtualBox and Vagrant](notes/03-lab-setup.md)
5. [Networking: switching, routing, gateways](notes/04-networking.md)
6. [DNS and name resolution](notes/05-dns.md)
7. [How applications run: Java, Node.js, Python](notes/06-applications.md)
8. [Web servers and web frameworks](notes/07-web-servers.md)
9. [IP addresses and ports](notes/08-ip-addresses-and-ports.md)
10. [Databases: MySQL and MongoDB](notes/09-databases.md)
11. [Git](notes/10-git.md)

## What “ready for DevOps” means to me

I can:

- move around a Linux shell, edit a file, and install a package
- start a service and see whether it is running
- build a small lab of virtual machines and SSH into them
- explain why two machines on different networks cannot ping until a route and a gateway exist
- make a short hostname resolve to an IP address
- tell a compiled program from an interpreted one, and install Java, Node.js, and Python with their package managers
- put a page or an API on a port and reach it from the right address
- create a table in MySQL and a document in MongoDB
- commit code and push it to a remote repository
