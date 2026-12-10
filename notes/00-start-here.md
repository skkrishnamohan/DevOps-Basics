# Why these topics come first

I used to think DevOps started with Docker and a pipeline. It does not. Every later lab assumes I can already live on a Linux machine, reach it over the network, install an application, and tell a database from a web server.

These notes are my map of that ground floor.

## Who I am writing this for

This is for me, and for anyone in the same spot:

- I do not need a computer science degree to start.
- I might be a developer who has never operated a server.
- I might be an operations person who has never built an application.
- I might be a student, or someone in IT who skipped the fundamentals.

The later tools (Docker, Kubernetes, Ansible, Chef, Puppet, Jenkins, CI/CD) sit on top of Linux, networking, applications, databases, and a lab. If those are shaky, every later error looks random.

## The problems that kept stopping me

I wrote these down so I recognise them when they show up again:

- I could not get a basic lab running.
- I could not connect to the virtual machine.
- The Linux command line felt like a foreign language.
- I did not know how to edit a file on the server.
- An install failed because a dependency was missing (Java, Python, Node.js, Apache, NGINX, MySQL, MongoDB).
- Two VMs could not talk to each other.
- A JSON or YAML file looked like noise, so I broke it with a bad indent or a missing comma.

None of those are “DevOps problems.” They are prerequisite problems. Once I can handle them, the real tools get much quieter.

## The picture I keep in my head

```text
I write or download an application
        |
        v
Linux runs it as a process or a service
        |
        v
It listens on an IP address and a port
        |
        v
DNS turns a name into that IP address
        |
        v
A web server or the app itself answers HTTP
        |
        v
The app reads and writes a database
        |
        v
Git is how the code got onto the machine
```

A virtual machine is just a Linux computer I can throw away. VirtualBox (or Vagrant on top of it) is how I create that computer on my laptop.

## What I am deliberately leaving for later

I am not trying to become a network engineer, a Java developer, or a DBA in these notes. I want the smallest set of ideas that lets me:

- install something
- start it
- reach it
- read the error when I cannot

That is the “just enough” bar. Docker, Kubernetes, and CI come after this.

## Words I use from now on

| Word | How I use it |
| --- | --- |
| Host | My laptop, the physical machine |
| Guest | A virtual machine running on the host |
| CLI | The terminal, where I type commands |
| Package | A installable piece of software, plus the libraries it needs |
| Service | A program the OS keeps running in the background |
| Port | A number that lets many programs share one IP address |
| Repository | A project folder that Git is tracking |

## How I use JSON and YAML without freezing

I meet these two formats constantly, even before any DevOps tool. `package.json` is JSON. A lot of config files I will meet later are YAML. MongoDB documents in these notes are JSON.

JSON is data inside `{ }` and `[ ]`.

```json
{
  "name": "my-application",
  "version": "0.0.0",
  "dependencies": {
    "express": "^4.16.2"
  }
}
```

Rules I follow so I do not break it:

- Keys and strings wear double quotes.
- A comma separates items. There is no comma after the last item.
- `{ }` holds key-value pairs. `[ ]` holds a list.

YAML is the same kind of data, written with indentation instead of braces.

```yaml
name: my-application
version: "0.0.0"
dependencies:
  express: "^4.16.2"
```

Rules I follow:

- Indent with spaces, and keep the indent consistent. Two spaces is the usual choice.
- A child is indented under its parent.
- A colon plus a space separates a key from a value.

When a tool says “failed to parse,” I look at commas, quotes, and indentation before I look at anything else.

## A promise I made to myself

When a lab fails, I check these in order:

1. Is the service running?
2. Which IP and port is it listening on?
3. Am I connecting to that same IP and port?
4. Can the two machines route to each other?
5. Does the name I typed resolve to the IP I think it does?
6. What do the logs say?

The rest of these notes exist so each of those questions has an answer.
