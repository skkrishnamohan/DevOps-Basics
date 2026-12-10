# DNS and name resolution

IP addresses work, and I still do not want to memorise them. `db` should mean `192.168.1.11`. `www.google.com` should mean whatever Google’s address is today. Name resolution is the lookup that turns the name I type into the address the network needs.

SSH, curl, and ping all do this lookup before they send a single packet. If the lookup fails, the program stops with `unknown host` or `Temporary failure in name resolution`, and the route never gets a chance.

## The smallest solution: /etc/hosts

On machine A (`192.168.1.10`) I can ping B by address:

```bash
ping 192.168.1.11
```

This fails:

```bash
ping db
```

`ping: unknown host db`. The network is fine. Nothing on A knows the word `db`.

`/etc/hosts` is a local text file of names. I add one line:

```text
192.168.1.11    db
```

Now `ping db` prints `PING db (192.168.1.11)` and gets replies. The name was replaced with the address, then normal ping happened.

The hostname of the machine itself (`hostname`, which might print `host-2`) is a separate fact. Setting the hostname does not create a name for other people to use. The file on the **client** is what matters for the client’s lookups.

A hosts entry can be any name I want, including a name that already exists on the internet:

```text
192.168.1.11    www.google.com
```

After that, `ping www.google.com` goes to `192.168.1.11`. I use this in labs to point a famous name at a local server. I also remember to remove it, because it hides the real site.

`/etc/hosts` is not only for ping. Once the line exists, `ssh db` and `curl http://www.google.com` use the same translation.

## Why a file on every machine stops scaling

Three servers is easy. I put the same three lines on every machine:

```text
192.168.1.10    web
192.168.1.11    db
192.168.1.12    nfs
```

Twenty servers, and every VM needs the full list, and every IP change means editing every file. I will get it wrong. This is the moment I want DNS: one machine holds the list, and everyone else asks that machine.

## A DNS server on the network

I run a DNS server at `192.168.1.100` and put the name list there. Each client only needs to know who to ask. That setting is in `/etc/resolv.conf`:

```text
nameserver 192.168.1.100
```

`ping db` now goes to `192.168.1.100`, gets back `192.168.1.11`, and pings that address.

When I add a new host, I add it once, on the DNS server (or, in a lab, in the DNS server’s hosts data). I do not log into every client.

`/etc/hosts` still works for names I want to override on one machine. A test box at `192.168.1.115` can be named `test` in that one machine’s hosts file, and the DNS server never hears about it.

## Which one wins: the file or DNS?

`/etc/nsswitch.conf` decides the order. The line I care about is:

```text
hosts: files dns
```

`files` means `/etc/hosts`. `dns` means the nameservers in `resolv.conf`. With this order, the file is checked first. A local entry for `www.google.com` hides the real DNS answer. If I swap the words, DNS is asked first.

When a name resolves to a surprising address, I read `/etc/hosts` before I blame DNS.

## When my DNS server does not know the name

My lab DNS knows `db` and `web`. It does not know `www.facebook.com`. The lookup fails with a temporary failure in name resolution.

I can list a second nameserver:

```text
nameserver 192.168.1.100
nameserver 8.8.8.8
```

Or I configure my lab DNS to forward questions it cannot answer to `8.8.8.8` (a public resolver). Then `ping www.facebook.com` returns a public address such as `157.240.13.35`, and the reply comes from Facebook’s network, not from my lab.

Order in `resolv.conf` matters. The client asks the first nameserver. A second nameserver is for when the first one does not answer, not for “try the second if the first said the name does not exist,” depending on the resolver. Forwarding on the DNS server is the cleaner lab setup: clients know one server, and that server knows how to ask the world.

## How a domain name is built

I read a name from the left, and I understand it from the right.

```text
www.google.com
```

- `.` at the very end is the root. We usually omit writing it.
- `com` is the top-level domain. Others I see constantly: `net`, `edu`, `org`, `io`.
- `google` is the organisation’s domain, registered under `com`.
- `www` is a name inside that domain. So are `mail`, `drive`, `apps`, `maps`.

`apps.google.com` is a name in Google’s domain. The DNS for `.com` points at Google’s DNS servers. Google’s DNS answers that `apps.google.com` is an address such as `216.58.221.78`. Resolvers cache that answer so the next lookup is local and fast.

Inside a company I do the same thing at a smaller scale. `mycompany.com` has `www`, `pay`, `drive`, `hr`, `mail`. The company’s DNS server is authoritative for those names.

## The search domain, so I can type `web` instead of `web.mycompany.com`

Once names are fully qualified (`web.mycompany.com`), `ping web` fails. The short name is not a real DNS name by itself.

I add a search list on the client:

```text
nameserver 192.168.1.100
search mycompany.com
```

Now `ping web` is tried as `web.mycompany.com`. The DNS server has:

```text
192.168.1.10    web.mycompany.com
192.168.1.11    db.mycompany.com
```

and the short name works. `ping web.mycompany.com` also works, because that name is already complete and the search list is not needed.

If `ping web` fails and `ping web.mycompany.com` works, my search line is missing or misspelled.

## Record types I recognise

DNS does not only store “name to IPv4.” Each row has a type.

| Type | What I store | Example |
| --- | --- | --- |
| A | a name to an IPv4 address | `web-server` → `192.168.1.1` |
| AAAA | a name to an IPv6 address | `web-server` → `2001:db8:85a3::8a2e:370:7334` |
| CNAME | a name that is an alias of another name | `food` → `web-server`, so `eat` and `hungry` can be aliases too |

An A record is the one I create in almost every lab. A CNAME is how `www` can point at the same place as the main server name without copying the IP.

## Tools I use to see the answer

`nslookup` asks a DNS server and prints the result:

```bash
nslookup www.google.com
```

```text
Server:         8.8.8.8
Address:        8.8.8.8#53

Non-authoritative answer:
Name:   www.google.com
Address: 172.217.0.132
```

“Non-authoritative” means this server is answering from cache or by forwarding. It is not the official server for `google.com`. For a lab, that is a perfectly good answer.

`dig` shows more of the conversation. The line I read first is the answer section:

```bash
dig www.google.com
```

```text
;; ANSWER SECTION:
www.google.com.         245     IN      A       64.233.177.103
```

`245` is the time to live in seconds: how long this answer may be cached. `A` is the record type. Several A records mean the name has several addresses, and clients pick among them.

`dig` also prints which server answered (`SERVER: 8.8.8.8#53`). Port 53 is DNS.

## My debugging order for names

1. `ping` the IP. If the IP fails, I go back to routing. DNS will not fix it.
2. `ping` the name.
3. `grep` the name in `/etc/hosts`.
4. Read the `hosts:` line in `/etc/nsswitch.conf`.
5. Read `nameserver` and `search` in `/etc/resolv.conf`.
6. `dig` the full name and look at the answer section and the server that replied.

A wrong address almost always means a stale hosts entry or a surprising search domain. A total failure almost always means no nameserver, or a nameserver I cannot route to.
